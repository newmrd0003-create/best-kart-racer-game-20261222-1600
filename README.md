# Tidepool Turbo GP

[![make.fun](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600) [![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/newmrd0003-create/best-kart-racer-game-20261222-1600/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard) [![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/newmrd0003-create/best-kart-racer-game-20261222-1600/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)

A top-down kart racer around a lantern-lit tidepool circuit: **8 karts on
the grid, 3 laps, glowing item boxes, drift boosts, ink blobs, bubble
shields, coin magnets and a chequered finish you can cross first.**

One static file (`game/index.html`), canvas 2D, inline CSS/JS, no
libraries, no network requests — it plays fully offline in desktop
Chrome. Sound is synthesised live with WebAudio: engine hum, countdown
beeps, item jingles, boost whooshes and a finish fanfare.

## The race

- **The circuit** — a closed spline through palms, rocks, beach
  umbrellas and paper lanterns, with red-white kerbs, a chequered start
  line, painted grid slots and a live minimap. Sand and grass off the
  asphalt are slow; the racing line matters.
- **Seven rivals** — Marina, Bram, Sable, Pesto, Coral, Onyx and Sunny
  each drive their own line, drift the fast corners, fire their items
  and rubber-band just enough to keep the pack honest.
- **Items** — drive through a glowing `?` box for a 🌶 Chili Boost, a
  🫧 Bubble Shield (blocks one ink hit), a 🖤 Ink Blob to drop behind
  you, or a 🧲 Coin Magnet. Trailing racers draw better boosts.
- **Drifting** — hold Shift through a corner to charge blue sparks;
  release for a drift boost. Chain six coins for a mini-boost too.
- **The full Grand Prix loop** — title screen, countdown lights, live
  standings, lap counter with a FINAL LAP call, position ordinal,
  speedometer, pause, and a finish screen with every racer's time.

## Controls

| Input | Action |
|---|---|
| `↑` / `W` | Accelerate |
| `↓` / `S` | Brake / reverse |
| `←` `→` / `A` `D` | Steer |
| `Shift` | Drift (release to boost) |
| `Space` / `E` | Use item |
| `P` | Pause |
| `M` | Mute |
| `R` | Restart race |
| `Enter` | Start |

## Run it

Play locally (Node 22, no dependencies):

```sh
node serve.ts
# open http://localhost:8080
```

Build the make.fun dossier locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Screenshots are staged deterministically through the game's own
renderer: `game/index.html?shot=grid|race|drift|finish` (see
`shots.json`).

## License

MIT — see [LICENSE](LICENSE).
