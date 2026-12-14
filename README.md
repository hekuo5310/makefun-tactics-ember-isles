# 🏮 Ember Isles — Lantern Guard

An original turn-based tactics game for the browser. Four lantern-keepers
defend the sky-islands against the Gloam across a campaign of three battles.
Every tile, tree, wave and unit is drawn in code on a canvas — there are no
external assets and the game makes **no network requests**. It plays fully
offline from static files.

## How to play

Open `game/index.html` in a desktop browser, or serve it:

```sh
node main.ts          # http://localhost:4173  (Node 22+, no dependencies)
node main.ts --check  # validate the entry files
```

**Goal:** defeat every Gloam on the isle. If all four keepers fall, the
lanterns go out. Win a battle to advance to the next isle.

1. Click a keeper. **Blue tiles** are where they can move (terrain costs
   apply); **red tiles** are the reach of their weapon from those tiles.
   Hovering a blue tile previews the path.
2. Click a blue tile to move, or click the keeper again to hold position.
3. Click a Gloam in reach to see a **combat forecast** (damage, hit chance,
   counterattack), then press **Strike!** — or **Wait** / **Undo Move**.
4. When every keeper has acted (or you press **End Turn**), the Gloam take
   their phase: they hunt wounded keepers, take cover, and fear counterattacks.

## The keepers

| Keeper | Class | Role |
| --- | --- | --- |
| Mira | Lantern Warden | Armoured wall; high defence, melee |
| Tobin | Thorn Ranger | Longbow, range 2–3 (helpless up close) |
| Sable | Pyre Mage | Ember magic, range 1–2, ignores terrain defence |
| Wren | Skyscout | Winged; flies over water and woods, move 6 |

The Gloam field brutes, fast stalkers, archers and hexers with the same
class variety — and an AI that scores every reachable tile against every
target in reach (expected damage, kills, finishing the wounded, cover,
counterattack risk), advancing on the nearest keeper when nothing is in reach.

## Terrain

- **Meadow / road / bridge** — normal movement
- **Emberwood forest** — costs 2 to enter, +2 defence, 20% evade
- **High hill** — costs 2, +2 defence, 10% evade, **+1 range** for ranged units
- **Skywater** — impassable, except to the flying Skyscout
- **Lantern shrine** — +1 defence, heals 5 HP at the start of your phase

Combat: damage is attack − defence − terrain defence (minimum 1), hit chance
starts at 95% and drops against cover, critical hits (10%) deal 1.5×, and a
surviving defender counterattacks if the attacker is inside its range.

## Controls

- **Mouse:** select, move, target, and all panel buttons
- **Keyboard:** arrows / WASD move the cursor, `Enter` selects, `Tab` cycles
  keepers, `Esc` cancels, `E` ends the turn, `R` restarts, `M` mutes
- Sound is synthesized with WebAudio (no audio files) and can be muted.

## Battles

1. **Dawn Causeway** — hold the rope bridge against five Gloam.
2. **Mistwood Crossing** — forest cover and watching archers.
3. **The Ember Shrine** — defend the last burning shrine against seven.

Any battle can also be picked directly from the dropdown in the Orders panel.

## Tech notes

- Single self-contained `game/index.html`: data (terrain/classes/maps) →
  state → rules (Dijkstra pathfinding, combat forecast) → enemy AI →
  canvas rendering with animation, particles and floating damage → input.
- `main.ts` is a dependency-free Node 22 static server / entry validator.
- `?stage=move|combat|victory` stages deterministic board states, used for
  the screenshots in `screenshots/` and quick manual checks.

## License

MIT — see `LICENSE`.

[![make.fun · best-turn-based-tactics-game-20261213-1600](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/hekuo5310/makefun-tactics-ember-isles/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/hekuo5310/makefun-tactics-ember-isles/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
