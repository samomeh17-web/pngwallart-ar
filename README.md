# PNG WALL ART — AR prototype

A static Vercel site for a single framed wall-art preview using Google's open-source `<model-viewer>`.

## Artwork route

`/ar/70s-retro-floral-mushroom-001`

## Model

- Artwork image: `assets/70s-retro-floral-mushroom-001.webp`
- 3D model: `assets/70s-retro-floral-mushroom-001.glb`
- Approximate physical size: 40 × 60 cm (portrait)
- AR modes: WebXR, Android Scene Viewer, iOS Quick Look
- Placement target: wall

## Deploy

Import this repository into Vercel. Framework preset: Other. Build command: leave empty. Output directory: `.`. No environment variables are required.

This prototype uses Google's model-viewer from its public CDN. Device and browser compatibility must be tested on real phones. Pinterest's in-app browser may need to hand off to Safari or Chrome.
