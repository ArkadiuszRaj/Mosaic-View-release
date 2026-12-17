<p align="center">
  <img src="mosaic-view.svg" width="112" alt="Mosaic View">
</p>

<h1 align="center">Mosaic View</h1>

<p align="center">Photo collages for print: automatic layouts, editing by mouse and touch, ICC colour, TIFF/PNG/JPEG in Adobe RGB</p>

Photo collages for print for Linux, Windows and macOS: the page in millimetres or inches at the
resolution of the print, the photos laid out automatically (regular and adaptive grid, mosaic,
featured photo, angled splits, weighted Voronoi, templates and more) or by hand, cropped,
masked, framed and shadowed by mouse or by touch; the final collage composed from the originals
by ciq-worker with their colour profiles, exported as TIFF, PNG (8 or 16 bits) or JPEG with the
ICC profile of the chosen colour space. Photos come in without any permission of the system:
dragged onto the page (also from the Photos app of a Mac) or chosen in the file window. React +
TypeScript in the browser, a small Node.js server on localhost, packaged as a `.deb`, an
AppImage, a Windows installer and zip and a macOS archive, each with a bundled Node.js.

## Installing

The packages are on the [latest release](https://github.com/ArkadiuszRaj/Mosaic-View-release/releases/latest); the SHA-256 of every file is in its notes.

| system | file | how |
|--------|------|-----|
| Windows 10/11 | `mosaic-view-<version>-win64-setup.exe` | run it: installed for you, no administrator rights; the Start menu. Not signed: SmartScreen asks once, **More info → Run anyway** |
| Windows, portable | `mosaic-view-<version>-win64.zip` | unzip anywhere, run `mosaic-view.exe` |
| Debian, Ubuntu | `mosaic-view_<version>_amd64.deb` | `sudo apt install ./mosaic-view_<version>_amd64.deb`; the menu entry, `mosaic-view` on the command line |
| any Linux | `mosaic-view-<version>-x86_64.AppImage` | `chmod +x` and run it |
| macOS (Apple silicon) | `mosaic-view-<version>-macos-arm64.zip` | Mosaic View.app: drag it into Applications; not signed by Apple, so the first time System Settings › Privacy & Security › Open Anyway. For the Terminal: `…-macos-arm64.tar.gz` with `./install.sh` |

## Updates

Mosaic View looks for a newer release by itself and offers it at the bottom right: **Upgrade**
fetches it, checks it against the SHA-256 of the release and installs it. **Later** and **Skip
this version** keep it as it is.

## Running it

```sh
mosaic-view --app       # in a window of its own (Edge, Chrome, Chromium; else the browser)
mosaic-view             # in a tab of the default browser
mosaic-view --no-open   # only the server: open the printed address yourself
```

## Using it

![Mosaic View: a collage of six photos and the Photos panel](img/window.png)

The window and every command: the manual, docs/manual.md (Polish:
docs/podrecznik.md), also in the program (Help › Manual, F1). The window
speaks English or Polish (View › Language).

- **File › Add photos** (Ctrl+I) or **Add folder**, or drop photos onto the page: JPEG, PNG,
  TIFF and WebP, on macOS also the HEIC of an iPhone. The photos are laid out at once.
- **Layout**: regular and adaptive grid, mosaic, featured photo, freeform, Polaroid, contact
  sheet, a collage in a shape, panorama, angled splits, a rotated layout, weighted Voronoi,
  templates and hybrid layouts; **Shuffle** (R), photos pinned in place, the page order by date
  taken, by similar colours or by a seed that gives the same order again.
- Frames moved, scaled, rotated and cropped by mouse or touch, dividing lines dragged between
  them; masks (shapes and Bézier), outlines, shadows, text, photo adjustments, editing locks.
- **Document**: the paper (photo sizes, ISO A), the resolution, the colour space of the export
  (sRGB, Adobe RGB, Display P3, ProPhoto RGB), margins, bleed and the safe zone, the background.
- The effective PPI of every frame with a badge where it is low; **File › Export** (Ctrl+E):
  preflight, TIFF/PNG/JPEG with the ICC profile, checked before the download; no metadata of
  the photos (GPS, camera, dates) in the file.
- **File › Save** (Ctrl+S): a `.collage` project with the original photos in it (or only their
  references); the current project is also kept locally and restored at the next start.

## Licence

Copyright © 2026 Arkadiusz Raj. Freeware: free to use, also commercially, and to pass on
unmodified; no warranty. The full text: [LICENSE](LICENSE); the components of other authors in
a package and their licences (Node.js, fastify, React; ciq-worker's OpenCV, giflib,
nlohmann/json, Little CMS and LibRaw, used under the CDDL-1.0): its THIRD-PARTY-NOTICES.

