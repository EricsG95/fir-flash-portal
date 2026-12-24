# Fir & Flash Portal and Remote Photo Booth

Static HTTPS frontend hosted on GitHub Pages and backed by Supabase (`txoepibuojueyjvenudx`).

## Live URLs

- Landing page: `https://ericsg95.github.io/fir-flash-portal/`
- Photo Booth and Cloud iPad Kiosk: `https://ericsg95.github.io/fir-flash-portal/booth/`
- Guest Download and Committee Upload Portal: `https://ericsg95.github.io/fir-flash-portal/portal/`

## Layout

- `index.html`: landing page linking to `/booth/` and `/portal/`.
- `booth/`: built Angular photo booth app plus `booth-cloud.json` (public Supabase URL, `sb_publishable_` key, and portal URL).
- `portal/`: guest download and committee upload app plus `config.js` (public Supabase URL and `sb_publishable_` key).

Never commit service-role keys, `BOOTH_SYNC_SECRET`, `BOOTH_CLEANUP_SECRET`, or `.env*` files to this repository.

## Recent fixes

- Added inline guest photo previews so iOS users can save directly to Photos or use the download buttons.
- Fixed iOS Safari back-forward cache (`pageshow`) resetting guest download links back to the PIN login screen.
- Added `application/octet-stream` JPEG SOI/EOI fallback, 30-second fetch timeouts, and 5 MiB download caps.
- Enabled HEIC/HEIF selection in the committee upload picker and validator, plus graceful Snowy Carnival fallback on slow mobile data.
- Enforced `sb_publishable_` key checks in both `portal/app.js` and `booth/`.
- Preserved `#kiosk` hash routing across reloads and fixed Safari <17.4 compatibility for paired iPad kiosks over Wi-Fi or 5G.
