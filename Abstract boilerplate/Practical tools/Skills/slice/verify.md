# Verify

Slice set. Verifier, P4, fresh session. GV. Read [session.md](../session.md) before this. This file adds no rule.

Writes the evidence, and sets `passes` only when every frozen step holds. Stops on any unchecked done-means line, and sends the slice back to the implementer.

The only role that sets `passes` on a feature. Input is the spec, the feature list, the frozen diff, the commit, the commands, and any failure already recorded. The author’s reasoning is not in that input. The verifier re-runs the journey. A case may be added only when its expected value is already in the spec. A check that goes red only when the feature is deleted does not prove the oracle. A small change to the rule must fail the frozen example.

Two send-backs, then the third goes to the steward. The handoff is in the [slice set](../slice.md). Lenses run when this skill is clean.
