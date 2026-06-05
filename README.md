# Snapchat Clone — Sponsored Snap Demo

Mobile-first Snapchat UI clone with a preloaded Sponsored Snap.

## Quick Deploy (Vercel)

1. Push this repo to GitHub
2. Go to [vercel.com](https://vercel.com) → Import project → select repo
3. Deploy — done ✅

## Customize the Sponsored Snap

### Option A: URL parameters (no code edit needed)
```
https://your-app.vercel.app/?brand=WhiskyXL&tagline=De beste whisky's&cta=Shop Now&url=https://whiskyxl.nl&snap=https://your-image-url.com/snap.jpg&logo=https://your-logo-url.com/logo.png
```

Parameters:
- `brand` — Brand name
- `tagline` — Tagline below brand name
- `cta` — CTA button text
- `url` — CTA destination URL
- `snap` — URL to snap background image (CORS-allowed image)
- `logo` — URL to brand logo image
- `emoji` — Fallback emoji when no logo
- `text` — Text sticker overlaid on snap

### Option B: Edit SNAP_CONFIG in index.html
Edit the `SNAP_CONFIG` object at the top of the `<script>` section.

## Add Your Snap Image

Place your snap image in the repo root as `snap.jpg`, then set:
```javascript
snapImageUrl: './snap.jpg'
```

## Features
- Full Snapchat mobile UI (Camera, Snaps, Chat, Map, Profile)
- Sponsored snap with progress bar (8s auto-close)
- Yellow ring on sponsored snap in inbox
- Branded CTA button → links to your URL
- Reaction row (emoji reactions)
- Tap left = close, tap right = reactions
- All configurable via URL params (great for demos)
