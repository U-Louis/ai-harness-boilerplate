# Product

Once per product, and again when the intent changes. After the red list, work is one vertical slice at a time. This file adds no rule. The map is [workflow.md](../workflow.md). Session rules are [session.md](session.md).

```text
Glimpse → G1 Intent → Constraints → Frame → G2 Constitution
  → Red list → Scope scan
  → Slices (repeat)
  → Harden → Release → Promote → Observe → Garden
```

| Step | Who | Writes | Stops when |
| --- | --- | --- | --- |
| [Glimpse](product/glimpse.md) | Researcher, P0 | Actors, outcomes, non-goals, questions | A technology choice, or a requirement invented to fill a gap |
| **G1 Intent** | **Steward** | Accepted intent: outcome, actor, non-goals | Outcome or non-goals missing. No research beyond questions |
| [Constraints](product/constraints.md) | Researcher | Constraint notes. No product code | A design of architecture, data model, or tasks |
| [Frame](product/frame.md) | Spec author, P1 | `constitution.md`, `architecture.md`, `security.md`, `reliability.md` | Product behavior in this session |
| **G2 Constitution** | **Steward** | Accepted constitution | No invariants, or no allowed edges |
| [Red list](product/red-list.md) | Spec author, P1 | `features.json`, every `passes` value false | An entry that is a task rather than observable behavior |
| **Scope scan** | **Steward** | The list with invented scope removed | Behavior the glimpse did not ask for, left on the list |
| Slices | One session, one purpose | Spec, plan, code, evidence, pass flag | A second feature in the session, or a one-layer feature cut. The [slice set](slice.md) |
| Harden | Implementer and verifier, on evidence slices | Security, capacity, and efficiency evidence | The release-level set is missing or red. The [slice set](slice.md), budgets at [GC](session.md#gates) |
| Release | Release runner, P8 | Candidate, pipeline run, rehearsal record | A red core journey, a skipped hard gate, or this session moving production traffic. The [ship set](ship.md) |
| **Promote** | **Steward** | Approval of the production environment | Posture unset, rehearsal missing, or the agent approving its own deploy. The [ship set](ship.md) |
| **Observe** | **Steward**, on a cadence | A decision-log row when a signal moves | Lines of code, prompt count, or a green suite used as the scoreboard |
| [Garden](product/garden.md) | Gardener, P7 | One cleanup slice. Behavior unchanged | A cleanup that changes behavior, a budget, or an API |

Stages 0–2 are Glimpse through the scope scan. Stage 3 is Slices and repeats. Stage 4 is Harden. Stage 5 is Release and Promote. Stage 6 is Garden, a cadence, not a step inside a feature session.

## Scope scan

The steward reads the list for scope the intent did not name. Invented entries come off before the walking skeleton.

## Module order

Module order inside Slices: M0 constitution, M1 walking skeleton, M2 identity and access, M3 core state changes, M4 query, M5 operability, M6 quality evidence, M7 release. M1 is a walking skeleton: one user-visible path, built, deployed, and tested end to end. M4 waits when a query would freeze the wrong lifecycle. M2 is not last. Dependency direction, validation at the trusted boundary, and secret checks start at the skeleton. They do not wait for M6.

## Harden

Harden adds no user feature. The slice set runs on evidence slices. Capacity and efficiency budgets are soft before release and hard at promotion ([GC](session.md#gates)). A miss opens a repair slice.

## Observe

Observe reviews slice resolution, two-week line churn, defects found after production exposure, steward time (mostly at G2), attempts to weaken an accepted example, and verifier rejects where the implementer’s tests were already green. A catch before production is the pipeline working. A repeated escape becomes a check.
