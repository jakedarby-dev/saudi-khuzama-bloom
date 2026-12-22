# saudi-khuzama-bloom

Interactive Khuzama loupes scene for the desktop Khuzama collection section of the Bryant Dental Saudi pages (Webflow). It is served from jsDelivr.

## Contents

- `dist/bloom-v1.js`: the renderer from the Khuzama Bloom Lab tool as an ES module. It exports `BloomEngine`, `bloomParams`, `bloomDefaults`, `bloomOrbit` and `bloomOrbitDefault`. Asset paths are resolved against `window.__BLOOM_BASE`.
- `dist/models/frame-01-lavender.glb`: the Khuzama frame and loupes model.
- `dist/models/frame-02-green.glb`: the Kingdom frame and loupes model.
- `dist/backgrounds/khuzama-dunes.jpg` and `dist/backgrounds/sand-dunes.jpg`: the lavender and sand dunes backdrops, resized to 2560px wide.
- `dist/posters/`: Kingdom and Khuzama poster images, shown on desktop while each scene loads.
- `dist/textures/`: the Sadu pattern and scope decal textures.

## Use

Webflow loads `dist/saudi-collection-embed-v4.js (earlier loaders are kept for pinned versions)` as a hosted page script, pinned to a commit on jsDelivr. The loader finds the other files relative to its own URL, adds a canvas behind the Khuzama and Kingdom collection overlays on desktop (lavender frame on lavender dunes, green frame on sand dunes), and loads `bloom-v1.js` only after a frame is selected.


The Webflow page sets `window.__BLOOM_BASE` to
`https://cdn.jsdelivr.net/gh/jakedarby-dev/saudi-khuzama-bloom@<commit>/dist`
and imports `bloom-v1.js` from that base. It then renders on a canvas with the settings exported from Bloom Lab.

The base URL is pinned to a commit so jsDelivr serves fixed files. When you change the files, bump the filename (for example `bloom-v2.js`) or update the commit in the Webflow code.
