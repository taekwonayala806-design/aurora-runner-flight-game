# Aurora Runner — Lantern Courier of the Shattered Sky

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/taekwonayala806-design/aurora-runner-flight-game/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/taekwonayala806-design/aurora-runner-flight-game/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

Built for make.fun's [Make the best flight game](https://make.fun/bounty/best-flight-game-20261219-1200) bounty.

An original, fully offline flight game for desktop Chrome. One HTML
file, no build step, no network requests, no external assets — every
pixel is canvas-drawn and every sound is synthesized with WebAudio.

![Chase view: golden ring ahead, aurora over the archipelago](screenshots/01-play.jpg)
![Title screen](screenshots/02-title.jpg)

## The game

You are the lantern courier of a dusk archipelago, flying the little
mail-plane **Moth** under a rippling aurora. Thread all **12 golden
sky-rings** to light the harbour, gather drifting **lanterns**, dodge
**rock spires** and lightning **storm cells**, then land low and slow
on the lantern-lit strip beside the lighthouse — before night and the
storm close in.

- **Steer** with ← → ↑ ↓ or A D W S, or simply move the mouse; the
  Moth banks and pitches with the stick. **Shift** (or hold the mouse)
  boosts, **Space** brakes for the landing, **P** pauses, **R**
  restarts, **M** mutes.
- **Instruments are lit and live**: altitude, airspeed, a scrolling
  heading compass tape, an artificial horizon that rolls with your
  bank, hull and throttle gauges, score, storm countdown, and a
  next-ring marker with range in metres.
- **Scoring**: ring 500, perfect centre 900, lantern 150, landing
  1000 plus time and hull bonuses; a final grade from D to
  "S · Aurora Ace". Missing a ring costs 3 seconds; spires, storm
  cells and sea-skimming tear the hull. Come in too high or too fast
  and you go around — twice at most.
- A complete loop: title screen → flight → win screen (harbour lit,
  full debrief) or lose screen (hull, storm, or overshot strip) →
  fly again. Each run generates a fresh seeded course: ring line,
  spires, storm cells, lanterns and ninety islands.

The scene is a hand-rolled perspective renderer: sunset gradient and
aurora ribbons, parallax snow-capped ranges, a glittering sea with
perspective swell, pine islands with harbour lanterns, glowing rings
strung with lanterns, and a banking plane with nav lights, a pilot in
the canopy and a cargo lantern swinging under the belly. Engine note
tracks the throttle; rings chime, lanterns sparkle, hits thud.

## How to play

Open `game/index.html` in desktop Chrome (double-click works — it is
fully offline). Keyboard and mouse are both supported.

Reproducible demo states for screenshots and QA (append to the URL):
`#title`, `#play` (seeded mid-flight, ring ahead, HUD live), `#win`,
`#lose`, and `#test` (an autopilot flies 12 full courses and reports
wins and rings — 12/12 wins, 12/12 rings at last check).

## Structure

```
.
├── game/
│   └── index.html     # the whole game: inline CSS + JS, zero dependencies
│       ├── course     # seeded RNG (mulberry32): 12 rings, spires, storm
│       │              # cells, lanterns, 90 islands, stars
│       ├── simulation # steering/throttle, ring & hazard checks, landing
│       │              # with go-arounds, hull/score/timer, particles
│       ├── renderer   # perspective projection; sky/aurora, mountains,
│       │              # sea, islands, runway + lighthouse, rings, plane
│       ├── HUD        # compass tape, altitude/speed/score/storm gauges,
│       │              # artificial horizon, hull + throttle, markers
│       └── audio      # WebAudio synth: engine, chimes, thuds, fanfares
├── main.ts            # Node 22 entry: copies game/ + screenshots/, writes dossier
├── vendor/
│   └── makefun-game.ts  # kit library, copied unchanged
├── screenshots/       # 01-play (cover), 02-title, 03-win, 04-lose
├── LICENSE            # MIT
└── README.md
```

All names, art (canvas gradients and shapes), sounds and rules are
original to this entry.
