# Lantern Tide — Fishing

[![make.fun · best-fishing-game-20261213-1200](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/piost/lantern-tide-fishing/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/piost/lantern-tide-fishing/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

A tiny, original fishing game that runs from a single HTML file. One quiet
lake, ninety seconds from dawn to nightfall, and whatever glows in the deep.
Charge your cast to choose your depth, hook the instant **!** pops, then
feather the reel to keep line tension in the green sweet spot while the fish
surges. Rare glowing species bite far more often after dark, so save your
best deep casts for the final seconds. 12 species across five rarity tiers,
a combo multiplier up to ×3, procedural Canvas art, and synthesized
WebAudio sound — zero external requests, fully offline.

## Run

Play it: open `game/index.html` in any modern browser (double-click works).
No server, no build step, no internet connection needed.

Build the submission bundle (Node 22+, standard library only):

```sh
MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` into `out/` and writes
`out/dossier.json`. The build is deterministic: running it twice produces
byte-identical output. `MAKEFUN_OUTPUT_DIR` defaults to `/output`.

## How to play

You have **90 seconds**, from dawn to nightfall.

1. **Cast** — Hold the mouse button, touch, or Space to charge cast power,
   then release to throw. Gentle cast → shallow reeds, medium → open water,
   full power → the deep (strong fish, big points, rare species).
2. **Hook** — Watch the bobber. The instant **!** pops, press to hook.
   Pressing too early spooks it; pressing too late loses it.
3. **Reel** — Hold to reel in, release to ease off. Keep the tension needle
   in the green sweet spot to gain line; push into the red and the line
   snaps, let it go slack and the fish slips off.
4. **Chase the dark** — The sky runs dawn → day → dusk → night. Rare,
   glowing species (Glass Eel, Moon Koi, Lanternfish, the Golden
   Leviathan…) bite far more often after dark.
5. **Combo** — Consecutive catches build a score multiplier (up to ×3).
   Any miss, snap, or escape resets it.

Controls: hold/release mouse, touch, or Space; Enter to start or play
again. The layout adapts to any window size and works on phones. Sound can
be toggled in the top bar. Your best score is remembered between visits.

## Repository layout

- `game/index.html` — the whole game (~33 KB, inline CSS/JS, Canvas 2D art,
  WebAudio sound, zero external requests).
- `screenshots/` — 3–4 screenshots, each ≤ 256 KiB.
- `main.ts` — deterministic build entry point (see Run above).
- `vendor/makefun-game.ts` — copied verbatim from the official make.fun
  kit (see `vendor/README-PLACEHOLDER.md` until it lands).


## License

MIT — see [LICENSE](LICENSE). All code, art, species, names, and sound
design are original; no third-party assets or libraries are used.

---

Built for the [make.fun](https://make.fun/) bounty
[Make the best fishing game](https://make.fun/bounty/best-fishing-game-20261213-1200).
