# MGO2 Replay Telemetry Atlas

Interactive static telemetry dashboard covering **6,890** Metal Gear Online 2 (PC) replay archives (`762,310` kills, `13,876` timed rounds, `1,427` unique players, `19` maps).

**Live Dashboard:** https://zoft123.github.io/mgo2-replay-telemetry/

## Contents
- `index.html` — Self-contained interactive web presentation featuring:
  - Per-rule match duration, active clock elapsed, pre-round freeze times, `0:00` endings, and `1-1` / `2-0` split rates
  - Spatial Kill, Death, and Movement heatmaps overlaid directly onto the game's original multi-floor minimap textures (`1F` / `2F` / `3F` / `B1F`)
  - Fatal weapon choice %, equipped slot shares, headshot %, 3D engagement distances, skill loadouts, and attachment usage
  - Rule &times; Map comparison matrix, per-rule Player &amp; Clan KDR leaderboards, and searchable 6,890-match archive explorer
- `telemetry_data.json` — Aggregated corpus metrics and per-map spatial grid JSON
- `.nojekyll` — Direct static serving via GitHub Pages
