> [!IMPORTANT]
> **Archive pending (scheduled 2026-08-16).** This superseded repository will be
> archived once repository administration permission is available. Do not start new
> work here. Active development moved to [`pc-style/zobacz`](https://github.com/pc-style/zobacz);
> clone that repository and use its `main` branch for source, issues, and future changes.
>
> This repository is being retired because `zobacz` directly continues the same Git
> lineage with passkey authentication and Apple Shortcuts API work. Every implementation
> commit through [`852e70c`](https://github.com/pc-style/zobacz/commit/852e70c798b58effa7390fdf9b694b01a595c2a6)
> is preserved byte-for-byte as an ancestor of the successor's `main` branch; this
> repository also retains its original history.

# Zobacz

A PWA webapp for displaying reminder pages with GIFs and deeplinks. Designed to be triggered by iPhone shortcuts.

## Features

- Glassy, elegant, airy aesthetic
- PWA support (installable on mobile)
- Admin panel for managing subpages
- Each subpage can have:
  - Title
  - Description (optional)
  - GIF from URL or random from keywords (via Tenor API)
  - Deeplink to open apps (mobile)

## Tech Stack

- **Frontend**: React + Vite + TypeScript
- **Styling**: Tailwind CSS v4
- **Backend**: Convex (real-time database)
- **PWA**: vite-plugin-pwa

## Getting Started

```bash
# Install dependencies
bun install

# Start Convex dev server (in one terminal)
bunx convex dev

# Start Vite dev server (in another terminal)
bun dev
```

## Deployment (Vercel)

1. Push to GitHub
2. Import project in Vercel
3. Set **Build Command** to: `npx convex deploy --cmd 'bun run build'`
4. Add environment variable `CONVEX_DEPLOY_KEY` (get from Convex Dashboard > Project Settings > Generate Production Deploy Key)
5. Deploy

## Pre-configured Pages

1. **CZAS NA PORANNE LEKI** - Morning medication reminder with love GIF
2. **czas na wieczorne leki** - Evening medication reminder with cute GIF  
3. **NO ODPISZ MI NOO :<<<** - Reminder to reply with Messenger deeplink

## Admin Panel

Access at `/admin` and click "Authenticate" (mock auth for now).
