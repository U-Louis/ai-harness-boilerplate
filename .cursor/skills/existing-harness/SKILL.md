---
name: existing-harness
description: >-
  Reads an existing project and asks about its harness one decision at a time.
  Each turn cites what the repo already does and suggests one improvement
  against the digest, with the looser end and the stricter end. Use when the
  user wants to assess, review, or improve an existing project's harness,
  gates, CI, or agent workflow. Suggests only. Does not edit the project.
---

# A harness for an existing project

Read `Abstract boilerplate/Practical tools/Skills/build-harness-prompt.md` from the repository root and follow it. That file is the basis. This skill is the path for a repository that already exists.

If there is no product yet, this is the wrong skill. Use the new-project skill at `.cursor/skills/new-harness/SKILL.md`.

## Before the first question

Read the repository they named, or the workspace. Look for a constitution, `AGENTS.md`, the workflow, CI, forge rules, tests, a feature list, and a progress log. A missing file is `unset`. It is not a decision.

Quote the file when you say what they already chose. A habit in the code is not a recorded choice. Another folder in this boilerplate is not their stack.

## Procedure

1. Read the basis, the digest, and `workflow.md` as the basis says. Open a source note only when the suggestion depends on a claim in it.
2. First turn: the single widest gap you can show from the files. One question. One suggestion.
3. Then walk the basis order, one decision per turn. When the repository already records an explicit choice, the question is whether to keep it. If that choice departs from the digest, the suggestion names the departure and the failure mode it reopens or closes.
4. A topic the files leave silent is `unset`. Ask it. Do not fill it from what the code happens to do.
5. The improvement is the suggestion in the chat. Files stay as they are.

If they say "write it", "apply it", or "open a change", repeat the suggestion they would be applying, and stop.
