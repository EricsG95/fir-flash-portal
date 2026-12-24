# Fir & Flash Portal and Remote Photo Booth

Final production static HTTPS frontends hosted on **GitHub Pages** and backed by **Supabase** (`txoepibuojueyjvenudx`). Tailscale is not used.

## Live URLs

- Landing page: `https://ericsg95.github.io/fir-flash-portal/`
- Photo Booth and Cloud iPad Kiosk: `https://ericsg95.github.io/fir-flash-portal/booth/`
- Guest Download and Committee Upload Portal: `https://ericsg95.github.io/fir-flash-portal/portal/`

## Layout

- `index.html`: landing page linking to `/booth/` and `/portal/`.
- `booth/`: built Angular photo booth app (from `photobooth-web` `develop`) plus `booth-cloud.json` (`sb_publishable_` key only).
- `portal/`: guest download and committee upload app plus `config.js` (`sb_publishable_` key only).
- `docs/architecture.md`, `docs/architecture.html`, `docs/architecture.png`: final four-layer architecture diagram and reference.
- `AGENTS.md` and `handover.md`: operational rules, branch map, and hardware verification checklist.

## Security rules

Never commit Supabase `service_role` keys, `BOOTH_SYNC_SECRET`, `BOOTH_CLEANUP_SECRET`, `.env*` files, or `.booth-state/`. Both `portal/config.js` and `booth/booth-cloud.json` must use an `sb_publishable_` key only.
