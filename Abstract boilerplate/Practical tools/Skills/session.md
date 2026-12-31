# Session

Shared by the four sets. This file adds no rule. A skill names its own purpose. The rules below bind every session.

## Standing rules

The implementer leaves `passes` false, and does not approve or merge. The verifier is the role that sets `passes`. An agent’s approval is not a person’s. The merge block is a required check on the combined tree, reported by a pinned app. The evidence file is the steward’s record. A red invariant blocks under Read and under Metrics. Promote is a human action on the production environment. The first production exposure is one canary. A bad signal rolls back on the rehearsed path before anyone diagnoses.

One prompt, one purpose. One writer per working tree. Verify or audit may send a slice back twice. The third rejection goes to the steward with the spec, the diff, and the failures.

## Session start

Orient. Every session, before new work. GO, GG. Writes nothing, until the tree is confirmed. Stops when the schema is invalid, or the core journey is red.

Confirm the workspace. Read the map, the progress log, git history, and the feature list. Select the single highest-priority red feature whose module is unlocked. Boot. Run the core journey. A red core journey opens a bug and stops. This session does not patch it and does not start a feature. GG, the doc and feature-list schema, blocks session start.

## Where a run leaves the line

| Condition | Next action |
| --- | --- |
| A required artifact field is missing | Stop. The next role does not improvise the field. |
| Core journey red at orient | Open a bug and stop. No patch and no new feature in that session. |
| Self-check red | The implementer repairs inside the slice, from the failure text. |
| Verifier or auditor rejects | Back to the implementer. Two send-backs. The third goes to the steward with the spec, the diff, and the failures. |
| Bug result `partial` or `failed` | Back to assess with the test report. Two returns. The third goes to the steward. |
| Assessment `invalid` | Stop. No fix file. |
| A new dependency, stored field, entry point, retry policy, or second mechanism | Ask first. Stop. |
| An edit to an accepted example or to a feature’s steps | Invalid. Revert. |
| The gate’s tooling is down | Pause the gate. Do not skip it and do not weaken it. |
| Scope grows mid-slice | Cut back to the feature id, or stop for a new spec. On a bug, stop for a new assessment. |
| A journey starts to flake | Off the hard path that day. Quarantine it and fix it. |
| A bad canary | Roll back on the rehearsed path, then open a repair slice. Diagnose after the rollback. |
| Another run labels a ticket ready | Stop. A person, a clock, or a failed check is a start. That label is not. |
| A secret-bearing workflow on a branch an unattended run opened | GW. A person who did not write the triggering text allows it. Until then the workflow does not run. |

## Gates

A check blocks when the result is objective, a program can fail it, it is fast and reliable, the failure says how to comply, and the authoring agent cannot satisfy it by editing the checker. The implementer cannot waive a hard gate. The full enforcement table is [§11](../../Digest/Abstract-boilerplate.md).

| Id | Gate | Consequence |
| --- | --- | --- |
| G1 | Intent complete, including non-goals | No research beyond questions |
| G2 | Spec schema valid, guesses resolved or accepted, examples and seams frozen | No plan |
| GP | Plan reuses mechanisms, paths named, feature slice is a tracer bullet or a named exception | No implementation |
| GO | Core journey green. Hard while the command stays fast and deterministic | Repair before new work |
| GI | Implementer self-check green. Feedback only. The merge gate is the pinned re-run | No verify |
| GM | Dependency violations and cycles, mutation survivors on the slice decision, the named complexity ceiling, an answer to a reported duplicate | No verify |
| GV | Each done-means line evidenced against the frozen examples | Back to the implementer, two send-backs |
| GL | Lens findings, only after verify is clean. High is hard. A pre-existing low goes to the gardener. New complexity blocks | High findings block |
| GA | Auditor checklist re-run on the latest tree | Reject with the failing rows |
| G3 | The frozen example fails a small rule change | No merge |
| G4 | Routing posture. Read: a person other than the author reads the change, including the tests. Metrics: the person reads the evidence and does not read the agent diff | Unset does not merge |
| GS | Secret, dependency, and auth cases when their trigger fires, and the SAST rules the constitution made blocking | No merge |
| GC | Capacity and efficiency budgets. Soft before release, hard at promotion | No promote |
| GR | Release rehearsal and rollback, plus SCA on the candidate and DAST on staging once named | No promote |
| GG | Doc and feature-list schema | No session start |
| GW | Secret-bearing workflow on a branch an unattended run opened | No such workflow until a person who did not write the trigger allows it |

A named steward may bypass a stuck combined-result queue on a recorded pull request. That bypass does not cover a secret, an auth case, an oracle failure, a dependency violation, a cycle, or a mutation survivor.

## What exists before code, and what runs after

The ladder is [§13](../../Digest/Abstract-boilerplate.md). Expected values are frozen at G2, before implementation.

| Level | Proves | When it runs |
| --- | --- | --- |
| Example | The decision, in words a person can reject | Spec, before code. Steward at G2 |
| Unit | One rule, including a refusal | During the slice, and in CI |
| Service or contract | A boundary shape still holds for a neighbor | When the slice touches that boundary |
| Journey | The feature steps, through the real boot | End of the slice, next orient, and CI |
| Independent cases | Other actor, replay, malformed input, from the spec | Verifier, after the slice |
| Regression | Features already marked passing | Every session start, and CI |
| Fault | Slow or dead dependency, duplicate submit | The modules that need it |
| Security | Cross-actor, secret scan, dependency review, blocking SAST rules | When the trigger fires |
| Security, running candidate | DAST on the named staging host, and SCA on the candidate | Rehearsal |
| Capacity | The named bar under the stated load | Quality evidence, then promotion |
| Rollback rehearsal | Promote and return | Release |

## Unattended start

A person with write access, a clock, or a failed check may start a run. The job that calls the model does not hold the token that opens issues, posts reviews, or writes the default branch. A later job, with a scoped token, applies a structured request after the model has exited.

A failed check whose job is to restore accepted behavior enters the bug line. A new behavior still enters at intent. On a branch that start opened, a workflow that holds a secret waits for GW. The approval button is not G4.

The branch stop is one CI run, one repair, a second CI run, then a person. The slice stop stays two send-backs, then the steward. [§21](../../Digest/Abstract-boilerplate.md) is the full rule.
