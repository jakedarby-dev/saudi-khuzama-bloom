# saudi-khuzama-bloom

Interactive Khuzama loupes scene for the desktop Khuzama collection section of the Bryant Dental Saudi pages (Webflow). It is served from jsDelivr.

## Contents

- `dist/bloom-v2.js`: the current renderer from the Bloom Lab (adds cursor parallax and exports `BloomPointer`). `dist/bloom-v1.js` is the earlier one, kept for pinned loaders.
- `dist/bloom-v1.js`: the renderer from the Khuzama Bloom Lab tool as an ES module. It exports `BloomEngine`, `bloomParams`, `bloomDefaults`, `bloomOrbit` and `bloomOrbitDefault`. Asset paths are resolved against `window.__BLOOM_BASE`.
- `dist/models/frame-01-lavender.glb`: the Khuzama frame and loupes model.
- `dist/models/frame-02-green.glb`: the Kingdom frame and loupes model.
- `dist/backgrounds/khuzama-dunes.jpg` and `dist/backgrounds/sand-dunes.jpg`: the lavender and sand dunes backdrops, resized to 2560px wide.
- `dist/posters/`: each scene's first frame as two layers, the dunes (`*-poster-bg.webp`) and the frame (`*-poster-frame.webp`). The loader places them by the scene's own framing rules (the dunes cover the section, the frame scales with its height and sits at 0.191 x height - 0.0913 x width from centre for the current settings; re-measure if the camera, size or offset change), so the poster lines up with the live scene at any screen shape.
- `dist/videos/`: the Kingdom and Khuzama loops for phones (720x1280 H.264, no audio) and their first-frame stills. On phones the video is scaled 102.5% and moved up (5.54% of its height on Kingdom, 9.5% on Khuzama) so its frame sits where the Webflow loupe overlay (`saudi-collection_product-image`, hidden by the loader) was.
- `dist/textures/`: the Sadu pattern and scope decal textures.

## Use

Webflow loads `dist/saudi-collection-embed-v9.js (earlier loaders are kept for pinned versions)` as a hosted page script, pinned to a commit on jsDelivr. The loader finds the other files relative to its own URL, adds a canvas behind the Khuzama and Kingdom collection overlays on desktop (lavender frame on lavender dunes, green frame on sand dunes), and loads `bloom-v1.js` only after a frame is selected.


The Webflow page sets `window.__BLOOM_BASE` to
`https://cdn.jsdelivr.net/gh/jakedarby-dev/saudi-khuzama-bloom@<commit>/dist`
and imports `bloom-v1.js` from that base. It then renders on a canvas with the settings exported from Bloom Lab.

The base URL is pinned to a commit so jsDelivr serves fixed files. When you change the files, bump the filename (for example `bloom-v2.js`) or update the commit in the Webflow code.
