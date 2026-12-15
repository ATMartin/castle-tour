# Extra Dextra Castle Tour

A restored, browser-playable copy of a 2008 Flash "Castle Tour".
It is split into separate files so visitors download the page, the Ruffle player and
the welcome video up front, and each room's video only when that room is clicked.

## Contents

```
index.html                 The page (title "Castle Tour")
ExtraDextraMovie.swf        The tour movie, with the room-switch patch
*.flv                      36 room videos (Welcome.flv plus 35 rooms)
dollhouse.html             3D dollhouse model of the building (linked from index.html)
dollhouse/                 Bundled three.js 0.170.0 + the dollhouse code, and three.js license
ruffle/                    Ruffle 0.8.0 (self-hosted): ruffle.js, two .wasm builds, licenses
.nojekyll                  Tells GitHub Pages to serve the files as-is
.github/workflows/pages.yml  Optional GitHub Actions deploy (not needed for the steps below)
.gitignore
```

## Deploy to GitHub Pages

1. Sign in to GitHub and create a new repository, for example `castle-tour`.
   Choose **Public** (GitHub Pages on a private repo needs a paid plan). Do not add a
   README, .gitignore or license, because this folder already has them.
2. In a terminal, go into this folder and push it (replace `YOUR-USERNAME` and the repo name):

   ```sh
   cd castle-tour-site
   git remote add origin https://github.com/YOUR-USERNAME/castle-tour.git
   git push -u origin main
   ```

   This folder is already a git repository with everything committed on `main`.
   If you downloaded the zip, unzip it first; it includes the `.git` folder.
3. In the repository on GitHub, open **Settings > Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
5. Set **Branch** to **main** and the folder to **/ (root)**, then click **Save**.
6. Wait a minute or two, then reload the Pages settings. The site address appears at the top:

   `https://YOUR-USERNAME.github.io/castle-tour/`

   (If the repository is named `YOUR-USERNAME.github.io`, the address is just
   `https://YOUR-USERNAME.github.io/`.)

Optional: instead of steps 4-5 you can set **Source** to **GitHub Actions**, which uses
`.github/workflows/pages.yml`. The branch deploy above is simpler and is the recommended path.

## Test locally

The tour must be served over HTTP; opening `index.html` directly from disk will not load
the Flash movie or videos. From this folder run:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000/> in a current Chrome, Edge, Firefox or Safari.
Stop the server with Ctrl+C.

## Credits and provenance

- The tour is based on an original Flash movie (Flash 9 / ActionScript 2) and its 36 FLV videos.
- It was recovered from the Internet Archive's Wayback Machine capture of
  <https://web.archive.org/web/20191116205857/https://www.extradextrainc.com/castleTour/>.
- Flash is played by [Ruffle](https://ruffle.rs) 0.8.0, an open-source Flash emulator
  (MIT or Apache-2.0; license files are in `ruffle/`).
- **Room-switch patch:** in Ruffle, after the first room video starts, the movie's
  FLVPlayback player is left in a "loading" state because Ruffle does not send the
  buffer-status event the player waits for. While in that state the player queues later
  room clicks and never plays them, so only the first room link worked. The SWF was
  patched in one place (`mx.video.VideoPlayer.finishAutoResize`): once an autoplaying
  video has finished sizing itself, the player now marks itself as playing, so queued
  room changes run. Nothing else in the movie was changed.

## 3D dollhouse

`dollhouse.html` shows a static low-poly 3D model of the building, laid out from the
floor-plan map in the SWF and furnished from the room videos. Drag to rotate, right-drag
or two-finger drag to pan, scroll or pinch to zoom. Room labels, hiding the walls nearest
the camera, and Reset view can be toggled in the top bar. Click a room to see its name and
a link back to the tour. It is built with three.js 0.170.0 (MIT), bundled into
`dollhouse/dollhouse.js`, so it also opens directly from disk (`file://`).
The Maintenance room has no highlight on the original map, so it is placed in the one
outlined room that no other room uses.
