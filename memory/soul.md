# soul.md — w-travel long-running notes

> Mirror of `bb-adapter-evolver/memory/soul.md`. Both human and agent append here.
> Append-only convention: never edit history, only add new entries at the bottom.

## 2026-06-19 — contract v0.1 born

**Trigger**: User asked to read `bb-adapter-evolver` README, then create a
sibling project `w-travel` at the same root level. The first deliverable: a
travel-plan contract that supports both reference xlsx plans (云南 9-day,
香港 3-day) and scales to 10-minute to 100-day plans.

**What v0.1 deliberately does**:
- Single source of truth = `slots[]`. `days` and `phases` are derived views.
- `header.duration.totalMinutes` is the only canonical sum; everything else derives from it.
- `nodeType` and `compressibility` are two separate fields, even though both source xlsx use the literal string `硬节点` in both columns. The duplication is preserved on purpose.
- Vocabularies in §5.1/5.2/5.3 are `WARN`-level in v0.1, not `FAIL`, to allow 10min→100day evolution.
- `provenance.openItems` is the agent's append-only memory stack.

**What v0.1 deliberately drops** (from the source xlsx):
- Excel formulas → `w-plan-eval` will recompute in v0.2.
- Cell color coding → UI concern, out of scope.
- Bilingual headers → v0.2.
- Sheet-level cross-references → replaced by `id` references.

**Open items** (drives v0.2 work):
- `w-plan-eval` does not exist yet; §12 rules 1-7 are not enforced.
- `w-plan-import` does not exist; the two xlsx fixtures are not yet converted to JSON.
- No JSON Schema file; v0.1 is prose + examples only.
- No AGENTS.md yet (this file is the placeholder).
- `vendorComms[].script` is one long string; no structure for multi-question.
- No `visaConstraints` field; 100-day plan would need to add it ad-hoc.
- `header.notes` is the only free-form top-level string; agent may smuggle constraints here without parallel structured field — needs audit.
