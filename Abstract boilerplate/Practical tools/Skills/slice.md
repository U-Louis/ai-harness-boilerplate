# Slice

Every module, every slice. One feature per session. The tree ends bootable. This file adds no rule. The map is [workflow.md](../workflow.md). Session rules are [session.md](session.md).

```text
Orient → Specify → G2 Spec → Plan → Implement → Self-check
  → Verify → Lenses → Audit → G3 Evidence → G4 Posture → Merge
```

| Step | Who | Writes | Stops when |
| --- | --- | --- | --- |
| [Orient](session.md#session-start) | Every session, before new work. GO, GG | Nothing, until the tree is confirmed | Schema invalid, or the core journey red |
| [Specify](slice/specify.md) | Spec author, P1 | The slice spec, every required field filled | An empty field, or a guess that changes authorization, data class, or a budget |
| **G2 Spec** | **Steward** | Frozen examples, seams, and accepted guesses | No plan, and no code |
| [Plan](slice/plan.md) | Planner, P2. Steward if a new mechanism or the cut is unclear. GP | Steps, paths, reused mechanism, blockers, cut | A second mechanism, or a feature slice whose cut is a single layer |
| [Implement](slice/implement.md) | Implementer, P3, one feature, fresh session | A bootable commit and a progress note. `passes` stays false | A path outside the plan, a dependency the plan did not name, or a different approach |
| [Self-check](slice/implement.md#self-check) | Implementer, reading the tool’s remedy. GI, GM | Green local commands. Not a pass flag | No verify while this is red |
| [Verify](slice/verify.md) | Verifier, P4, fresh session. GV | Evidence, and `passes` only when every frozen step holds | Any unchecked done-means line. Back to the implementer |
| [Lenses](slice/lens.md) | Six read-only reviewers, in parallel. P5, GL | Findings. A standards list and a spec list, kept apart | Skipped when verify is already red. High findings block |
| [Audit](slice/audit.md) | Auditor, P6, fresh, read-only. GA | `AUDIT_PASS` or `AUDIT_REJECT`, with the failing rows | A failed row. The auditor does not patch |
| **G3 Evidence** | **Steward** | Acceptance that the oracle is real | No merge |
| **G4 Posture** | **Steward**, applying the constitution | `read` or `metrics`, actually applied | Unset posture does not merge |
| Merge | A user who is not the implementer | The integration line. History stays append-only | The implementer, a status the agent published, or a stale approval |

Verify or audit may send the slice back twice. The third rejection goes to the steward with the spec, the diff, and the failures. At that handoff the question is which capability or rule is missing. The answer is written into the constitution or into a check, in a follow-up slice the steward accepts.

Two slices run together only when their allowed paths do not overlap, in separate working trees. Lenses on one frozen diff always run in parallel. Readers fan out. Writers do not.

## G2

The expensive human moment. The steward accepts done-means, seams, and which guesses stand. A sentence the steward never said is a defect. After this gate the examples are the oracle.

## G3

The frozen example still holds, and a small rule change fails it. The record binds the commit, the commands, the tool version, the example frozen before implementation, the rule-change, the limitations, and what the checks would miss. A summary is not evidence. A line that only says the test would go red if the feature were removed does not fill `rule-change`.

## G4

Read: a person other than the author reads the change, including the tests, on a risk class, when nobody can name what the checks would miss, and on a sample of evidence-only merges. Metrics: the person reads the evidence and play-tests the running system, and does not read the agent diff. Risk classes stay covered either way: authentication and authorization; value, quotas, or irreversible user data; stored shape and migrations; oracles, linters, or the pipeline; a slice no check covers; production promotion.

## Merge

Merge when audit passed, G3 is accepted, and G4 has applied the posture. The commit names the feature id. Required checks are pinned to the app allowed to report them, and they re-run on the combined tree. The coding agent is absent from the bypass list and from required reviewers. New commits dismiss stale approvals. Force-push is off. Two agent approvals are not two trusted persons.
