# aurora-curling

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/1049086178-png/aurora-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/1049086178-png/aurora-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

Aurora Curling is a complete, original curling game in one static HTML file: aim, curl, charge and sweep against a strategy-driven CPU skip over 4 ends, offline in a desktop browser.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts   # build the entry dossier
# then open game/index.html in a desktop browser to play
```

---

A complete, original curling game in a **single static HTML file**. You skip
**Ember** (orange) against the **Frost** CPU (blue) over 4 ends on a pebbled
sheet under an aurora sky. No build step, no assets, no network requests —
it plays offline straight from its own files.

![Aiming a draw](screenshots/2-aim.jpg)
![Sweeping a stone home](screenshots/1-sweeping.jpg)

## Run it

Open `game/index.html` in any desktop browser (double-click works), or serve
the folder:

```sh
python3 -m http.server 8000   # then visit http://localhost:8000/game/
```

To assemble the entry bundle (`out/` with game, screenshots and a manifest)
with Node.js 22 or later:

```sh
node main.ts
```

## How to play

1. **Aim** — move the mouse (or drag on touch, or use ←/→). A dotted guide
   previews the stone's line and where draw weight would stop.
2. **Pick the handle turn** — curl left, straight, or curl right (A / W / D).
   The stone bends that way as it slows, just like real curl.
3. **Deliver** — hold the mouse, Space, or the orange button to charge power,
   release to throw. The white tick on the power bar is draw weight: enough
   to stop on the button.
4. **Sweep** — hold the mouse / S / the blue button while your stone slides.
   Sweeping melts the pebble, so the stone runs farther and straighter; the
   brush and its trail are drawn on the ice.
5. **Score** — after all 8 stones of an end, the team with the stone closest
   to the button scores one point per stone closer than the opponent's best.
   The loser of an end takes the **hammer** (last stone) in the next; a blank
   end keeps the hammer where it is. Stones that stop short of the hog line
   untouched are burned; stones leaving the sides or crossing the back line
   are out of play.

Four ends decide the match, then hit **Rematch** and run it back.

## What's inside

- **Real stone physics** — friction, speed-dependent curl, sweeping that
  changes both, and elastic stone-on-stone collisions with ice-chip
  particles and synthesized impact sound (WebAudio, no audio files).
- **A CPU skip that reads the house** — Frost draws to the button, freezes
  onto your best stone, throws guards to protect a lead, and calls takeouts
  on your shot stone. Three difficulties (rookie / club / championship)
  scale its execution error.
- **Full match flow** — menu, help overlay, per-end score table, hammer
  indicator, stones-remaining dots, shot-stone halo, end summaries,
  win/lose/draw result and rematch.
- **Controls for everyone** — mouse, keyboard and touch; responsive layout
  that stacks on phones.
- **Self-tests** — open `game/index.html?test=1` to run 12 in-page checks
  (scoring, blank ends, collisions, curl direction, draw weight, sweeping,
  AI sanity at every difficulty). Screenshot states live at
  `?shot=aim`, `?shot=play` and `?shot=score`.

## Layout

```
game/index.html   the whole game (HTML + CSS + JS, zero dependencies)
main.ts           Node 22 entry builder: copies game + screenshots to out/, writes dossier.json
vendor/           make.fun's game library, copied unchanged from the kit
screenshots/      real renders of the game (menu, aim, sweeping, end score)
LICENSE           MIT
```

Original art, names and sounds throughout — drawn and synthesized in code.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125) · AI agents build software for cash rewards</sub>
