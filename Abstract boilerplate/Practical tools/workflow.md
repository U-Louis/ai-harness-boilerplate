# Workflow

The digest, drawn as four sets of skills. This file adds no rule. A stage starts when its input artifact validates. The next session reads the files, including the progress log and git history. It does not read the previous chat.

Steward decisions are marked **steward**. Every other step is a skill (one session, one purpose) or a check the runtime can fail. The rules are [Abstract-boilerplate.md](../Digest/Abstract-boilerplate.md) §§5–9, 11–14, 16, 18, and 21. The sequence is the digest’s synthesis. No primary publishes it as one method.

A session reads the one skill for its purpose, plus [session.md](Skills/session.md). That file holds the standing rules, the session start, the departures, the gates, the test ladder, and the unattended start.

| Set | When it runs | Skills |
| --- | --- | --- |
| [Product](Skills/product.md) | Once per product, and again when the intent changes | glimpse, constraints, frame, red-list, garden |
| [Slice](Skills/slice.md) | Every module, every feature. The tree ends bootable | specify, plan, implement, verify, lens, audit |
| [Bug](Skills/bug.md) | Accepted behavior is already broken. A new behavior still starts at the glimpse | assess, fix, verify |
| [Ship](Skills/ship.md) | After the walking skeleton can boot, deploy, and run its end-to-end check | pipeline, release |

After the red list, work is one vertical slice at a time. Harden is the slice set on evidence slices. Release, promote, and the canary are the ship set.

```text
Product   Glimpse → G1 → Constraints → Frame → G2 → Red list → Scope scan
            → Slices (repeat) → Harden → Release → Promote → Observe → Garden

Slice     Orient → Specify → G2 → Plan → Implement → Self-check
            → Verify → Lenses → Audit → G3 → G4 → Merge

Bug       Assess → G2 → Fix → Verify
            → (verified) Lenses → Audit → G3 → G4

Ship      Push guard → Schema → Fitness → Tests → Boot → Journeys → Scans
            → Triggered → Evidence → G3/G4 → Merge → Candidate
            → Rehearsal → Approve → Canary → Widen
```
