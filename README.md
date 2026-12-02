# MGO2 Replay Telemetry Atlas

Live: https://zoft123.github.io/mgo2-replay-telemetry/

Every recorded survival-match replay from the mgo2pc.com Metal Gear Online 2 revival, decoded from the raw replay
network log: positions, kills, fatal hits, rounds, scoreboards and loadouts.

- **Map atlas**: presence, kill and death heatmaps on the official lobby minimaps, floor by floor, per game mode,
  with the deadliest spots and spawn-side win rates.
- **Maps compared**: kill distance, high-ground share, trades, first blood, spawn-side balance.
- **Modes**: kill rate through a round, first-blood conversion, map × mode table.
- **Weapons**: fatal-hit share, headshots by range, monthly meta.
- **Fights**: distance and height of kills, trade timing, kills per life, longest streaks.
- **Loadout**, **players & teams**, and a searchable **match archive** with replay download links.

## Files

| Path | What |
|---|---|
| `index.html` | the whole site (no build step, no dependencies) |
| `data/stats.json` | aggregated statistics |
| `data/heat.json` | per map: minimap projection, floors, layer index, hot spots, spawn sides |
| `data/archive.json` | one row per replay |
| `heat/*.png` | 8-bit heat layers in minimap pixel space, value = 255·sqrt(count / ref) |
| `maps/*.png` | the game's lobby minimaps |

Not affiliated with Konami. Replays are served by the mgo2pc.com CDN.
