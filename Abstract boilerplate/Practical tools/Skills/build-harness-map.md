# Map of the harness grill

The picture of [build-harness-prompt.md](build-harness-prompt.md). This file adds no rule. A box is a step the basis already names. A field the user has not answered stays `unset`.

## Two skills, one basis

Both skills suggest. A turn is one decision, one suggestion, then a wait. Neither writes.

```mermaid
flowchart TD
  basis["build-harness-prompt.md"] --> new["new-harness"]
  basis --> existing["existing-harness"]
  new --> empty["No harness yet. Start at the glimpse"]
  existing --> repo["Read the repository first"]
  empty --> turn["One question and one suggestion"]
  repo --> turn
  turn --> wait["Wait"]
  wait --> turn
```

## The order

A new-project grill walks this order from an empty product. An existing-project grill reads the files, opens on the widest gap, then walks the same order. A choice the repository already records is a question about whether to keep it.

```mermaid
flowchart TD
  read["Read the digest and the workflow"] --> A
  A["A · Glimpse"] --> B["B · Domain"]
  B --> C["C · Tech"]
  C --> D["D · Which lines run"]
  D --> E["E · Dial, one topic"]
  E --> next{"Another topic remains"}
  next -->|yes| E
  next -->|no| F["F · Place each restriction"]
  F --> stop["Stop. List accepted decisions, unset fields, stages that cannot start, and guides"]
```

A preset, if the user asks for one, is a suggestion inside E. One field is confirmed per turn. An unconfirmed field stays `unset`.

```mermaid
flowchart LR
  ask["User asks for a preset"] --> proposal["Proposed values"]
  proposal --> field{"This field confirmed"}
  field -->|yes| filled["Field is filled"]
  field -->|no| unset["Field stays unset"]
```

| Preset | What it proposes | What it leaves open |
| --- | --- | --- |
| Supervised | G1–G4 with a person, posture `read`, fresh verifier sets `passes`, author does not merge, vertical slices, two send-backs, no unattended starter | Every number |
| Metrics | The supervised set, with posture `metrics`: evidence and a play-test, diff unread, red checks still blocking | Every number |
| Strict review | The supervised set, plus a different person on every AI-written change, and the forge forbids author approval and author merge | Every number |
| Thin instructions | Invariants and fragile commands only. Compensations wait until the same miss repeats. Humans stay on the gates already confirmed in E | Any gate the user has not named |

## What a grill reads

```mermaid
flowchart LR
  grill["The grill"] --> basis["build-harness-prompt.md · the shared basis"]
  grill --> digest["Abstract-boilerplate.md · the reason for a rule"]
  grill --> lines["workflow.md · four sets of skills"]
  grill --> note["A Sources note, only when the suggestion depends on a claim in it"]
```

`21-operational-factory.md` is the note for the line between a guide and a check. `19-security-testing.md` is the note for what each scanner can fail, and when it runs. `22-stack-currency.md` is the note for a standing watch on the dependencies already in the tree. `23-domain-watch.md` is the note for a standing check on how the domain moves. `24-design-system.md` is the note for binding a session to a design a person has already published. `25-human-record.md` is the note for a page or a picture a person reads. A domain watch is not the Observe step. Observe reads harness signals. A design system is not a workflow line. A stack watch is not a workflow line. A human-facing record is not a workflow line. A compatible bump stays with the gardener. A horizon break and a replacement do not.

The product supplies domain and stack through the answers, and, on an existing repository, through the files. A missing file is `unset`. The grill does not install a factory, a bundled workflow, a skill pack, or a scaffold, and it does not approve, merge, or deploy. A request to write or apply the suggestion is answered by repeating the suggestion.

## Four knobs

Every later answer lands on one of these. A default inside an installer is not an answer.

```mermaid
flowchart TB
  user["The user"] --> domain["Domain · what it is, one-shape mechanisms, data classes"]
  user --> tech["Tech · stack, boot, commands. Unknown stays unset"]
  user --> flow["Workflow · which lines run, which stages are stops"]
  user --> model["Model · who drafts, who executes, who accepts, who may merge"]
  domain --> constitution["docs/constitution.md"]
  tech --> constitution
  flow --> constitution
  model --> constitution
```

## The interview

| Cluster | The grill asks | It stops and waits when |
| --- | --- | --- |
| A · Glimpse | Actors, outcome, non-goals, constraints already known. No technology. | The answer is a framework used to skip the outcome. Unknowns stay questions. |
| B · Domain | Mechanisms with one shape, data classes, irreversible edits. Then which movements would change a decision already accepted. A price, a public page, another company, a new product, a regulation, the product’s own history, and a conversation with a customer are examples, not a default list. | Accepted examples are the pin. A glossary is not. A movement they do not name stays `unset`. The dial for a watch they keep is topic 18. |
| C · Tech | Language, framework, forge, boot, test, journey, the secret, SCA, SAST, and DAST commands, the staging host DAST may touch, where the trace lives, the design system, and the product cycles they will watch. The design system is this repo, a pinned package from another project, or a registry they name. The product cycles are a list of product ids and the field that fails. The dial for a list they keep is topic 20. The dial for the four scanners is topic 9. | A command is unknown. That command stays `unset`, and the suggestion names the stage that cannot start. A detector's guess is not a choice. While the design system is `unset`, a UI slice has no visual bar. While `supported-products` is `unset`, the horizon check does not start. |
| D · Lines | Product, slice, bug, ship, as stops. | A small change would skip its spec, unless the user says that departure out loud. |
| E · Dial | Four answers on each topic, in order, after the three ends are stated. | The answer is silence. "Does not look" is recorded as a departure. |
| F · Placement | Each forbid and each ask-first, read back as a human gate, a forge rule, a sensor, or a guide. | This is the last question. A sensor with no command is absent, and the stage that needs it does not start. |

## Lines the user may keep

Kept only when the user accepts them. A vertical slice is the digest's build unit. One writer per working tree. Readers may run together.

```mermaid
flowchart LR
  glimpse["Glimpse"] --> intent["Intent · topic 1"]
  intent --> constitution["Constitution"]
  constitution --> red["Red feature list"]
```

Product, once.

```mermaid
flowchart LR
  spec["Spec · topic 2"] --> plan["Plan · topic 3"]
  plan --> implement["Implement"]
  implement --> verify["Verify · topic 4"]
  verify --> evidence["Evidence · topic 5"]
  evidence --> posture["Posture · topic 6"]
  posture --> merge["Merge · topic 13"]
```

Slice, per feature. A one-layer feature cut fails the plan. A horizontal foundation, then models, then services, then endpoints, is the published counter-pattern.

```mermaid
flowchart LR
  assess["Assess"] --> accept["Accept"]
  accept --> fix["Fix"]
  fix --> bugverify["Verify"]
```

Bug, when accepted behavior is already broken. This line does not re-enter intent.

```mermaid
flowchart LR
  candidate["Candidate"] --> rehearsal["Rehearsal"]
  rehearsal --> promote["Promote · topic 13"]
  promote --> canary["Canary"]
```

Ship. Promote stays a person until a canary and a rehearsed rollback exist.

These fields ride on the lines. They are constitution choices from the dial, not extra stages: risk classes, complexity, security, capacity, reliability, privacy, operability, review, retry, unattended starts, cleanup, instruction age, the signals the user will actually read, a domain watch, a design system, a stack watch, and a human-facing record. A domain watch is not the Observe step. Observe reads the harness. A domain finding re-enters the product line only when a person accepts that it changes intent or accepted behavior. A design system is not a workflow line. A UI slice still goes spec, plan, implement, verify, evidence, merge. While the system is unset, the visual bar has nothing to measure. A stack watch is not a workflow line. The dependencies already in the tree are looked at when no feature is in progress. A compatible bump stays with the gardener and is not auto-merged. A horizon break and a replacement re-enter as a slice and as intent. While `supported-products` is unset, the horizon check has nothing to read. A human-facing record is not a workflow line. A person names each page or picture by the question it answers. While `human-docs` is unset, no picture and no generated page is required. The short map, the specs, and the decision log stay.

## The dial

Asked of every topic. An explicit answer is the only answer that counts.

```mermaid
flowchart TB
  topic["One topic"] --> auto["Automation · none, agent drafts, agent executes, unattended start"]
  topic --> human["Human · every time, this risk class, evidence only, does not look"]
  topic --> quality["Quality · a bar that names the measure, the place, and the fail, or unset"]
  topic --> restrict["Restriction · forbid, ask first, allow inside the slice, out of scope"]
  auto --> record["Record the pick and the failure mode it opens or closes"]
  human --> record
  quality --> record
  restrict --> place["F places forbid and ask-first"]
```

A number without a measure, a place, and a fail is not a bar. The grill invents no millisecond, page size, ceiling, level, line budget, or rate.

```mermaid
flowchart LR
  restrict["Forbid or ask first"] --> kind{"Where it can fail the run"}
  kind -->|a person and a named artifact| gate["Human gate"]
  kind -->|the forge| forge["Forge rule"]
  kind -->|a command, with a remedy sentence| sensor["Sensor"]
  kind -->|a sentence the agent is asked to obey| guide["Guide, labeled as a guide"]
  sensor --> missing{"Command named"}
  missing -->|no| absent["Sensor absent. That stage does not start"]
```

## Twenty-one topics

The order is the basis order. Where the basis names a single stance, the other columns say so.

| # | Topic | Digest stance the basis states | Other ends the basis offers | Unset, or a departure |
| --- | --- | --- | --- | --- |
| 1 | Intent | A person accepts worth-building and the non-goals | An intake agent decides | Skipping it builds the wrong product |
| 2 | Spec and oracles | A person freezes done-means, seams, and expected values before code. A small change still has a spec. An open question is not an acceptance | The agent accepts its own recommended answers, or a docs change skips the spec. Stricter: a guess that moves authorization, a data class, or a budget returns to the person | Skipping the spec on a small change, said out loud |
| 3 | Plan | Name the existing mechanism, the blockers, and a cut through every layer the slice touches. A one-layer feature cut fails | The implementer revises the approach while coding | The basis names no stricter end |
| 4 | Who sets the pass | A fresh session, with no author transcript, after the journey matches the frozen steps. The author leaves `passes` false | The coding agent sets it after driving the interface | A green suite whose reproduction never ran. Tests written while looking at the faulty code |
| 5 | Evidence | The frozen example still holds, and a small rule change fails it. A deletion-only red test does not count. Green complexity scores do not prove the spec | The basis names no other end | The basis names no unset token. A deletion-only red test does not fill the evidence |
| 6 | Routing posture | `read` or `metrics`. Both refuse the author's merge. An agent's approval is not a person's | Looser: low-risk changes merge with no extra human and the prompter counts, or agents squash-merge. Stricter: a different person reviews every AI-written change, and the forge forbids author approval and author merge | `unset` does not merge. The suggestion says which published end the pick fails |
| 7 | Risk classes | Authentication and authorization; value, quotas, or irreversible user data; stored shape and migrations; oracles, linters, or the pipeline; a slice no check covers; production promotion | The user may add a row | A dropped row |
| 8 | Complexity | `crap` or `cognitive`, plus a ceiling the user names | Report cyclomatic complexity, CRAP, and cognitive complexity | `unset` blocks on neither score. The grill installs no ceiling |
| 9 | Security | Three triggers if kept: every change; a critical-path diff, with one allow and one deny; once at release, the requirement set at the level the user names. Secrets and SCA on the change block the merge. SAST blocks the merge on named rules only. DAST runs on named staging at rehearsal and blocks the promote on named rules only. A dependency already in the tree is topic 20 | Professional review reserved for a named surface. Looser: every scanner reports and none blocks. Stricter: AISVS AC.4.2, every scan on every AI pull request | The level stays `unset` until named. A level the pipeline will not run is not claimed. An unnamed scan does not run and is not claimed. Unnamed blocking rules report. DAST against production. An exception with no owner or expiry |
| 10 | Capacity, reliability, privacy, operability | Each bar is on, or `unset` | The basis names no competing end | Latency without the five fields, or without a trace the agent can query, is not a gate. Privacy without return, logging, retention, and access stays `unset` |
| 11 | Review | Several read-only lenses on one frozen diff. A standards list and a spec list, kept apart. A finding cites a line | One reviewer, or review until agents are satisfied | Author and judge in one session |
| 12 | Retry | Two send-backs. The third goes to the person with the spec, the diff, and the failures | Three attempts then raise. Two CI runs then a person. A security-sensitive red check stops at a comment | Unbounded retry |
| 13 | Merge and promote | Who may merge, by the forge if the user wants the ban to be real. Promote stays a person until a canary and a rehearsed rollback exist | The first production exposure is the one the user records | The agent's button on the forge, offered as the posture |
| 14 | Unattended starts | None, or a subset of: a person with write access assigns or mentions; a clock already in the decision log; a failed check | A recorded exception that names the one branch a model job may push | A second agent's label. A model job holding the token that writes issues, reviews, or the default branch. A secret-bearing workflow that does not wait for a person who did not write the triggering text |
| 15 | Cleanup | A scheduled gardener. Behavior unchanged. Not auto-merged | Small refactor pull requests auto-merge | A behavior change that stays inside the cleanup. It re-enters as a feature |
| 16 | Instructions over time | `instruction-model` named, or `unset`. Compensations are dated and removed when the model changes. Invariants, frozen oracles, and fragile commands stay | A repeated miss becomes a check, or a judgement in the reviewer file | The constitution pasted into the always-loaded file. That file stays a short map into `docs/`. A page or a picture a person reads is topic 21 |
| 17 | Signals the user will read | Slice resolution, two-week line churn, defects found after production, time at the spec gate, attempts to weaken an accepted example, verifier rejects where the author's tests were already green | The basis names no second scoreboard | Lines of code, prompt count, or a green suite, if the user explicitly chooses that departure |
| 18 | Domain watch | A person names each watch before it runs: the question that would change an accepted decision, the source class, the fields stored as the baseline, a cadence or `unset`, and who may turn an observation into a change of intent, of a price, or of a public claim. The agent may draft the list. It does not accept it. An observation is not an interpretation | Looser: “monitor the market,” a vendor turns a sentence into the URLs and the schedule, and a detection rewrites a comparison, a price, or the intent. Stricter: no agent fetch, a person brings every external item, and every signal waits, including one that changes nothing | A watch they did not name. A cadence, a competitor, a URL, or a threshold they did not name. A current row with no retained past, offered as a history. The legal line, until they record it. This watch is not the Observe step |
| 19 | Design system | One system a person has named, already in this repo or installed from another project as a versioned package. Tokens and component names are what a session obeys. The agent drafts a screen from those components. It does not publish the system, add a component, a token, or a color, or accept a new visual baseline | Looser: extract a look from a screenshot or a URL and use it, or copy a public kit and restyle it, with a guide and no sensor. Stricter: no generated screen until a person has drawn the frame, and the agent only fills props on components that frame already mapped to code | `design-system` unset. A UI slice then has no visual bar, and the check reports and does not block. A package version, a registry URL, or a sensor command they did not name. A system they did not name. A screen that is on-system and the wrong screen. That miss stays |
| 20 | Stack currency | A person names each product cycle. The updater bot opens a compatible bump and a minimum security fix. The agent drafts the brief and does not merge. A person merges or closes every bump. A horizon break or a major is a slice. A different package is intent. A compatible bump stays with the gardener and is not auto-merged. Abandonment, an available minor, a Scorecard number, a radar ring, and “latest” report and do not block | Looser: the updater automerges when tests pass, or one job aims at latest. Stricter: approval on the dashboard before any pull request, including a patch | `supported-products` unset. The horizon check then does not start, and the release does not claim supported versions. A cooldown, an abandonment threshold, or a patch window they did not name. This watch is not a workflow line |
| 21 | Human-facing record | A person names each page or picture by the question it answers and by the reader’s need. The agent drafts. It does not add a page or a picture they did not name. A lookup the machinery states is generated by a command they named. A relation is a picture at one altitude, each box citing a file. Why, and the alternative rejected, stays in the decision log, written when the decision is made | Looser: the agent keeps a docs site and redraws diagrams as it edits, and the next session treats those files as the architecture. Stricter: no generated page and no diagram. A person writes every sentence, and the code is the only map | `human-docs` unset. No picture and no generated page is required. The short map, the specs, and the decision log stay. A generator command, a renderer, or a citation check they did not name. A picture whose citations are real and whose grouping is wrong. That miss stays. This record is not a workflow line |

`read` means a person other than the author reads the diff, including the tests, on a risk class, when nobody can name the blind spot, and on a sample of evidence-only merges. `metrics` means that person reads the evidence and play-tests the running system, and does not read the agent diff.

CRAP is the score that keeps paths easy for an agent. Cognitive complexity is the score that keeps control flow easy for a person.

## Where a recommendation becomes operational

```mermaid
flowchart TD
  rec["A recommendation from the digest"] --> live{"Something other than the model can fail the run"}
  live -->|schema, test, forge rule, or a human gate with a named artifact| operational["Operational. It can stop the next stage"]
  live -->|a sentence in a prompt| guide["A guide. Labeled as a guide"]
```

The failure text of a sensor says how to comply. A message that only says a violation was detected leaves that sensor absent.

## What a suggestion may name

Naming a file does not create it. The suggestion says which decision would land there.

```mermaid
flowchart TD
  suggestion["The suggestion"] --> c["docs/constitution.md · a value they gave, or unset, and the consequence"]
  suggestion --> a["AGENTS.md · a short map, pointers only"]
  suggestion --> t["docs/architecture.md, security.md, reliability.md · decisions only"]
  suggestion --> h["docs/harness-card.md · the operating card"]
  suggestion --> d["docs/departures.md · each pick against the digest"]
  suggestion --> p["One prompt contract per role kept · one purpose each"]
  suggestion --> s["A sensor · command, version pin if given, remedy sentence"]
```

Constitution fields, each a value the user gave or the token `unset`: `complexity-score`, `complexity-ceiling`, `complexity-tools`, `diff-posture`, `instruction-model`, `asvs-level`, `secret-scan-command`, `sca-command`, `sca-release-policy`, `sast-command`, `sast-blocking-rules`, `dast-command`, `dast-target`, `dast-blocking-rules`, the five latency fields, page size, payload, timeout, rate, near-duplicate handling, the `AGENTS.md` line budget, code owners, the one-mechanism list, the risk-class list, the retry cap, unattended starts, merge identity, promote identity, `domain-watch`, `design-system`, `supported-products`, `human-docs`. While a scan command is `unset`, that scan does not run and the release does not claim it. DAST also needs `dast-target`. While `sast-blocking-rules`, `dast-blocking-rules`, or `sca-release-policy` is `unset`, those findings report and do not block. `domain-watch` is the list they named. Each kept item has the question, the source class, the baseline fields, the cadence or `unset`, and who may accept a change of intent, of a price, or of a public claim. While the list is `unset`, no domain fetch starts. `design-system` is the system they named: this repo, a pinned package, or a registry. While it is `unset`, a UI slice has no visual bar and the check reports and does not block. A package version, a registry URL, and the sensor command stay `unset` until they name them. While the legal line is `unset`, an agent fetch of a source they did not name does not start. `supported-products` is the list of product ids they named, each with the field that fails, or `unset`. While the list is `unset`, the horizon check does not start and the release does not claim supported versions. A cooldown, an abandonment threshold, and a patch window stay `unset` until they name them. `human-docs` is the list of questions they named. Each kept item has the question, the reader’s need, the form (`picture` or `page`), and whether the answer is derived from the tree or written as a decision. While the list is `unset`, no picture and no generated page is required. The short map, the specs, and the decision log stay. A generator command, a renderer, and a citation check stay `unset` until they name them.

While a field is `unset`, the same row states the consequence: the check reports and does not block, the stage does not start, or the merge does not happen.

The operating card carries, in the user's words: what is being built, the edges they accepted, what every slice does, refusals tagged with their placement, the gates they kept, module order or the sequence they named, the test ladder and where expected values freeze, CI order with absent sensors named, stop and retry at their cap, blanks still `unset`, and unattended runs or an explicit none.

`docs/departures.md` records the topic, the pick, and the failure mode it reopens or closes, including the AISVS comparison when a different person does not review every change.

Numbers the grill leaves untouched, wherever they appeared as anecdotes: 800, 2000, 6, 8, 10, 12, 30, 0.82.

## Where a grill stops

```mermaid
flowchart TD
  last["Last suggestion"] --> list["List accepted decisions, unset fields, stages that cannot start, guides that are only guides"]
  list --> halt["Stop"]
  halt --> nofile["No file written"]
  halt --> noscaffold["No scaffold"]
  halt --> nonumber["No anecdote copied into an unset field"]
```
