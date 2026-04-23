# Soltra Monitor

A mobile-first solar panel monitoring app concept. Single-file, zero-build, deploys as a static site.

## Features

- Live production dashboard with intraday curve and KPI cards
- Interactive 24-panel roof grid — tap any panel to see real-time stats
- Two fault scenarios built into the sample data:
  - **P15** (Row 4, Col 3) — OFFLINE, no output since 8:14 AM
  - **P11** (Row 3, Col 3) — DEGRADED, running at 72% efficiency
- Room-by-room consumption donut chart
- Cleaning recommendations paired with pollen / rain / AQI weather context
- Utility grid info (Austin Energy · ERCOT)
- Working bottom nav, clickable panels, toggleable automation settings

## Run locally

No build step. Just open the file:

```bash
open index.html
```

Or serve it on a port:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy to Vercel

### Option A — via GitHub (recommended)

1. Create a new GitHub repo and push this folder:
   ```bash
   cd soltra-monitor-app
   git init
   git add .
   git commit -m "Initial Soltra Monitor app"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/soltra-monitor.git
   git push -u origin main
   ```
2. Go to [vercel.com/new](https://vercel.com/new), import the repo, and click **Deploy**.
3. Vercel auto-detects it as a static site — no config needed.

### Option B — via Vercel CLI

```bash
npm i -g vercel
cd soltra-monitor-app
vercel
```

## Tech

- Single `index.html` file — vanilla JS, no framework, no build step
- All icons are inline SVG
- All charts are hand-drawn SVG
- Responsive: phone frame on desktop, fills the screen on mobile

## Files

- `index.html` — the interactive app
- `vercel.json` — deploy config
- `.gitignore` — standard

## Sample data

The app ships with a fake but internally consistent system:

- 24 panels arranged in 6 rows × 4 cols (SunPower X21-345)
- Enphase IQ8+ microinverter
- Tesla Powerwall 3 at 82%
- Austin Energy utility · net metering at $0.097/kWh buyback
- 22 panels healthy, 1 degraded (P11), 1 offline (P15)

Edit the `PANELS` and `ROOMS` arrays in `index.html` to change the fake data.
