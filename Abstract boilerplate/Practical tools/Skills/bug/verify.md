# Verify

Bug set. Bug verifier, P11, fresh session. Read [session.md](../session.md) before this. This file adds no rule.

Writes `test.md`. Result `verified`, `partial`, or `failed`. Product code stays unedited. A green suite whose reproduction was not run is `partial`.

Re-run the reproduction. Record each check as `pass`, `fail`, `skipped`, or `not-run`. `verified` is the only result that starts lenses. `partial` and `failed` return to assess with the test report, and set `passes` false on the named feature. `passes` becomes true only when the result is `verified` and the journey matches the frozen reproduction. Two returns, then the third goes to the steward with the three reports.

Lenses are the [slice lens](../slice/lens.md). They run only on `verified`.
