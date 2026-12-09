---
name: pocket-breaker
description: Build self-playing vertical arcade simulations — a sealed brick chamber, one narrow way in, legible ball physics, multiball coins and a clean end card — in one offline HTML file.
---

# Pocket Breaker

A Pocket Breaker is a brick-breaker built as a little drama. The chamber is sealed, the way in is tiny, and the ball has to earn its entrance before the satisfying part begins. It plays itself well enough to watch and record, and a visitor can take the paddle at any time.

## The rule that makes it

Every round has **one constraint the ball must solve by its own motion.** In Two Brick Gate, the bottom wall of the chamber is missing exactly two bricks, under a shaft that leads up to a pre-carved room. Until a ball threads that gate, nothing breaks. Then it carves the chamber from the inside, and the carved shape becomes the picture. New rounds change the constraint, not the look: stone lining around the cavity, a gate on the side, two gates or a moving gate.

## The look

- **A device, not a web page.** A 9:16 dark body (`#101113`) with corner screws, a 1 px inner frame, and POCKET BREAKER in heavy monospace top left. The score sits top right under a small tracked SCORE label.
- **The arena.** A near-black well (`#0a0b0c`) under a thin rust rule. The chamber fills its width.
- **Bricks** are 9 × 10 cells in rust `#8e4636` with a 1 px lighter top edge (`#a6594a`). The 1 px gaps between cells read as mortar. Permanent walls are ivory grey `#8f8c86`, and stone lining is lighter (`#b9b3a6`).
- **Ball** white (`#fff6e6`) with a soft halo and a 6-dot fading trail. **Paddle** coral (`#d3654f`) with a lighter top edge.
- **Coins** are a thin ring with three dots inside: gold in one round, teal in another.
- **Footer** shows BRICKS broken / total, BALLS IN PLAY as two digits, and a dashed progress bar that fills in coral.

## Physics that stays legible

- **Move one axis at a time** in sub-steps of at most 1.6 px. If the leading edge of the ball meets a solid cell on x, flip x; then do the same for y. Balls can't tunnel through corners, and every bounce looks earned.
- Probe two points on the ball's leading edge (at ±60% of the radius), not just its centre.
- A brick breaks on contact. Walls never break.
- **Paddle angle** comes from the hit position: the centre goes straight up, the edges go out at up to 60°.
- Never allow a near-horizontal path: keep |vy| ≥ 0.22.
- Give every brick or wall contact a tiny random turn (about ±0.07 rad) so balls don't trace the same loop and the last corners still clear.

## Autoplay

The paddle finds the ball that will reach it first: it predicts where that ball lands by folding its path between the side walls, then positions itself so the bounce angle sends the ball at the gate. Add a few pixels of aim noise per shot (more with one ball, less with many) so it misses sometimes and the hunt reads as real. When no ball is coming, it moves under the lowest falling coin. Pointer or arrow-key input takes over at once, and autoplay returns after three idle seconds.

## Rhythm

- About 1.6% of broken bricks drop a coin. Catching one launches two extra balls from the paddle, up to eight.
- Score 100 per brick and format numbers with thousands separators.
- When the last brick breaks, balls fade out and a dark card rises over the play zone: the full brick count in teal, CHAMBER CLEARED (or the round's own title) in heavy monospace, then the final score. The round restarts seven seconds later.

## Build it

One file, [source/index.html](source/index.html): Canvas 2D, no libraries, no network. Draw the bricks once into an off-screen layer and repaint only the cells that change. Render at devicePixelRatio, up to 2×. Select a round with the URL hash (`#solid-walls`). Seed the randomness so runs are repeatable when you need them.

## Before you ship

- The ball only enters through the gate.
- No ball ever passes through a brick or wall corner.
- A full round clears in about five minutes with autoplay.
- The HUD numbers match the bricks on screen.
- Taking the paddle feels instant, and handing it back is automatic.

## Prompts

Deliver each round as branded JSON with brand, author, flavour, title and prompt fields. Keep the flavour set to "Pocket Breaker" and give each new round its own title. See [Two Brick Gate](examples/two-brick-gate/two-brick-gate.json).
