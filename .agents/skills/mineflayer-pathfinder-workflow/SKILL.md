---
name: mineflayer-pathfinder-workflow
description: Develop, test, lint, and submit clean upstream PRs for PrismarineJS/mineflayer-pathfinder. Use when editing A* pathfinding, goals, movement costs, physics simulation, human-like look/walk helpers, TypeScript typings, or Mocha tests in mineflayer-pathfinder.
---

# Mineflayer Pathfinder Development & PR Workflow

`mineflayer-pathfinder` implements A* pathfinding, movement planning, goal predicates, and execution for Mineflayer bots.

## Key Entrypoints & Layout

- `index.js`, `index.d.ts`: Plugin entrypoint (`pathfinder`), `Movements`, `goals`, and TypeScript declarations.
- `lib/astar.js`, `lib/heap.js`: A* search loop and `BinaryHeapOpenSet` min-heap.
- `lib/goals.js`: Goal classes (`GoalNear`, `GoalBlock`, `GoalLookAtBlock`, `GoalCompositeAll`, `GoalCompositeAny`, `GoalInvert`, etc.).
- `lib/movements.js`, `lib/move.js`, `lib/physics.js`, `lib/shapes.js`: Neighbor generation, block/liquid/parkour rules, and physics checks.
- `lib/goto.js`, `lib/human.js`, `lib/lock.js`: Promise-based `goto` wrapper, human-like movement/head-settle helpers, and async lock.
- `test/`: Mocha unit tests (`goals.test.js`, `heap.test.js`, `diagonalCorners.js`, `liquids.js`, `waterExit.js`, `internalTest.js`).

## Test & Lint Commands

Run StandardJS lint and Mocha tests before committing:

```bash
npm run lint
npm run fix
npx mocha test/goals.test.js --exit
npm run mocha_test
npm test
```

- `npm test` runs `npm run lint && npm run mocha_test` (`standard` followed by `mocha --reporter spec --exit`).
- Use `npm run mocha_debug` (`mocha --inspect-brk --reporter spec --exit`) for debugger attachment.

## Upstream Sync & PR Branch Workflow

1. Create a clean branch directly from upstream `master`:

```bash
git fetch upstream
git checkout -b fix/<short-slug> upstream/master
```

2. Keep PR diffs minimal and isolated to one pathfinding/goal bug or movement rule; never bundle unrelated refactors.
3. Add deterministic unit tests (using mock worlds or `prismarine-schematic` fixtures) under `test/` without relying on flaky timing.
4. Update `index.d.ts` and `readme.md` whenever public signatures, options, or rejection behaviors change.
5. Push the branch to `origin` (`Kizuno18/mineflayer-pathfinder`) and open a PR against `PrismarineJS/mineflayer-pathfinder` `master`.

## Repo-Specific Gotchas

- **Eye position vs block center geometry**: `GoalLookAtBlock.isEnd(node)` must compute reach and visible faces from the bot eye position `new Vec3(node.x + 0.5, node.y + this.entityHeight, node.z + 0.5)` against the block center `this.pos.offset(0.5, 0.5, 0.5)`. Offsetting `this.pos` by `entityHeight` breaks overhead/ceiling reach checks.
- **Min-heap invariant in `lib/heap.js`**: `lib/astar.js` never reopens closed nodes, so any off-by-one in `BinaryHeapOpenSet` sift-down silently degrades path optimality instead of throwing. Always test heap edits with interleaved push/update/pop sequences.
- **Sentinel values in composite goals**: Use `-Infinity` (not `Number.MIN_VALUE`, which is positive `~5e-324`) for `Math.max` reductions in `GoalCompositeAll.heuristic()` so negative heuristics from `GoalInvert` and zero-cost satisfied goals behave correctly.
- **Unbounded tick waits in `lib/human.js`**: Helpers driven by `physicsTick` (such as `settled()`) can hang forever if ticks stop (kick, unloaded chunk, `physicsEnabled = false`); keep wall-clock caps and explicit rejections intact.
- **StandardJS ESLint comments**: Mocha test files require `/* eslint-env mocha */` at the top to pass `npm run lint`.
