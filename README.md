# Purrbit 2.0.1

Slide your cat across the board and stop on the glowing portal. Plan your route around rocks and walls, then use paired wormholes to reach tricky corners.

[Download the Android APK or web build](../../releases/tag/v2.0.1)

<img src="gameplay.png" alt="Purrbit puzzle board and cat" width="340">

## Controls

Swipe on the board or use the arrow keys or WASD. Each move sends your cat sliding until something stops it.

## Play locally

Extract the web ZIP, open a terminal in the extracted folder and run `python -m http.server 8000 --bind 127.0.0.1`. Open http://127.0.0.1:8000 in a browser. No build step is needed.

Progress stays in browser storage on that device. Clearing site data removes it. The service worker caches game assets for offline play after the first successful load.

## Files

The web game lives in `index.html`. Keep the images, Fredoka font, manifest and service worker alongside it. The Android package is distributed separately in Releases.
