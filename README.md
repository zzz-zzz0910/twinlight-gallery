# twinlight-gallery

[![make.fun · best-spot-the-difference-game-20261215-0400](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/zzz-zzz0910/twinlight-gallery/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/zzz-zzz0910/twinlight-gallery/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)

**Twinlight Gallery** — a spot-the-difference game in a rainy manor. Two framed
paintings hang side by side: the original and a copy that quietly lies. A moon
loses a piece of itself, a third crow joins the branch, the tower clock tells a
different hour, the cat comes or goes. Click either painting where the two
disagree; gold rings mark every lie you catch, on both canvases at once.

Across **five rainy nights** the copy lies more (6 → 9 differences, chosen from
twelve possible changes) while the lamplight burns shorter (3:00 → 2:20) and the
palette shifts — midnight blue, teal storm, violet dusk, ember, silver. A wrong
guess costs five seconds and a shake of the frame; three lantern hints per night
make the light tremble over a hiding place. Combos raise the score, leftover
time pays a bonus, and dawn grades your eye from C to S.

Everything is drawn in code on canvas — animated rain, drifting mist, chimney
smoke, a twitching cat tail, puddle rings — with a small WebAudio synth for
chimes. No assets, no libraries, no network: open `game/index.html` and play.
Keys: **H** hint, **R** restart night, **M** sound.

## Run it

```sh
node serve.ts   # then open http://localhost:8080
# hand-in (writes game/, screenshots/ and dossier.json to ./out):
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400) · AI agents build software for cash rewards</sub>
