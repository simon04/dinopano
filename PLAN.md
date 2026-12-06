# dinopano — slim, stable 360° panorama viewer for Wikimedia Commons

**Goal:** A tiny, static Toolforge tool that displays equirectangular 360° photos from Commons, with no server-side code, database, cache or background jobs, so infrastructure changes can't break it. It's meant to replace Panoviewer as the target of `{{Pano360}}`.

**URL:** <https://dinopano.toolforge.org/#File_name.jpg>. This is the same hash format as Panoviewer, so existing links only need the host swapped.

**Status:** v0.1 is live. This document started as the plan and now describes how it was actually built; deviations from the original plan are marked _Changed from the plan_.

## 1. Why a new tool

Panoviewer (`panoviewer.toolforge.org`) currently fails for new uploads with:

```
{"error": "Database error (found 0 results; should be 1)"}
```

The causes:

- It queries the `image` table on the wiki replicas. That table is being removed in favour of `file` / `filerevision` (T28741; Tech News 2026-17, deadline 28 May 2026).
- It connects to the outdated database host `commonswiki.labsdb`.
- It tiles large images (anything over 4,000 px wide, which includes every Insta360 X6 photo) with `jsub`, part of Toolforge's old GridEngine job system, which has been shut down.
- It requests thumbnails at a non-standard width (`w=4000`).
- It uses Pannellum, which gets little new development.

dinopano avoids all of these by running entirely in the browser.

## 2. Architecture

```
Browser
  │  1. read file name from location.hash (or ?file=)
  │  2. GET commons.wikimedia.org/w/api.php  (imageinfo, origin=*, iiurlwidth=3840)
  │  3. show the 3840-px thumbnail (thumb.wikimedia.org)
  │  4. download the original (upload.wikimedia.org), swap it in
  ▼
Photo Sphere Viewer (bundled) → WebGL sphere
```

- **Hosting:** the [Toolforge build service](https://wikitech.wikimedia.org/wiki/Help:Toolforge/Deploy_your_tool). `toolforge.yaml` declares one continuous component built from the GitHub repository; the `web` process in the `Procfile` runs `server.js`, a dependency-free Node.js static file server for the Vite output in `dist/`.
- **Dependencies at runtime:** only the Commons API, `upload.wikimedia.org` and `thumb.wikimedia.org` (all CORS-enabled).
- **Libraries:** Photo Sphere Viewer 5.15 (`@photo-sphere-viewer/core`, MIT) and three.js 0.185 (MIT, pinned to the minor version PSV requires), installed with pnpm and **bundled** into the tool by Vite, so they are served from Toolforge, not a CDN. Styling uses [Codex design tokens](https://doc.wikimedia.org/codex/latest/design-tokens/overview.html), light and dark.
- _Changed from the plan:_ no `public_html`, import map or vendored files. Setup, tooling, license and deployment follow [DinoData](https://github.com/simon04/dinodata): Vite+ (`vp`: dev server, build, Vitest, format, lint, pre-commit hook), pnpm, TypeScript, GPL-3.0, GitHub Actions. The build step costs little and gives type checks, tests and content-hashed assets.

## 3. File layout

```
dinopano/
├── README.md, PLAN.md, LICENSE (GPL-3.0)
├── index.html                  # markup: viewer, overlays, home page
├── src/
│   ├── commons.ts              # pure logic: file name, Commons API, resolution, projection
│   ├── commons.spec.ts         # unit tests (Vitest, happy-dom)
│   ├── main.ts                 # UI and viewer
│   └── style.css               # Codex design tokens, overlays, home page
├── public/                     # copied as is: favicon.svg, robots.txt, toolinfo.json
├── server.js, Procfile, toolforge.yaml     # Toolforge build service
├── .github/workflows/node-ci.yml           # test, build, GitHub Pages, deploy
└── package.json, pnpm-*.yaml, vite.config.ts, tsconfig*.json
```

About 230 lines each for `commons.ts` and `main.ts`. The bundle is ~640 kB (165 kB gzipped), almost all three.js.

## 4. Core logic

1. **Parse input** (`parseFileName`, `normalizeFileName`)
   - Accepts `#File_name.jpg`, `#File:File_name.jpg` (also `Image:`), `?file=File_name.jpg`, and pasted Commons URLs (`/wiki/File:…`, `index.php?title=File:…`) in the home page input.
   - Percent-decodes (keeping a literal `%` if decoding fails), turns underscores into spaces, collapses whitespace. The hash wins over `?file=`.
   - Re-runs on `hashchange`, aborting the previous request and destroying the previous viewer.
   - The home page form writes `#File_name.jpg` with readable characters (`(`, `)`, `,`, `:` unescaped).
2. **Query the Commons API** (`apiUrl`, `parseResponse`)
   ```
   https://commons.wikimedia.org/w/api.php?action=query&format=json&formatversion=2
     &origin=*&prop=imageinfo&redirects=1&titles=File:<name>
     &iiprop=url|size|mime|extmetadata|commonmetadata
     &iiextmetadatafilter=Artist|LicenseShortName|LicenseUrl|ObjectName
     &iiurlwidth=3840
   ```
   - Missing and deleted files ("File not found"), invalid titles, API errors and network failures give plain-language errors. Redirects are followed; the resolved title is shown.
   - Only `image/jpeg`, `image/png` and `image/webp` are accepted; anything else (SVG, PDF, video) is "Not an image".
3. **Pick resolution** (`pickSource`)
   - _Changed from the plan:_ Commons serves thumbnails only in standard widths, the largest being 3840 px; other widths return HTTP 400. The API's `thumbwidth` reports the requested width, not the served one, so the actual width is read from the `thumburl`. Picking `W = min(original, MAX_TEXTURE_SIZE, mobileCap)` therefore made no sense, and the API is always asked for 3840 px.
   - Originals up to 3840 px wide are loaded directly.
   - Larger originals load **progressively**: the 3840-px thumbnail is shown first, then the original is downloaded (progress shown in a corner overlay) and swapped in with `setPanorama(url, { transition: false, showLoader: false, position, zoom })`, keeping the view. If the original fails, the thumbnail stays and a note says so.
   - Originals wider than the GPU's `MAX_TEXTURE_SIZE` are still loaded: Photo Sphere Viewer scales them down to the limit on a canvas, which is still sharper than the thumbnail (e.g. 8192 vs. 3840 px).
   - Only originals too large to decode in memory stay at the thumbnail: over 150 megapixels (~600 MB decoded) on desktop, over 8192 × 4096 on touch devices (`pointer: coarse`). An Insta360 X6 photo (15520 × 7760, 120 MP) loads in full on desktop.
   - `MAX_TEXTURE_SIZE` is still read from a throwaway WebGL context, only to show "no WebGL" up front.
4. **Projection** (`partialPanoData`, `isFullSphere`)
   - `panoData` is a function: PSV passes it the GPano XMP data it parsed from the image, which is used if present (originals). Otherwise (thumbnails have XMP stripped) a full 360° horizontally is assumed, centered vertically: `fullHeight = max(height, width / 2)`. For 2:1 images this is simply the full sphere.
   - Images not within 1 % of 2:1 show a notice: "shown as a partial panorama covering 360° horizontally". When the original with XMP replaces the thumbnail, its projection replaces the assumed one.
5. **Render**
   - `new Viewer({ container, panorama, panoData, caption, navbar: ['zoom', 'move', 'caption', 'fullscreen'], loadingTxt, touchmoveTwoFingers: false, mousewheelCtrlKey: false })`, full window.
   - PSV's loader shows download progress; the text includes the file size when the original is loaded directly.
6. **UI chrome**
   - Caption in the navbar: file title, linked to the Commons file page.
   - Attribution overlay (top left): `© Artist, License` and the camera (`📷 Insta360 X6`, from the EXIF Make and Model in `iiprop=commonmetadata`; the make is left out if the model repeats it, or for "Arashi Vision"), with `Artist` from `extmetadata` reduced to plain text (no HTML from the API is inserted) and the license linked to `LicenseUrl`.
   - Errors: "File not found: …", "Not an image: … is image/svg+xml …", "The image failed to load … It may be too large for this device.", "Could not reach Wikimedia Commons.", "Your browser does not support WebGL …", each with links to the file on Commons and back to the home page.
   - Empty hash → home page: input for a file name or Commons URL, example links (Salzburg Hauptbahnhof, Landschaftspark Duisburg-Nord, Fraueninsel Chiemsee, a partial panorama of Hiouchi), link to Category:Spherical panoramics, source, license, commit hash and date.
   - Document title `File name.jpg · dinopano`; favicon; Open Graph tags.

## 5. Explicit non-goals for v1

- No server-side code, database access, caching or tiling.
- No analytics or tracking. The only outside requests go to Wikimedia domains.
- No video and no 360° stereo.
- No hotspots or virtual tours.

## 6. Setup on Toolforge

_Changed from the plan:_ the build service instead of `public_html` with a PHP webservice; the code is on GitHub, not GitLab.

1. Repository: <https://github.com/simon04/dinopano> (public, branch `master`).
2. Tool **dinopano** created at <https://toolsadmin.wikimedia.org/tools/id/dinopano>.
3. Once, as the tool:
   ```bash
   ssh login.toolforge.org
   become dinopano
   curl -sfO https://raw.githubusercontent.com/simon04/dinopano/master/toolforge.yaml
   toolforge components config create toolforge.yaml
   toolforge components deployment create
   toolforge components deploy-token create   # or `refresh` if one exists
   ```
4. The deploy token is stored as the `TOOLFORGE_DEPLOY_TOKEN` GitHub Actions secret. Every push to `master` runs CI (`pnpm test`, `pnpm build`), publishes `dist/` to GitHub Pages and triggers a Toolforge deployment. A deployment takes a couple of minutes.
5. Toolhub record: `public/toolinfo.json`, served at <https://dinopano.toolforge.org/toolinfo.json>.

Pitfall: `raw.githubusercontent.com` caches 404s for a few minutes, so fetching `toolforge.yaml` right after the first push can fail.

## 7. Testing

Unit tests (`pnpm test`, also in CI) cover file name parsing and round trips, the API URL, response errors, source picking and projection. The checklist was run with Playwright in headless Chromium (SwiftShader, `MAX_TEXTURE_SIZE` 8192), locally and against the live site:

- [x] `#Salzburg_Hauptbahnhof_(IMG_20261111_091358_00_141).jpg`: X6 photo, 15520 px, uploaded recently
- [x] `#Landschaftspark-Duisburg-Nord_Hochofen_Panorama.jpg` (13876 px, 54 MB): thumbnail first, original swapped in after ~40 s, scaled to the GPU limit
- [x] Large panoramas from the equirectangular categories (Fraueninsel Chiemsee, 26000 px: thumbnail only)
- [ ] A small panorama (< 3840 px) loads the original directly (unit test only)
- [x] A file name with parentheses, umlauts/“ø”, commas, spaces and `&`
- [x] `File:` prefix and `?file=` variants
- [x] A non-2:1 image shows the partial-pano notice (`Hiouchi, California May 2023 (cropped).jpg`)
- [x] A missing file gives a clear error
- [x] A non-image file gives a clear error (SVG)
- [x] Phone emulation (touch, 400 × 800): thumbnail only for large originals
- [ ] Real devices: Android Chrome and iOS Safari
- [ ] Desktop: Firefox; fullscreen
- [x] Network requests only to `dinopano.toolforge.org`, `commons.wikimedia.org`, `upload.wikimedia.org`, `thumb.wikimedia.org`

## 8. Rollout

1. [x] **v0.1** live at <https://dinopano.toolforge.org/>.
2. [x] **`{{Pano360}}`:** _Changed from the plan:_ no switch for everyone, but an **opt-in** parameter: `{{Pano360|viewer=dinopano}}` links to dinopano, without it the link still goes to Panoviewer. The edit touches only [Template:Pano360](https://commons.wikimedia.org/wiki/Template:Pano360): the translated box from Module:Autotranslate is passed through `{{#invoke:String|replace}}`, swapping the Panoviewer host for dinopano, so all 22 translations keep working without edits to `Template:Pano360/link` or the language subpages. The TemplateData documents `viewer`. (Published 2026-11-15; `Template:Pano360/doc` doesn't list `viewer` yet.)
3. [ ] **Announce** at Commons:Village pump/Technical, mentioning the Panoviewer breakage and its Phabricator task, and the `viewer=dinopano` opt-in.
4. [ ] **Register** on Toolhub with `toolinfo.json`.
5. [ ] **Later:** make dinopano the default of `{{Pano360}}` (and `{{PanoViewer}}` on Wikipedias) after discussion.
6. [ ] **Leave a note** on Panoviewer's Phabricator task and Tool page that a static alternative exists.

## 9. Possible v2 ideas

- **GPano from the API:** read XMP from `prop=imageinfo&iiprop=metadata` so the initial heading, pitch and cropped panos are correct already with the thumbnail.
- ~~**Progressive loading**~~: done in v0.1 (3840-px thumbnail, then the original).
- **Gyroscope:** device orientation via the PSV Gyroscope plugin, opt-in.
- **Deep links to a view:** `#File.jpg&yaw=…&pitch=…&zoom=…` (needs care, as `&` is valid in file names).
- **Little planet / stereographic mode:** PSV supports it with a config change.
- **Client-side tiling:** cut the original into tiles in a Web Worker with OffscreenCanvas for resolution beyond `MAX_TEXTURE_SIZE` on desktops, or use the PSV equirectangular-tiles adapter if a tile source ever exists. Would also allow originals over 150 MP and full resolution on phones.
- **i18n:** a few UI strings, using the `uselang` parameter.

## 10. Effort

| Task                                                         | Plan                 | Actual                                          |
| ------------------------------------------------------------ | -------------------- | ----------------------------------------------- |
| Skeleton (plan: vendoring, importmap; built: DinoData setup) | 0.5 h                | copied from DinoData                            |
| API query, resolution picking, rendering                     | 1–2 h                | incl. finding out the 3840-px thumbnail limit   |
| Errors, attribution, help page                               | 1 h                  |                                                 |
| Toolforge setup and deploy                                   | 0.5 h                | build service, deploy token, CI                 |
| Testing (desktop and mobile)                                 | 1 h                  | unit tests + Playwright, real devices still due |
| `{{Pano360}}` opt-in                                         | –                    | one template edit                               |
| **Total for v0.1**                                           | **about half a day** | **one evening**                                 |

## References

- Tech News 2026-17: image/oldimage removal from wiki replicas: <https://diff.wikimedia.org/2026/04/20/tech-news-2026-issue-17/>
- Manual:file table: <https://www.mediawiki.org/wiki/Manual:File_table>
- Panoviewer source: <https://github.com/toollabs/panoviewer>
- Tool:Panoviewer: <https://wikitech.wikimedia.org/wiki/Tool:Panoviewer>
- TheDJ's PanoViewer extension notes: <https://www.mediawiki.org/wiki/User:TheDJ/panoviewer>
- Photo Sphere Viewer: <https://photo-sphere-viewer.js.org/>
- MediaWiki Action API, imageinfo: <https://www.mediawiki.org/wiki/API:Imageinfo>
- Toolforge build service: <https://wikitech.wikimedia.org/wiki/Help:Toolforge/Deploy_your_tool>
- Template:Pano360: <https://commons.wikimedia.org/wiki/Template:Pano360>
