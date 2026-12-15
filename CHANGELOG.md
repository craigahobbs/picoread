# Changelog

## 2026-12-15

- [779b488](https://github.com/craigahobbs/picoread/commit/779b488) - lint with simple-lint - the makefile stub no longer downloads eslint.config.js, and the eslint dev dependencies are replaced with simple-esm-lint

- [853ce82](https://github.com/craigahobbs/picoread/commit/853ce82) - The icon beside the app's name, and a tagline - "Printed pages, read aloud." \(PicoShelf's masthead\); the package's and manifest's descriptions the tagline's long form - "Printed pages, read aloud. Right on your device."

- [fc30b30](https://github.com/craigahobbs/picoread/commit/fc30b30) - The icon a dog-eared page with sound beside it - the paper page you photograph, and listen to

- [08d2357](https://github.com/craigahobbs/picoread/commit/08d2357) - A new icon - an open book with sound rising from it - and its PNGs as PicoShelf's: the home screen's \(apple-touch-icon\), the manifest's \(192, 512, and maskable\), and the favicon's fallback, rendered from static/icon.svg \(make icons\)

- [78a4640](https://github.com/craigahobbs/picoread/commit/78a4640) - PicoOCR from npm - picoocr ~1.0 instead of the file:../picoocr dependency: its gate \(commit-picoocr\) and the app's coverage override are gone, and the site copies the package as PicoVox's

- [44a0582](https://github.com/craigahobbs/picoread/commit/44a0582) - Renamed Webbo to PicoRead - the app's name, page title, manifest, package, and docs; its storage \(localStorage keys, the IndexedDB database\) and service worker cache are named picoread too, so it starts fresh

- [6b8a0de](https://github.com/craigahobbs/picoread/commit/6b8a0de) - Webbo - photograph a document's pages and listen to it
