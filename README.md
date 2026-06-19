# w-travel

> Travel plan infrastructure: contracts, tools, fixtures, and shared knowledge for
> plans that scale from 10-minute outings to 100-day expeditions.

## What this is

This is the **contract + tooling layer** for representing and validating travel
plans in a way AI agents can consume as primary users. It mirrors the structure
of [bb-adapter-evolver](https://github.com/zzhan111/bb-adapter-evolver) (the
sibling project that produces bb-browser adapters).

- **Contract**: `docs/claude/contracts/travel-plan/v0.1.md` — the schema
- **Tools**: `tools/w-plan-eval` (planned, v0.1 ships the contract first)
- **Fixtures**: `fixtures/` — real travel plans (云南 9-day, 香港 3-day) for regression
- **Memory**: `memory/soul.md` — long-running human + agent notes

This repo does **NOT** host the AI travel app itself. The app is a separate
downstream consumer of this contract.

## Quick start

```bash
# Read the contract
cat docs/claude/contracts/travel-plan/v0.1.md

# (Coming in v0.2) Validate a plan
./tools/w-plan-eval path/to/plan.json
```

## Status

- **v0.1** (2026-06-19): contract drafted. Two reference plans (云南 9-day,
  香港 3-day) round-trip without data loss. See `memory/soul.md` for the open
  items that drove the v0.1 design.

## License

TBD.
