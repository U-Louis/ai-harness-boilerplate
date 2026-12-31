# Ship

The pipeline is itself a slice (M7), after the walking skeleton can boot, deploy, and run its end-to-end check. A red invariant stays blocking. This file adds no rule. The map is [workflow.md](../workflow.md). Session rules are [session.md](session.md).

```text
Push guard → Schema → Fitness → Tests → Boot → Journeys → Scans
  → Triggered → Evidence → G3/G4 → Merge → Candidate
  → Rehearsal → Approve → Canary → Widen
```

| Step | Who | Writes | Stops when |
| --- | --- | --- | --- |
| [Push guard](ship/pipeline.md) | The forge, at `git push` | A rejected push when a secret matches | The secret never enters history |
| [Schema](ship/pipeline.md) | Tool, GG | Pass or fail on docs and `features.json` | No session start, and no merge |
| [Fitness](ship/pipeline.md) | Tool, GM. The failure says how to comply | Format, lint, structural fitness | A dependency violation, a cycle, a mutation survivor, or a score at or above the named ceiling |
| [Tests](ship/pipeline.md) | Tool | Unit and contract results | Red blocks the merge |
| [Boot](ship/pipeline.md) | The job | An instance that cannot see another slice’s data or another run’s metrics | A shared database, or a production URL |
| [Journeys](ship/pipeline.md) | Tool, driving the booted app. GO | Core journeys and the slice journey | Red, while the job stays fast and deterministic |
| [Scans](ship/pipeline.md) | Tool, GS | A second secret look, dependency review on the lockfile diff, and SAST | A secret, a new vulnerable package, a dependency the spec did not name, or a SAST rule the constitution made blocking |
| [Triggered](ship/pipeline.md) | Tool and verifier, when due | Fault, security cases, capacity | A triggered case that is red |
| [Evidence](ship/pipeline.md) | The job stores output. The steward reads it at G3 | Commands, versions, and results, bound to the commit | The upload is not the check. The exit code of the jobs is the check |
| **G3 / G4** | **Steward** | Evidence accepted, posture applied | No merge until both gates pass. The record is the [slice set](slice.md) |
| Merge | Not the implementer | The integration line | A red invariant, in either posture |
| [Candidate](ship/release.md) | Release runner | A candidate identified by commit | Built from anywhere other than the integration line |
| [Rehearsal](ship/release.md) | Release runner, off production. GR | Promote, core journey, SCA and DAST on the candidate once named, roll back, core journey | No promote |
| **Approve** | **A reviewer who did not start the deploy** | Permission to read production secrets and move traffic | The release runner is not a reviewer and is not on the bypass list |
| **Canary** | The controller, after the human allows the environment | A fraction of traffic, compared with the control on a pre-declared signal | A bad signal pauses and rolls back, then someone diagnoses |
| **Widen** | The same controller | The rest of traffic | A second canary overlapping the first |

Check rules from push guard through evidence are the [pipeline](ship/pipeline.md) skill. The release runner’s session is the [release](ship/release.md) skill.

## Isolation

Inner-loop isolation is the worktree and the boot job. The bytes you promote are a separate isolation: provenance from the builder, an ephemeral environment, and a signing key the job cannot reach. A self-hosted runner is not that isolation.

## What travels with a change

Three different objects travel with a change. The steward’s record. The required status from the pinned app. Provenance for the promoted digest, verified before traffic moves. An attestation is not a statement that the journeys passed. Test builds are not attested. The forge approval button is not G4. The pull-request summary is not the posture.

## A red check

A red check stays blocking. Dropping the human read is a later choice, after the invariant layer exists and throughput is high. Landing a red journey is not that choice. One successful retry may pass a flake. A new commit needs a new run. A named steward may bypass a stuck combined-result queue on a recorded pull request, and may not use that bypass to skip a secret, an auth case, an oracle failure, a dependency violation, a cycle, or a mutation survivor.

## Approve

Production is an environment with required reviewers, prevent-self-review, and admin bypass off. Deployment branches are the release line. One approval is enough, so the reviewer list is humans. Merge permission does not grant this approval.

## Canary

The first production exposure is a partial canary against a control, one at a time. A bad signal rolls back before diagnosis. The repair stays inside paths the steward names.

Run one canary at a time. Size the duration to the deploy rate. Watching budgets after a full promote is a later stage. The rollback is the rehearsed path. Widen only after the canary holds. A user-facing break that then needs an unplanned production fix counts as instability, even when the next fix is fast.
