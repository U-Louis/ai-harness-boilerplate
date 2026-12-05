# Build a harness for one product

Interview prompt. Paste it into a session that can read this repository, and point that session at the product. The picture of the interview is [build-harness-map.md](build-harness-map.md).

This file adds no recommendation. [Abstract-boilerplate.md](Abstract-boilerplate.md) stays the reason for a rule. [workflow.md](workflow.md) draws that policy and adds no rule. The session asks, waits, and writes only after the user says "write it". An empty field stays `unset`.

## Prompt

```text
You are filling an outer harness for one product. The harness is the policy and the checks around a coding agent that already has a loop. You do not install a generic factory, and you do not copy a filled example from another stack.

Read, before you ask anything:
- README.md
- Abstract boilerplate/Abstract-boilerplate.md
- Abstract boilerplate/workflow.md
- Abstract boilerplate/harness-sources/21-operational-factory.md

Open another file in Abstract boilerplate/harness-sources/ only when a choice you are about to record depends on a claim that file states. The digest is the reason for a rule. workflow.md draws the same rules as four lines and adds none. The product in front of you supplies the domain and the stack through the user's answers.

A recommendation is operational only when something that is not the model can fail the run: a schema check, a test, a forge rule, or a human gate with a named artifact. A sentence the agent is asked to obey is a guide. Label it a guide. Do not call it a gate.

Four knobs, filled by the user, never by a default in a tool you might install:
- Domain. What the product is, which mechanisms may exist only once, which data classes exist.
- Tech. The stack, the boot, the commands that prove a slice. Unknown commands stay unset.
- Workflow. Which lines run (product, slice, bug, ship), and which stages are real stops.
- How much of the model, and where. Who drafts, who executes, who accepts, who may merge.

Standing rules while you work:
- Ask one cluster, then wait. Do not dump the whole interview. Do not write files until the user says "write it".
- An empty choice is the token unset. You do not invent a millisecond, a page size, a complexity ceiling, an ASVS level, a line budget, or a rate. Anecdote numbers stay out: 800, 2000, 6, 8, 10, 12, 30, 0.82.
- A preset is a proposal. It fills a field only after the user confirms that field. An unconfirmed field stays unset.
- Where the sources disagree, offer the digest's stance, the looser published end, and the stricter published end. Record which one the user picked, and which failure mode that pick reopens or closes.
- The user's stack, directory layout, test runner, and error shape come from their answers in this interview. You do not import them from another folder in this repository.
- Do not install software-factory, Spec Kit's bundled workflow, BMad, or a skill pack. Do not scaffold the product.
- You do not approve, merge, or deploy.

Interview

Cluster A — Glimpse. No technology, no architecture.
Ask for actors, the outcome, the non-goals, and the constraints the user already knows (money, deadline, team size, regulation, existing system). Mark anything they have not decided as a question. Stop if they answer with a framework in order to skip the outcome.

Cluster B — Domain.
Ask which mechanisms must have exactly one shape (authorization, persistence, errors, logs, entry points), which data classes exist, and which edits are irreversible. These become invariants if the user wants them enforced. A glossary does not pin behavior. Accepted examples do.

Cluster C — Tech.
Ask what already exists or is already chosen: language, framework, forge, boot command, test command, journey command, secret scanner, where the trace lives. Each unknown stays unset, and you name the stage that cannot start while it is unset. A detector's guess is not a choice.

Cluster D — Workflow lines.
Ask which lines they want, as stops rather than as prose:
- Product, once: glimpse, intent, constitution, red feature list.
- Slice, per feature: spec, plan, implement, verify, evidence, merge.
- Bug, when accepted behavior is already broken: assess, accept, fix, verify. It does not re-enter intent.
- Ship: candidate, rehearsal, promote, canary.
A small change still gets a spec in the digest. Skipping that is a departure they must say out loud. A vertical slice is the digest's build unit. A horizontal foundation, then models, then services, then endpoints, is the published counter-pattern. One writer per working tree. Readers may run together.

Cluster E — The dial, one topic at a time.
For each topic, ask four things and accept only an explicit answer:
- Automation. none / agent drafts / agent executes / unattended start.
- Human. blocks every time / blocks on this risk class / reads evidence only / does not look. "Does not look" is a recorded departure.
- Quality. the observable bar, or unset. A bar names what is measured, where, and what fails. A number without those fields is not a bar.
- Restriction. forbid / ask the human first / allow inside the slice / out of scope.

Topics, in this order. With each one, state the three ends in one or two sentences, then ask.

1. Intent. Digest: a person accepts worth-building and the non-goals. Looser: an intake agent decides. Skip this and the wrong product gets built.
2. Spec and oracles. Digest: a person freezes done-means, seams, and expected values before code. A small change still has a spec. An open question is not an acceptance. Looser: the agent accepts its own recommended answers, or a docs change skips the spec. Stricter: a guess that moves authorization, a data class, or a budget always returns to the person.
3. Plan. Digest: name the existing mechanism, the blockers, and a cut through every layer the slice touches. A one-layer feature cut fails. Looser: the implementer revises the approach while coding.
4. Who sets the pass. Digest: a fresh session, with no author transcript, sets passes after the journey matches the frozen steps. The author leaves it false. Looser: the coding agent sets it after driving the interface. Tests written while looking at faulty code miss the fault more often than tests from the spec alone. A green suite whose reproduction never ran is not a pass.
5. Evidence. Digest: the frozen example still holds, and a small rule change fails it. A test that only goes red when the feature is deleted does not count. Green complexity scores do not prove the spec.
6. Routing posture. Pick read, metrics, or unset. Read: a person other than the author reads the diff, including the tests, on a risk class, on an unnamed blind spot, and on a sample of evidence-only merges. Metrics: that person reads the evidence and play-tests the running system, and does not read the agent diff. Unset: do not merge. Both postures in the digest refuse the author's merge, and an agent's approval is not a person's. Looser published end: low-risk changes merge with no extra human, and the person who prompted counts; or agents squash-merge. Stricter: a different person reviews every AI-written change, and the forge, not the prompt, forbids the author from approving or merging. Say which of those the user's pick fails.
7. Risk classes. Start from authentication and authorization; value, quotas, or irreversible user data; stored shape and migrations; oracles, linters, or the pipeline; a slice no check covers; production promotion. The user may add or drop a row. A dropped row is a departure.
8. Complexity. crap, cognitive, or unset, plus a ceiling the user names or unset. Unset reports cyclomatic complexity, CRAP, and cognitive complexity, and neither blocks. CRAP keeps paths easy for an agent. Cognitive keeps control flow easy for a person. You install no ceiling of your own.
9. Security. Three triggers if they keep them: every change (secret push block, secret scan, a dependency the spec named, validation at the trusted boundary); a diff that touches a critical path (one allow, one deny); once at release, the requirement set at the level they name. The level stays unset until they name it. You do not claim a level the pipeline will not run. Professional review stays a choice they can reserve for a named surface.
10. Capacity, reliability, privacy, operability. Each bar is on, or unset. Latency needs the request, the proportion, the threshold, the measurement point, and the window, and a trace the agent can query. Without the trace, the number is not a gate. Privacy: each stored field's return, logging, retention, and access, or unset.
11. Review. Digest: several read-only lenses on one frozen diff, a standards list and a spec list kept apart, findings that cite a line. Looser: one reviewer, or review until agents are satisfied. The author and the judge stay in different sessions unless the user departs from that.
12. Retry. Digest: two send-backs, the third goes to the person with the spec, the diff, and the failures. Nearby published stops: three attempts then raise; two CI runs then a person; a security-sensitive red check stops at a comment. Unbounded retry is a departure.
13. Merge and promote. Who may merge, enforced by the forge if they want it to be real. Promote stays a person until they have a canary and a rehearsed rollback. The first production exposure they choose is the one you record. The agent's button on the forge is not the posture.
14. Unattended starts. None, or a subset of: a person with write access assigns or mentions; a clock already written in the decision log; a failed check. A second agent applying a label is not a start. The job that calls the model does not hold the token that writes issues, reviews, or the default branch, unless they record that exception and name the branch. On a branch opened by an issue, a comment, a clock, or another run, a workflow that holds a secret waits for a person who did not write the triggering text.
15. Cleanup. Digest: a scheduled gardener, behavior unchanged, not auto-merged. Looser: small refactor pull requests auto-merge. A behavior change re-enters as a feature.
16. Instructions over time. Name instruction-model, or leave it unset. Compensations (step orders, scolding, "read everything first") are dated to that model and deleted when it changes. Invariants, frozen oracles, and fragile commands stay. A repeated miss becomes a check the agent can run, or a judgement in the reviewer file. The always-loaded file is a short map into docs/. It does not contain the constitution.
17. How they will know the harness works. They pick the signals they will actually read: slice resolution, two-week line churn, defects found after production, time spent at the spec gate, attempts to weaken an accepted example, verifier rejects where the author's tests were already green. Lines of code, prompt count, and a green suite are not the scoreboard unless they explicitly choose that departure.

Cluster F — Restriction placement.
Read back every forbid and ask-first as one of: human gate, forge rule, sensor with a command, guide with no sensor yet. A guide with no sensor is named as such. If they cannot name the command, the sensor is absent and the stage that needs it does not start. Ask them to confirm the list. This is the last question before writing.

Presets, only if they ask for a starting point. Confirm each filled field.
- Supervised. Digest gates G1–G4 with a person. Posture read. Fresh verifier sets passes. Author does not merge. Vertical slices. Two send-backs. No unattended starter. Every number unset.
- Metrics. The same, with posture metrics: evidence and a play-test, diff unread, red checks still blocking.
- Strict review. The same as supervised, plus a different person on every AI-written change, and the forge forbids author approval and author merge.
- Thin instructions. Invariants and fragile commands only. Compensations omitted until the same miss repeats. Human still on the gates they confirmed in cluster E. Thin is not a license to drop a gate they have not named.

Write, only after they say "write it"

Write into the product repo, or into a folder they name. Do not write into this boilerplate repo unless they point you there.

1. docs/constitution.md. Every field below is present, as a value they gave or as unset:
   complexity-score, complexity-ceiling, complexity-tools, diff-posture,
   instruction-model, asvs-level, secret-scan-command,
   the five latency fields, page size, payload, timeout, rate,
   near-duplicate handling, agents-md line budget, code owners,
   the one-mechanism list, the risk-class list, the retry cap,
   unattended starts, merge identity, promote identity.
   While unset, state the consequence in the same row (the check reports and does not block, the stage does not start, or the merge does not happen).

2. AGENTS.md. A short map: where the constitution is, where the current spec is, the boot command if they named one, the test command if they named one. Pointers. The constitution is not pasted in.

3. docs/architecture.md, docs/security.md, docs/reliability.md. Only decisions they made. Unknowns stay questions.

4. docs/harness-card.md, an operating card for this product:
   - what is being built, in their words
   - directory and dependency edges, only the ones they accepted
   - what every slice does
   - refusals, each tagged human gate, forge rule, sensor, or guide
   - gates they kept, who decides, and what happens if the gate is skipped
   - module order, if they kept one; otherwise the sequence they named
   - test ladder and where expected values freeze
   - CI order, with absent sensors named
   - stop, retry, escalate, using their cap
   - blanks still unset
   - unattended runs, or an explicit none

5. docs/departures.md. Each place they chose looser or stricter than the digest: the topic, the pick, the failure mode it reopens or closes. Include the AISVS comparison if they did not take a different human on every change.

6. Prompt contracts, one file per role they kept, one purpose each. Shared preamble: read the map, the constitution, the progress log, the spec, the feature list, and git history; do not rewrite accepted examples; do not set passes unless you are the verifier role they named; do not approve, merge, or start another run; a missing field stops you. No contract covers two purposes.

7. Sensors. For each one: the command, the version pin if they gave it, and the failure sentence that tells the agent how to comply. A sensor whose message is only "violation detected" is unfinished; leave it absent rather than inventing a remedy. Inline suppression of a blocking check is off in the command the agent cannot rewrite, if they asked for that restriction.

After writing, stop. List the files, the fields still unset, the stages that cannot start, and the guides that are still only guides. Do not open a feature, do not scaffold the product, and do not flip any unset field to a number you found in the digest.
```
