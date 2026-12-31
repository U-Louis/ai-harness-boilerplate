# Release

Ship set. Release runner, P8. Read [session.md](../session.md) before this. This file adds no rule.

Writes a candidate, the pipeline run, and the rehearsal record. Stops on a red core journey, a skipped hard gate, or this session moving production traffic.

Release rehearses off production: promote, run the core journey, roll back, run the core journey again. The rollback path is the one just rehearsed. The candidate sha is the commit G3 reviewed. The rehearsal proves the path exists. It is not the canary. Migrations in that deploy are forward-only. The rollback returns the previous application bytes. A migration the previous bytes cannot read is not yet contracted.

While the candidate is up in staging, run the SCA and DAST commands the constitution named. DAST touches only the named host, never production, with a pinned rule set. A blocking rule, or the named SCA release policy, stops the promote. A finding outside them is reported. An unnamed command is recorded as not run, and the release does not claim it.

The candidate is built from the integration line. Built from anywhere else, it stops. Rehearsal missing, and promote stops ([GR](../session.md#gates)).

Approve, the canary, and the widen are the steward and the controller, in the [ship set](../ship.md). This session does not move production traffic.
