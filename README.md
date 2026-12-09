# Pocket Breaker

An [innocrafted codes](https://github.com/Augustian24/innocrafted-codes) design skill by [@Augustbuilds](https://x.com/Augustbuilds).

A brick-breaker that plays itself. A sealed chamber of bricks has one way in, a gate two bricks wide, and the ball has to find
it before it can carve the chamber from the inside. **[Play it live](https://codes.innocrafted.com/play/pocket-breaker/)**:
move the pointer or use the arrow keys to take the paddle, and leave it for three seconds to hand it back.

![The chamber mid-round, six balls in play](examples/solid-walls/poster.webp)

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
