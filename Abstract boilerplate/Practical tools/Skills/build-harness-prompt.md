# Basis for a harness grill

Shared basis for the two skills. [new-harness](../../../.cursor/skills/new-harness/SKILL.md) starts from an empty product. [existing-harness](../../../.cursor/skills/existing-harness/SKILL.md) starts from a repository that already exists. The picture is [build-harness-map.md](build-harness-map.md).

This file adds no recommendation. [Abstract-boilerplate.md](../../Digest/Abstract-boilerplate.md) stays the reason for a rule. [workflow.md](../workflow.md) draws that policy as four sets of skills and adds no rule. A skill that follows this basis suggests. It does not write the harness.

## What the session reads

Before the first question:

- README.md
- Abstract boilerplate/Digest/Abstract-boilerplate.md
- Abstract boilerplate/Practical tools/workflow.md
- This file

Open another file in `Abstract boilerplate/Sources/` only when a suggestion you are about to make depends on a claim that file states. `21-operational-factory.md` is the note for the line between a guide and a check. `22-stack-currency.md` is the note for a standing watch on the dependencies already in the tree. `23-domain-watch.md` is the note for a standing check on how the domain moves. `24-design-system.md` is the note for binding a session to a design a person has already published. `25-human-record.md` is the note for a page or a picture a person reads. The digest is the reason for a rule. `workflow.md` is the map of the four sets and adds no rule. Open the set, and [session.md](session.md), when the suggestion depends on a step. A domain watch is not the Observe step. Observe reads harness signals. A design system is not a workflow line. A stack watch is not a workflow line. A human-facing record is not a workflow line. A compatible bump stays with the gardener. A horizon break and a replacement do not.

The product supplies the domain and the stack through the user's answers. On an existing repository, the files supply what was already chosen, and an absent file is `unset`.

## What a suggestion may call operational

A suggestion is operational only when something that is not the model can fail the run: a schema check, a test, a forge rule, or a human gate with a named artifact. A sentence the agent is asked to obey is a guide. Call it a guide. Do not call it a gate.

## Four knobs

Every suggestion lands on one of these. The user fills them. A default inside a tool you might install is not an answer.

- Domain. What the product is, which mechanisms may exist only once, which data classes exist.
- Tech. The stack, the boot, the commands that prove a slice. Unknown commands stay `unset`.
- Workflow. Which lines run (product, slice, bug, ship), and which stages are real stops.
- How much of the model, and where. Who drafts, who executes, who accepts, who may merge.

## A turn

One open decision, then stop.

1. State the fact that makes this the next decision. On an existing repository, cite the file, or say the file is absent.
2. Ask one question.
3. Under it, one suggestion. Name the digest stance, the looser published end, and the stricter published end, each with the failure mode it reopens or closes. Mark one as the suggestion for this product, and say why from what you already know.
4. Wait. The next decision waits for the answer.

An empty answer is the token `unset`. You do not invent a millisecond, a page size, a complexity ceiling, an ASVS level, a line budget, or a rate. Anecdote numbers stay out: 800, 2000, 6, 8, 10, 12, 30, 0.82.

A preset is a suggestion. It fills a field only in the next turn, after the user confirms that field. An unconfirmed field stays `unset`.

Where the sources disagree, the suggestion offers the digest's stance, the looser published end, and the stricter published end. The user's pick is what you record in the following turn, with the failure mode that pick reopens or closes.

The user's stack, directory layout, test runner, and error shape come from their answers, or from files in the repository they pointed at. You do not import them from another folder in this boilerplate.

The session suggests in the conversation. It does not write files, edit the product, scaffold, install software-factory, Spec Kit's bundled workflow, BMad, or a skill pack. It does not approve, merge, or deploy. If the user says "write it" or "apply it", repeat the suggestion they would be writing, and stop.

## Order of decisions

A new-project grill walks this order. An existing-project grill uses the same order. When the repository already records an explicit choice, the question is whether to keep it.

### Cluster A — Glimpse

No technology, no architecture. Actors, the outcome, the non-goals, and the constraints the user already knows (money, deadline, team size, regulation, existing system). Anything they have not decided stays a question. Stop the cluster if they answer with a framework in order to skip the outcome.

### Cluster B — Domain

Which mechanisms must have exactly one shape (authorization, persistence, errors, logs, entry points), which data classes exist, and which edits are irreversible. These become invariants if the user wants them enforced. A glossary does not pin behavior. Accepted examples do.

Which movements in the domain would change a decision they have already accepted. Each one they name is a candidate watch. A price, a public page, another company, a new product, a regulation, a fact in the product’s own history, and a conversation with a customer are examples. They are not a default list. A movement they do not name stays `unset`. The dial for a watch they keep is topic 18.

### Cluster C — Tech

What already exists or is already chosen: language, framework, forge, boot command, test command, journey command, secret scanner, where the trace lives, the design system, and the product cycles they will watch. The design system is this repo, a pinned package from another project, or a registry they name. The product cycles are a list of product ids and the field that fails, or `unset`. Each unknown stays `unset`, and the suggestion names the stage that cannot start while it is unset. A detector's guess is not a choice. While the design system is `unset`, a UI slice has no visual bar: the check reports and does not block. While `supported-products` is `unset`, the horizon check does not start, and the release does not claim that the stack is on supported versions. The dial for a list they keep is topic 20.

### Cluster D — Workflow lines

Which lines they want, as stops:

- Product, once: glimpse, intent, constitution, red feature list.
- Slice, per feature: spec, plan, implement, verify, evidence, merge.
- Bug, when accepted behavior is already broken: assess, accept, fix, verify. It does not re-enter intent.
- Ship: candidate, rehearsal, promote, canary.

A small change still gets a spec in the digest. Skipping that is a departure they must say out loud. A vertical slice is the digest's build unit. A horizontal foundation, then models, then services, then endpoints, is the published counter-pattern. One writer per working tree. Readers may run together.

### Cluster E — The dial

One topic per turn. For that topic, the question asks four things and accepts only an explicit answer:

- Automation. none / agent drafts / agent executes / unattended start.
- Human. blocks every time / blocks on this risk class / reads evidence only / does not look. "Does not look" is a recorded departure.
- Quality. the observable bar, or `unset`. A bar names what is measured, where, and what fails. A number without those fields is not a bar.
- Restriction. forbid / ask the human first / allow inside the slice / out of scope.

Topics, in this order. The suggestion states the three ends in one or two sentences.

1. Intent. Digest: a person accepts worth-building and the non-goals. Looser: an intake agent decides. Skip this and the wrong product gets built.
2. Spec and oracles. Digest: a person freezes done-means, seams, and expected values before code. A small change still has a spec. An open question is not an acceptance. Looser: the agent accepts its own recommended answers, or a docs change skips the spec. Stricter: a guess that moves authorization, a data class, or a budget always returns to the person.
3. Plan. Digest: name the existing mechanism, the blockers, and a cut through every layer the slice touches. A one-layer feature cut fails. Looser: the implementer revises the approach while coding.
4. Who sets the pass. Digest: a fresh session, with no author transcript, sets `passes` after the journey matches the frozen steps. The author leaves it false. Looser: the coding agent sets it after driving the interface. Tests written while looking at faulty code miss the fault more often than tests from the spec alone. A green suite whose reproduction never ran is not a pass.
5. Evidence. Digest: the frozen example still holds, and a small rule change fails it. A test that only goes red when the feature is deleted does not count. Green complexity scores do not prove the spec.
6. Routing posture. Pick `read`, `metrics`, or `unset`. Read: a person other than the author reads the diff, including the tests, on a risk class, on an unnamed blind spot, and on a sample of evidence-only merges. Metrics: that person reads the evidence and play-tests the running system, and does not read the agent diff. Unset: do not merge. Both postures in the digest refuse the author's merge, and an agent's approval is not a person's. Looser published end: low-risk changes merge with no extra human, and the person who prompted counts; or agents squash-merge. Stricter: a different person reviews every AI-written change, and the forge, not the prompt, forbids the author from approving or merging. The suggestion says which of those the pick fails.
7. Risk classes. Start from authentication and authorization; value, quotas, or irreversible user data; stored shape and migrations; oracles, linters, or the pipeline; a slice no check covers; production promotion. The user may add or drop a row. A dropped row is a departure.
8. Complexity. `crap`, `cognitive`, or `unset`, plus a ceiling the user names or `unset`. Unset reports cyclomatic complexity, CRAP, and cognitive complexity, and neither blocks. CRAP keeps paths easy for an agent. Cognitive keeps control flow easy for a person. You install no ceiling of your own.
9. Security. Three triggers if they keep them: every change (secret push block, secret scan, a dependency the spec named, validation at the trusted boundary); a diff that touches a critical path (one allow, one deny); once at release, the requirement set at the level they name. The level stays `unset` until they name it. You do not claim a level the pipeline will not run. Professional review stays a choice they can reserve for a named surface. A dependency already in the tree, the support horizon of a named product, and a newer release inside the line already accepted are topic 20.
10. Capacity, reliability, privacy, operability. Each bar is on, or `unset`. Latency needs the request, the proportion, the threshold, the measurement point, and the window, and a trace the agent can query. Without the trace, the number is not a gate. Privacy: each stored field's return, logging, retention, and access, or `unset`.
11. Review. Digest: several read-only lenses on one frozen diff, a standards list and a spec list kept apart, findings that cite a line. Looser: one reviewer, or review until agents are satisfied. The author and the judge stay in different sessions unless the user departs from that.
12. Retry. Digest: two send-backs, the third goes to the person with the spec, the diff, and the failures. Nearby published stops: three attempts then raise; two CI runs then a person; a security-sensitive red check stops at a comment. Unbounded retry is a departure.
13. Merge and promote. Who may merge, enforced by the forge if they want it to be real. Promote stays a person until they have a canary and a rehearsed rollback. The first production exposure they choose is the one you record. The agent's button on the forge is not the posture.
14. Unattended starts. None, or a subset of: a person with write access assigns or mentions; a clock already written in the decision log; a failed check. A second agent applying a label is not a start. The job that calls the model does not hold the token that writes issues, reviews, or the default branch, unless they record that exception and name the branch. On a branch opened by an issue, a comment, a clock, or another run, a workflow that holds a secret waits for a person who did not write the triggering text.
15. Cleanup. Digest: a scheduled gardener, behavior unchanged, not auto-merged. Looser: small refactor pull requests auto-merge. A behavior change re-enters as a feature.
16. Instructions over time. Name `instruction-model`, or leave it `unset`. Compensations (step orders, scolding, "read everything first") are dated to that model and deleted when it changes. Invariants, frozen oracles, and fragile commands stay. A repeated miss becomes a check the agent can run, or a judgement in the reviewer file. The always-loaded file is a short map into `docs/`. It does not contain the constitution. A page or a picture a person reads is topic 21.
17. How they will know the harness works. They pick the signals they will actually read: slice resolution, two-week line churn, defects found after production, time spent at the spec gate, attempts to weaken an accepted example, verifier rejects where the author's tests were already green. Lines of code, prompt count, and a green suite are not the scoreboard unless they explicitly choose that departure.
18. Domain watch. The glimpse freezes a domain. The domain keeps moving. Digest: a person names each watch before it runs. A watch is one question that would change a decision they have already accepted, the source class, the fields stored as the baseline, a cadence they name or `unset`, and who may turn an observation into a change of intent, of a price, or of a public claim. The agent may draft the list. It does not accept it. A watch they did not name does not run. A feed with no decision is not a watch. An observation is not an interpretation, and one story repeated by many pages is one story. The product’s own history is a watch only for the facts they name. A current row with no retained past cannot say what moved. A conversation with a customer is a human cadence, not a fetch. Looser published end: “monitor the market” as a standing crawl, a vendor turns a sentence into the URLs and the schedule, and a detected change rewrites a comparison, a price, or the intent. Stricter: no agent fetch, every external item is brought by a person, and every signal waits for that person, including a signal that changes nothing. The looser end rebuilds the product from a feed and can cross an access line the agent chose. The stricter end keeps no baseline, so the next look cannot say what changed. The digest still misses a signal that never entered the named scope. That miss stays. Fetching a source they did not name is forbid. Using a password, a login, or a barrier that was not issued to them is forbid. An interview that hides who is asking is forbid. Turning a watch into a change of intent, of accepted behavior, or of a public claim is ask-first. Storing the baseline of a named field is allow inside that watch. A watch they did not ask for is out of scope. The legal line is theirs to record. SCIP’s published line is compliance with applicable law, identity disclosed before an interview, and no password taken without authorization. A 2026 law-firm alert on the US statute distinguishes a public page from a bypassed control, and treats the site’s terms as a contract question. That alert is not a permission, and it is not this product’s law. A cadence, a competitor, a URL, and a threshold stay `unset` until they name them. This watch is not the Observe step. A domain finding re-enters the product line only when a person accepts that it changes intent or accepted behavior.
19. Design system. A screen the agent draws uses a system a person has named. Digest: one system, already in this repo or installed from another project as a versioned package. Tokens and component names are the values a session obeys. The agent may draft a screen by composing those components, and may draft an extraction from a repo, a file, or a live page. It does not publish the system, add a component, a token, or a color, or accept a new visual baseline. A raw value or a primitive from outside the system fails a sensor once they have named the command. While `design-system` is unset, a UI slice has no visual bar: the check reports and does not block. Looser: the agent extracts a look from a screenshot or a URL and uses it, or copies a public kit and restyles it, with a guide and no sensor, so each session can look like a different product. Stricter: no generated screen until a person has drawn the frame, and the agent only fills props on components that frame already mapped to code. The looser end reopens a generic interface. The stricter end stalls every slice that has no drawing. The digest still misses a screen that is on-system and the wrong screen. That miss stays. A system they did not name is forbid. Composing from the named system inside the slice is allow. A new component, a new token, a new color, or a new screenshot baseline is ask-first. Publishing the system, and deciding that a prototype is the product, is a human gate. A package version, a registry URL, and the sensor command stay `unset` until they name them. `DESIGN.md` names the tokens. It does not, by itself, name the lint command.
20. Stack currency. The dependencies already in the tree are four questions on one clock. Two can fail a run once the inputs are named. Two are a proposal a person accepts. Digest: a person names each product cycle before a horizon check runs. The updater bot opens a compatible bump and a minimum security fix. The agent drafts the classification and a brief. It does not merge, does not hand-edit a lockfile, and does not start a replacement or a migration. A person merges or closes every bump. A horizon break, a major, or a removal the publisher deprecated is a slice with a spec. A different package or technology is intent. A compatible bump stays with the gardener, behavior unchanged, and is not auto-merged. Can fail, once named: a locked version matches an advisory the scanner was told to read; a named product is past the field the constitution named; a new direct dependency the spec does not name; the change adds a package the registry marks deprecated. Reports, and does not block: abandonment, an available minor or a patch, a Scorecard number, a radar ring, and “latest.” While `supported-products` is unset, the horizon check has nothing to read, and the release does not claim that the stack is on supported versions. The advisory scan is a separate command. Unset there means that scan does not start either. Looser: the updater automerges where tests pass and a person would have merged anyway, which is the trusted-robot exception this digest has not taken, or one job aims at latest. Stricter: the dashboard is approved before any pull request exists, including a patch. The looser end lands a break the publisher called a patch, or a release that disappeared inside the cooldown, with no person. The stricter end leaves a known fix in a checkbox nobody opens. The digest still misses a break inside a patch a person did merge. That miss stays. Opening a replacement because a candidate looked better is forbid. Treating latest, a Scorecard number, or a radar ring as a failing check is forbid. Editing the product list from the wake is forbid. A new dependency, including a replacement, stays ask-first. An end-of-life cycle of a named product is ask-first, as a slice. Storing the brief is allow inside the watch. A cooldown, an abandonment threshold, and a patch window stay `unset` until they name them. This watch is not a workflow line.
21. Human-facing record. The agent is not given every document. A generated tour of the code is not a document a person will use. Digest: a person names each page or picture by the question it answers and by the reader’s need (learning a path, doing a task, looking up a fact, understanding why). The agent may draft. It does not add a page or a picture they did not name. A fact the code states, and that a session would look up, stays out of the always-loaded file. A fact the machinery states may be generated only by a command they named whose input is that machinery, so the page and the code stay the same text. A relation they want to see is a picture at one altitude they name. Each box cites a file. A box with no citation is unconfirmed. Grouping rules are theirs, because a folder is not a component. Why, and the alternative rejected, is written by a person when the decision is made, in the decision log the digest already keeps. While `human-docs` is unset, no picture and no generated page is required. The short map, the constitution, the specs, and the decision log stay. Looser: the agent keeps a docs site and redraws diagrams as it edits, and the next session treats those files as the architecture. Stricter: no generated page and no diagram. A person writes every sentence, and the code is the only map. The looser end publishes a picture that invents a box, and a novel nobody maintains. The stricter end leaves a person who does not read the diff with no picture of who talks to whom, and no record of why a decision was taken. The digest still misses a picture whose citations are real and whose grouping is wrong. That miss stays. A page or a picture they did not name is forbid. Pasting a human page into the always-loaded file is forbid. Drafting a named picture from an extract is allow. Accepting the page, the altitude, and the grouping rules is a human gate. A generator command, a renderer, and a citation check stay `unset` until they name them. This record is not a workflow line. A stale cited picture is a document that disagrees with the code, which the gardener already scans, once that command exists. Until the command is named, the sensor is absent.

### Cluster F — Where a restriction sits

The last cluster. Read back every forbid and every ask-first as one of: human gate, forge rule, sensor with a command, guide with no sensor yet. A guide with no sensor is named as such. If they cannot name the command, the sensor is absent and the suggestion names the stage that cannot start. Ask them to confirm the list. That confirmation is still a suggestion in the chat.

## Presets

Only when they ask for a starting point. One field per turn.

- Supervised. Digest gates G1–G4 with a person. Posture `read`. Fresh verifier sets `passes`. Author does not merge. Vertical slices. Two send-backs. No unattended starter. Every number `unset`.
- Metrics. The same, with posture `metrics`: evidence and a play-test, diff unread, red checks still blocking.
- Strict review. The same as supervised, plus a different person on every AI-written change, and the forge forbids author approval and author merge.
- Thin instructions. Invariants and fragile commands only. Compensations omitted until the same miss repeats. Human still on the gates they confirmed in cluster E. Thin is not a license to drop a gate they have not named.

## What a suggestion may name

A suggestion may name the file a decision would land in. Naming it does not create it.

- `docs/constitution.md`, with a field they gave or the token `unset`, and the consequence of `unset` in the same breath: the check reports and does not block, the stage does not start, or the merge does not happen. Fields: `complexity-score`, `complexity-ceiling`, `complexity-tools`, `diff-posture`, `instruction-model`, `asvs-level`, `secret-scan-command`, the five latency fields, page size, payload, timeout, rate, near-duplicate handling, the `AGENTS.md` line budget, code owners, the one-mechanism list, the risk-class list, the retry cap, unattended starts, merge identity, promote identity, `domain-watch`, `design-system`, `supported-products`, `human-docs`. `domain-watch` is the list they named, or `unset`. Each kept item has the question, the source class, the baseline fields, the cadence or `unset`, and who may accept a change of intent, of a price, or of a public claim. While the list is `unset`, no domain fetch starts. `design-system` is the system they named, or `unset`: this repo, a pinned package, or a registry. While it is `unset`, a UI slice has no visual bar and the check reports and does not block. A package version, a registry URL, and the sensor command stay `unset` until they name them. While the legal line is `unset`, an agent fetch of a source they did not name does not start. `supported-products` is the list of product ids they named, each with the field that fails, or `unset`. While the list is `unset`, the horizon check does not start and the release does not claim supported versions. A cooldown, an abandonment threshold, and a patch window stay `unset` until they name them. `human-docs` is the list of questions they named, or `unset`. Each kept item has the question, the reader’s need, the form (`picture` or `page`), and whether the answer is derived from the tree or written as a decision. While the list is `unset`, no picture and no generated page is required. The short map, the constitution, the specs, and the decision log stay. A generator command, a renderer, and a citation check stay `unset` until they name them.
- `AGENTS.md`, a short map. Pointers. The constitution is not pasted in.
- `docs/architecture.md`, `docs/security.md`, `docs/reliability.md`. Decisions they made. Unknowns stay questions.
- `docs/harness-card.md`. What is being built, in their words. Edges they accepted. What every slice does. Refusals tagged human gate, forge rule, sensor, or guide. Gates they kept. Module order, or the sequence they named. Where expected values freeze. CI order, with absent sensors named. Their retry cap. Blanks still `unset`. Unattended runs, or an explicit none.
- `docs/departures.md`. The topic, the pick, the failure mode it reopens or closes. The AISVS comparison when they did not take a different human on every change.
- One prompt contract per role they kept, one purpose each.
- A sensor: the command, the version pin if they gave it, and the failure sentence that tells the agent how to comply. A message that only says a violation was detected leaves that sensor absent. You do not invent the remedy.

After the last suggestion, stop. List the decisions they accepted, the fields still `unset`, the stages that cannot start, and the guides that are still only guides.
