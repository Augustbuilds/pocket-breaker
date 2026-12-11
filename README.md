# Pocket Breaker

A design by [innocrafted codes](https://codes.innocrafted.com) · [@Augustbuilds](https://x.com/Augustbuilds).

A brick-breaker that plays itself. A sealed chamber of bricks has one way in, a gate two bricks wide, and the ball has to find
it before it can carve the chamber from the inside. **[Play it live](https://codes.innocrafted.com/play/pocket-breaker/)**:
move the pointer or use the arrow keys to take the paddle, and leave it for three seconds to hand it back.

![The chamber mid-round, six balls in play](examples/solid-walls/poster.webp)

## Features

- A sealed chamber of 1,900 bricks with one way in: a gate two bricks wide.
- The ball must thread the gate by its own motion before anything breaks, then it carves the chamber from the inside.
- Gold coins drop from broken bricks. Catch one with the paddle and two more balls launch, up to eight.
- The game plays itself well enough to watch or record, and you can take the paddle at any moment.
- A live HUD shows the score, bricks broken, balls in play and a dashed progress bar.
- A closing card shows CHAMBER CLEARED and the final score, then a new round starts.
- Two rounds: Two Brick Gate, and Solid Walls, where the cavity is lined with grey stone.

## How it's made

- **Canvas 2D** in a single file, [source/index.html](source/index.html), with no libraries and no network.
- Bricks are drawn once into an off-screen layer and only changed cells are repainted, so hundreds of balls and particles stay smooth.
- The ball moves one axis at a time in small steps, so it never slips through a corner. A tiny random turn on each contact lets the last bricks clear.
- The autoplay predicts where each ball will land and angles the paddle to send it at the gate.

## Assets and licences

| Part | Source | Licence |
|---|---|---|
| Game and code | Original | MIT |
| Images, fonts, sounds | None. Everything is drawn in code | — |

## Controls

| Input | Action |
|---|---|
| Move the pointer or a finger | Take the paddle |
| ← / → | Move the paddle |
| Leave it for 3 seconds | Autoplay takes over again |
| `#two-brick-gate`, `#solid-walls` | Choose the round |

To render any example to a video on your own machine, use [innocrafted-render](https://github.com/Augustbuilds/innocrafted-render): `node render.mjs ../pocket-breaker --list`.

## Use the skill

Give your coding assistant [SKILL.md](SKILL.md) when building an arcade simulation. To use the flavour in a chat, copy an
example's JSON and change the chamber, the rule and the ending.

| Example | What it shows | JSON prompt |
|---|---|---|
| Two Brick Gate | The ball threads the gate, then multiballs carve the chamber. | [two-brick-gate.json](examples/two-brick-gate/two-brick-gate.json) |
| Solid Walls | The keyhole is lined with grey stone. Rendered from the game. | [solid-walls.json](examples/solid-walls/solid-walls.json) |

## Run the game

[source/index.html](source/index.html) is the whole game: one file, no build, no dependencies. Open it in a browser. Add
`#solid-walls` to the address for the second round.

## Contribute

To suggest a round, open an issue with its chamber layout and rule. For an example, include the branded JSON, a poster, a
short preview and any change to the source.

[MIT licence](LICENSE)
