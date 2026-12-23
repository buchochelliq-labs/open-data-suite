# ADR-0036: `ods ci verdict`, one answer on whether a change is safe to merge

- **Status:** Proposed. Not built yet.
- **Date:** 2026-12-23
- **Issues:** #506 (builds on #75, #85, #213, #243; later #84, #109, #110)
- **Deciders:** @n1ckyb

## Context
M4 plans the parts of a pull request check: impact, selective builds, a report, a data diff
and a comment. Each produces evidence. None says what the reader should conclude, so every
team would write that rule for itself, or leave it to a coding agent.

Coding agents now write many dbt changes. A passing build does not show that a change is
right: a join can pass its `not_null` tests and still double the revenue.

What constrains the answer:
- `AGENTS.md` rule 3: missing or uncertain evidence is never presented as fact.
- Rule 4: every finding carries a reason and evidence, as text and as JSON.
- ADR-0004 already reserves exit code 5 for a check whose verdict is negative.
- `ods lineage impact --base` already compares two builds and says what each change affects.
- The current phase is M2, and this is M4 work.

## Options considered
### Option A: a report only (#85), and the reader decides
- Pros: simple; no rules to get wrong.
- Cons: a coding agent has nothing firm to act on, and long reports go unread.

### Option B: a risk score
- Pros: easy to show and to sort by.
- Cons: a number cannot be explained or argued with, and a threshold hides missing evidence.

### Option C: a verdict from named rules (chosen)
- Pros: each answer can be traced to a rule and its evidence; missing evidence has its own
  outcome.
- Cons: the rules need tuning on real projects, and strict defaults will annoy people at first.

## Decision
Add `ods ci verdict`. It applies named, deterministic rules to evidence that other modules
produce, and returns one of three verdicts:

| Verdict | Meaning |
|---|---|
| `safe` | Every rule passed, and nothing needed was missing |
| `needs_person` | Nothing failed, but the evidence cannot settle it |
| `blocked` | A rule failed, or required evidence is missing or unreadable |

1. **The strictest rule wins.** No rule can cancel another.
2. **Missing evidence never gives `safe`.** Opaque lineage gives `needs_person`.
3. **Outside evidence can only make a verdict stricter.** A semantic diff or a model's opinion
   is recorded with its source, and never clears a finding.
4. **ODS does not act on it.** It never merges, approves or comments. A workflow may.
5. **The JSON is a versioned contract,** in the ADR-0003 envelope, with a `schema_version`.
6. **Exit codes:** `blocked` exits with 5. `safe` and `needs_person` exit with 0, and the output
   tells them apart, so a check can go green while a review is still asked for.

The first slice reads two sets of dbt artifacts and needs no warehouse or credentials:

```mermaid
graph LR
  base["Base artifacts"] --> impact["Lineage impact"]
  head["Head artifacts"] --> impact
  head --> tests["Test results and coverage"]
  impact --> verdict["Verdict rules"]
  tests --> verdict
  outside["Outside evidence, optional"] -. "stricter only" .-> verdict
  verdict --> out["Text and JSON"]
```

Whether the rules sit in a new `ods-ci` crate or an existing one is left to #506. A new crate
would depend on `ods-core` and `ods-sdk` only (ADR-0001), and take its evidence as input.

**Timing.** The first slice ships in a v0.1.x release, ahead of M4, as the roadmap allows for
work that lands early. The rest of M4 is unchanged.

## Consequences
- Positive:
  - A person or a coding agent gets one answer, with reasons.
  - Later evidence, such as the data diff, adds rules and not a new command.
- Negative / trade-offs:
  - It takes time from M2.
  - Without a data diff, a change that passes its tests and doubles a number is caught only when
    the changed key has no test. The first slice must say so in its output.
  - A wrong `safe` costs more trust than many false alarms, so the defaults start strict.
- Follow-up issues: #506 for the first slice; #109 and #110 for the data rules; #213 for the
  pull request comment.

## References
- [ADR-0003](0003-cli-presentation-boundary.md), [ADR-0004](0004-cli-framework-and-exit-codes.md),
  [ADR-0008](0008-column-level-lineage.md)
- [`ods lineage impact`](../cli.md)
