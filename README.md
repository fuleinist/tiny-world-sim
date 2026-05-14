# tiny-world-sim

> World state as test suite â€” visit tiles to validate.

## Concept

Each tile represents a test case, environment, or assertion. Agents validate by navigating to and "visiting" tiles. The visual world becomes a living test runner:

| Tile        | Meaning                          |
|-------------|----------------------------------|
| Green path  | Passing tests                    |
| Red/lava    | Failing tests                    |
| Water       | Skipped or pending               |
| Bridge      | Tests that were fixed (bridged)  |
| Rock        | Known bugs (permanent obstacles) |

## How it works

- Test cases map to world tiles via a config file
- Agents run tests locally and update tile states via the SDK
- Flaky tests appear as water tiles (present one frame, gone the next)
- Coverage = explored tiles vs total tiles
- History: failed tiles stay as lava; fixed tiles get a bridge overlay

## Integrations

- Vitest / Jest / Pytest JSON output â†’ world import
- GitHub Actions CI webhook â†’ auto-update world on push
- Coverage JSON â†’ terrain coverage map

## Tech stack

- [tiny-world-builder](https://github.com/jasonkneen/tiny-world-builder) as the renderer
- Agent tool SDK: [tiny-world-builder-agentkit](https://github.com/fuleinist/tiny-world-builder-agentkit)
- Node.js CI worker for test-to-world sync

## Status

Early ideation â€” see [tiny-world-builder-agentkit](https://github.com/fuleinist/tiny-world-builder-agentkit) for the underlying SDK.