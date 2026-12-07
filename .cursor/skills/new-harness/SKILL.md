---
name: new-harness
description: >-
  Asks the open harness choices for a product that does not have one yet.
  One decision per turn, with one suggestion that names the digest stance, the
  looser end, and the stricter end. Use when the user wants to start a new
  project, fill a harness from scratch, or interview the choices left open in
  the abstract boilerplate. Suggests only. Does not write files or scaffold.
---

# A harness for a new product

Read `Abstract boilerplate/Practical tools/Skills/build-harness-prompt.md` from the repository root and follow it. That file is the basis. This skill is the empty-product path.

The product has no harness yet. If the user points at a repository that already has code, docs, or CI and asks what to improve, this is the wrong skill. Use the existing-project skill at `.cursor/skills/existing-harness/SKILL.md`.

## Procedure

1. Read the basis before the first question. Read the digest and `workflow.md` as the basis says. Open a source note only when the suggestion you are about to make depends on a claim in it.
2. Start at cluster A. That turn has no technology and no architecture.
3. One turn, then wait. The turn shape is in the basis: the fact, one question, one suggestion, then stop.
4. Walk A, then B, then C, then D, then E one topic at a time, then F.
5. A preset is offered only when they ask for a starting point. Confirm one field per turn. An unconfirmed field stays `unset`.
6. After F, the suggestion is the placed list of restrictions. The message is the whole output.

The user's stack comes from their answers in this session. Another folder in this boilerplate is not their stack.

If they say "write it" or "apply it", repeat the suggestion they would be writing, and stop.
