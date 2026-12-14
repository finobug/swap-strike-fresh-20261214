# ⇄ SWAP STRIKE

[![make.fun · best-turn-based-tactics-game-20261213-1600](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/finobug/swap-strike-fresh-20261214/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/finobug/swap-strike-fresh-20261214/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

A turn-based tactics game where **every attack trades places**. Melee, arrows at
range 5, killing blows, healing, and enemy strikes — all of them swap the
attacker's tile with the target's tile. Position is the weapon.

![SWAP STRIKE — Mission 2, about to dump a Brute on lava](screenshots/1-cover.png)

## The one rule, and what it does to tactics

- **Steal the cover.** Hit a foe standing in cover: you land in their cover,
  they land exposed on your old tile.
- **Dump them on lava.** Strike while standing on lava and your foe is swapped
  onto the burning tile (-2), while you escape to theirs.
- **Archer in, archer out.** Lyra shoots from range 3 — and wakes up standing
  where her target stood, deep in enemy lines. Plan the landing, not just the shot.
- **Mend Swap.** Pip heals an ally for 5 and trades tiles with them: rescue a
  wounded hero by taking their place.
- **Read the intent.** Every enemy shows its target and exact damage before the
  enemy phase, face up. Break their plan by changing who stands where.

Damage is deterministic and fully previewed before you commit: base, high
ground (+1), pincer (+2 when an ally is beside the target), cover (-2), the
WARDEN's enrage (+2) — plus exactly which terrain tile each unit will land on.

## The game

- **3 heroes**, distinct silhouettes and abilities (★, 3-round cooldown):
  Bram the Blade (Anchor Slam), Lyra the Longbow (Piercing Swap, range 2-5),
  Pip the Sparksage (Mend Swap).
- **3 missions** on 9×7 grids that end: Gatehouse Yard, the Lava Foundry, and
  the Warden's Court — a boss who summons Husks and enrages below half health.
- **Terrain that matters because you trade it**: walls block shots, cover,
  lava, high ground, healing springs.
- **Enemy AI plays by the same rule** and evaluates cover-steals and lava-dumps
  when it picks a strike; its intent arrows show the plan before it moves.
- Turn-order strip, move/range overlays that never hide the board, damage
  preview with the swap landing tiles, battle log, swap arc animation with
  crossing trails, particles, screen shake, and optional WebAudio sound (M).

## Controls

Mouse: select a hero → blue tile to move → red-cornered foe to strike and swap.
Keyboard: `1/2/3` hero, arrows/WASD + `Enter`, `Tab` next hero, `Q` ability,
`E` end turn, `Esc` undo move, `M` mute, `R` restart.

## Run

Open `game/index.html` in a desktop browser — one static file, no network, no
build step. Screenshots in `screenshots/` are real 1280×720 renders of the
game's own code (staged states via `?shot=cover|swap|boss|intent`, see
`shots.json`). Logic self-test: open `game/index.html?selftest=1` — 18 checks
cover melee/archer/killing-blow/mend/enemy swaps, cover, lava, boss enrage,
and a full enemy phase.

Hand-in (Node 22): `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`
copies `game/` + `screenshots/` to `out/` and writes `out/dossier.json` with
the vendored kit library in `vendor/makefun-game.ts`.

## License

MIT — see `LICENSE`.
