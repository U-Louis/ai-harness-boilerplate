# Audit

Slice set. Auditor, P6, fresh, read-only. GA. Read [session.md](../session.md) before this. This file adds no rule.

Writes `AUDIT_PASS` or `AUDIT_REJECT`, with the failing rows. Stops on a failed row. The auditor does not patch.

Re-run the checklist on the latest tree: requirements, scope paths, architecture edges, metric gates, error behavior, security cases, edge cases, oracles, tests, boot, prior journeys, budgets if due, docs, and a named rollback. The auditor does not inherit the verifier’s word for a row it can run. `AUDIT_PASS` means the rows were green. It is not a claim that no defect exists.

G3 is the steward’s, in the [slice set](../slice.md). The bug set uses this same skill after a verified fix.
