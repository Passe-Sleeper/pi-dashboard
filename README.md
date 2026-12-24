# Home Server Dashboard

A single-file, zero-dependency dashboard for a home server running on a Raspberry Pi. Drop one HTML file onto the Pi (or serve it from any static host) and open it in a browser.

## What it does

- **Live system stats** — CPU temperature, RAM, disk usage, and uptime, rendered with colour-coded bars and indicators.
- **Service cards** — one card per service (Cinema, Music, Notes, Calendar), each showing an icon, status dot, and uptime.
- **Hover popup** — slides up from the bottom of each card to reveal individual backend chips with their own status dots.
- **Hover preview** — a full-screen, screen-centred overlay shows a preview GIF (or image) of the service while the card is hovered.
- **Demo mode** — ships with simulated data and a cycling "starting → running" state on the Calendar card so you can see the UI in action without a real backend.

## Requirements

- A web browser (any modern one).
- No build tools, no npm, no server framework.
- For live data, you'll need to replace the simulated values with real API calls or a small backend — the demo runs entirely on random-walk simulation.

## File structure
```
/
├── index.html ← the dashboard (single file)
└── logos/
├── cinema-logo.png
├── music-logo.png
├── notes-logo.png
├── calendar-logo.png
├── jellyfin-logo.png
├── azuracast-logo.png
├── joplin-web-logo.png
├── joplin-logo.png
├── calino-logo.png
├── radicale-logo.png
├── preview-movies.gif
├── preview-music.gif
├── preview-notes.gif
└── preview-calendar.gif
```

All image paths are relative to `index.html`. Make sure the `logos/` folder sits alongside it.

## Services configured

| Card | Backends |
|---|---|
| Cinema | Jellyfin |
| Music | AzuraCast |
| Notes | Joplin Web, Joplin Server |
| Calendar | Calino, Radicale |

Each service can have one or more backends. The card's overall status is derived from its backends: all up → green, any starting → pulsing purple, all down → red, mixed → amber.

## Customising

- **Add or remove services** — edit the `SERVICES` array at the top of the script block. Each entry needs a `key`, `name`, `icon`, `preview`, and a `backends` list.
- **Swap preview format** — the preview overlay uses an `<img>` tag, so PNG, GIF, WebP, or even an `<video>` (with a small JS tweak) all work.
- **Connect real data** — replace the `sim` object and the `tick()` random-walk with `fetch()` calls to your monitoring endpoint. The render functions (`renderStats`, `renderServices`) are already decoupled from the data source.

## Demo badge

The top-left badge reads **"Demo — Simulated Data"** and is purely cosmetic. Remove the `.demo-badge` div and its CSS to hide it in production.
