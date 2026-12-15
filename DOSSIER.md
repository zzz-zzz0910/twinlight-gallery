# Twinlight Gallery — dossier

A spot-the-difference game: two framed paintings of the same rainy manor hang
side by side, and the copy quietly changes a handful of details. The player
clicks either painting where the two disagree.

## What the screenshots show

1. **Cover** — Night 1 mid-hunt: three differences already ringed in gold on
   both paintings, the counter reading "3 found · 3 still hiding", timer and
   score in the HUD.
2. **Violet Dusk (Night 3)** — a later palette with more differences hiding.
3. **Hint** — the lantern-light hint pulsing over a difference not yet found.
4. **Dawn settlement** — final grade, totals and score after five nights.

## How it plays

- Five nights, 6 → 9 differences each, drawn from twelve possible changes:
  moon phase, a third crow, a lit/snuffed window, tower-clock hour, porch
  lamp, the fence cat, chimney smoke, door wreath, moon-in-the-puddle, a
  broken fence picket, a new constellation, curtain colour.
- Timer counts down from 3:00 to 2:20 across nights; a wrong click costs
  five seconds and shakes the frame; three hints per night pulse over a
  hiding place for −50 points.
- Combo scoring (+100, rising with streaks), time bonus on clearing a night,
  missed differences revealed in pale blue when the lamp burns out, and a
  C–S grade at dawn.
- Keys: H hint, R restart night, M sound. Clicks work on either painting.

## How it is built

One static file, `game/index.html`: both paintings are rendered from a single
procedural scene function (canvas 2D), the copy applying the night's set of
changes. Animated rain, mist, smoke, star twinkle and a cat tail run off a
seeded RNG, so the scene is deterministic per seed. Sound is a tiny WebAudio
synth (chime arpeggios, soft thud). No assets, no libraries, no network
requests; `?shot=cover|play|hint|end&seed=N` stages the screenshots.
`main.ts` copies `game/` and `screenshots/` to `/output` and writes
`dossier.json` via the vendored `vendor/makefun-game.ts`.
