# Bug

Accepted behavior is already broken. This set does not re-enter G1. A new behavior still starts at the [glimpse](product/glimpse.md). This file adds no rule. The map is [workflow.md](../workflow.md). Session rules are [session.md](session.md).

```text
Assess → G2 Accept → Fix → Verify
  → (verified) Lenses → Audit → G3 Evidence → G4 Posture
```

| Step | Who | Writes | Stops when |
| --- | --- | --- | --- |
| [Assess](bug/assess.md) | Assessor, P9, read-only | `docs/bugs/<slug>/assessment.md` | An unintelligible report writes no file. Product code stays untouched |
| **G2 Accept** | **Steward** | A frozen expected value and a file list | `invalid` stops. An open clarification is not an acceptance. Reject aborts |
| [Fix](bug/fix.md) | Implementer, P10, one session | `fix.md` and a commit. Status `applied`, `partial`, or `not-applied` | A file the assessment did not list, or a new expected value |
| [Verify](bug/verify.md) | Bug verifier, P11, fresh session | `test.md`. Result `verified`, `partial`, or `failed` | Product code stays unedited. A green suite whose reproduction was not run is `partial` |
| [Lenses](slice/lens.md) | The same six lenses, the same frozen diff | Findings | `partial` and `failed` do not reach this step |
| [Audit](slice/audit.md) | Auditor, GA | Checklist on the latest tree | A failed row returns to the implementer. No patch in this session |
| **G3 Evidence** | **Steward** | Acceptance of the bug evidence | A `verified` result that did not exercise the reproduction |
| **G4 Posture** | **Steward** | The same routing posture as a slice | Unset posture does not merge |

**G2.** The steward looks at the symptom, the expected behavior, the reproduction, and the file list. That acceptance is the contract. The assessment is not edited afterward.

G3 reads the unchanged assessment, the test report, and whether the reproduction was exercised. G4 is the same posture as a slice. The agent does not merge the fix it wrote. Merge follows the [slice set](slice.md).
