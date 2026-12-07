# How a recommendation becomes a factory

Source dossier. Research date: 5 December 2026. The question was how the recommendations already in this digest become something a person can run, and whether a factory that installs into any project is the shape that does it. The critique, stated before these pages were read: a factory is supposed to be agnostic, and it should instead be built by the user from domain needs, tech needs, workflow needs, and a choice of how much AI goes in it and where. Read against [workflow.md](<../Practical tools/workflow.md>), against `Laravel React boilerplate/` as the one transcription this project has already made, and against `17-unattended-runs.md`, which already recorded the factory skill, StrongDM, and Factory.ai as unattended-run controls. Those three are not re-litigated. The digest was not rewritten from this note. No factory was installed.

Pages below were fetched in full unless a claim is marked as an earlier note or as a talk that was not watched. “Primary” means the repository or the author owns the page. A README’s attribution of an idea to a video is the README’s sentence. It is not a viewing of the video.

## The answer

A factory is the runtime that makes a recommendation fail when it is missed. A prompt that repeats the recommendation is still a guide. The useful substrate is small: a state machine that refuses the next stage until the artifact exists, a gate the model cannot talk past, a cap on retries, and empty slots a person fills. The factory becomes a second, hidden constitution when those slots ship already answered.

The word agnostic does not appear in the software-factory README, in `factory/DESIGN.md`, or in Matt Pocock’s `software-factory` skill. The claim those files do make is narrower. Pocock’s skill, fetched 5 December 2026, is a vocabulary for designing a factory. Its sentence is: buy the services and build the tasks; the tasks carry the user’s design, the services are generic. [cbeeswax/software-factory](https://github.com/cbeeswax/software-factory) at `09c393a` (5 December 2026) says it implements that skill, and then ships one filling of every slot: GitHub Issues, GitHub as the git host, an agent session as the orchestrator, a worktree on that same machine as the runner, and a fixed stage graph. The installer’s next step asks the user to set `checks`. Playbooks, routing, approval, model names, and the two skill packs stay on the defaults until someone edits the JSON or the code.

That split is the tension, and it is older than these agents. Jack Greenfield, July 2004: a software factory is a development environment configured to support the rapid development of a specific type of application. The OOPSLA 2003 paper with Keith Short: an IDE loaded with a software template for one product family. The generic tool is the substrate. The factory is the template for a family. Installing one pipeline into every repository reverses the two.

What is actually open in the shipped factory, and what has already been decided:

| Knob | Left for the project | Already decided in the install |
| --- | --- | --- |
| Domain | The charter files, if the project has them. Lessons, after jobs have failed. | Intake, an agent, decides whether the ticket is worth building. Default escalate paths name migrations, billing, auth, `.github`, and the factory. Surfaces include `pii`, `ui`, `api`. |
| Tech | `checks` and `setup`, when set. A project’s `surfacePaths` replace the default for that surface. | The factory is a Node program. `detectChecks` reads `package.json`, pytest, Go, and Cargo. The suppression scan knows ESLint, Biome, `# noqa`, pylint, TypeScript ignore, pytest, Go, and JUnit. A reviewer may trust the gate’s test record only when the output is a `node --test` summary. `composer.json` is a dependency surface and is not a detected check. |
| Workflow | `planReview` (`high-pain`, `always`, `never`), `specReview`, the caps, `playbooks` if the JSON overrides `core.mjs`. | One line: intake, sometimes design, spec, spec check, build, gate, reviews, approve, merge, retro. Six kinds. Docs, chore, and spike skip design and the spec check. A bug skips design. Decompose files new tickets with the `factory` label. |
| How much AI, and where | `approval.autoMerge` (default false), `auditRate`, `models`, `skills.autoInstall`, `maxAutoAnswers` (default 2). | The gate, the merge pin, the base check, and the caps are code. Intake, design, spec, grill, build, review, approve, and retro are agents. The builder reviews its own diff before hand-back. The grill’s recommended answers can be accepted by the factory. Two skill packs are installed at the start of a run. |

A generic factory is a useful substrate while it is the machine that refuses a missing artifact, and while the domain, the commands, the stage graph, and the model’s permissions are still empty. It erases the decision when the example filling is what `install.mjs` copies, and the project’s real choices survive only as files the agents are told to read if they happen to exist.

This project already separated those choices, in prose. The digest leaves the constitution open. [workflow.md](<../Practical tools/workflow.md>) draws four lines and adds no rule. `Laravel React boilerplate/recipe.md` fills one domain (one application, session cookie, policies, a single error shape), one tech (Laravel 12, Inertia, React 19, Pest, Playwright), one workflow (the four lines, one prompt per session), and one AI placement (the steward at the four gates, the verifier sets `passes`, the implementer does not merge, Read or Metrics). That folder is a schema. It is not a runtime. A factory for that schema would be those refusals as checks and those gates as stops. It would be built from the recipe. It would not be this install with `checks` pointed at `php artisan test`.

## What the shipped factory operationalizes

Taken from the tree at `09c393a`. These are the parts that turn a recommendation into a step the next run cannot skip. Each one is a file, not a slogan.

**Code decides, agents recommend.** `factory/bin/job.mjs` is the only writer of job state. The skill’s three rules tell the orchestrator to follow the script’s `NEXT:` line, to delegate stage work, and to refuse a verdict the agent did not write. An intake acceptance is refused until `intake.md` exists. A spec is refused while its boundary probes fail. A review verdict is refused unless the file’s heading matches the verdict and “What I checked” is non-empty. Commands out of order are refused. `AGENTS.md`: a decision belongs in `factory/lib/core.mjs` with a test.

**A gate the model does not sit on.** After the build, a script runs the project’s checks and scans the diff. A failing build returns to the builder and does not reach a reviewer. The scan blocks a new credential, a lint or type suppression, a skipped or focused test, a deleted test file, an uncommitted file, a merge conflict, a new file over 500 lines, and a diff over 800 lines, unless `slop.mode` is `warn`. Credentials always block. A gate that ran no checks does not auto-merge (`decideApproval` in `DESIGN.md`). The same gate runs again before merge if the base branch moved (`decideBaseCheck`). The merge names the commit the gate and the reviewers passed.

**Brakes before accelerators.** `approval.autoMerge` is false. Collected tickets wait under `factory:triage` until a person adds `factory`. Review rounds, gate failures, and spec revisions each stop at a cap. A gate failure whose signature repeats the one before it is handed to a person as not converging (`decideGateFailure`). The README states the reason in one line: every trigger is an accelerator, and accelerators without brakes produce slop at speed.

**The pipeline is a function of the job, and the diff can add reviewers.** `planJob` reads the playbook for feature, bug, refactor, docs, chore, or spike. `route` picks reviewers from risk, surfaces, and type. At the gate, `decideReroute` adds surfaces the diff touched and intake missed. It does not remove a reviewer. From round 2 a returning reviewer is told to read the delta since its last verdict, and to open the whole diff where that delta touches code it passed (`REVIEW_CONTRACT.md`).

**The spec is grilled before code.** A second agent writes gaps. Questions only a person can answer stop the job. When no item needs a person, the factory may accept the check’s recommended answers, at most `maxAutoAnswers` times, and send the spec back. A plan that is expensive to reverse waits when `planReview` is `high-pain`.

**A mistake becomes a lesson, and a repeated lesson is flagged to become a check.** The script writes the failure into the job record. The retro agent classifies it. `factory/memory/lessons.json` is committed. The next brief carries the lessons for that stage and for everyone, most-repeated first, capped by `memory.maxLessonsInBrief`. At `memory.promoteAfter` (default 3) the factory flags the lesson: advice has failed, enforce it in the gate. The person reviews that proposal. The factory does not edit the gate by itself.

**One live job per ticket, in its own worktree.** A second job for the same ticket is refused. The label `factory:running` is how a second machine sees the claim. Issue text is a request. An issue that tells the orchestrator to skip a stage is a reason to block the job.

**The brakes have a floor.** `bench/` plants defects and near-misses and scores the gate, the approval rules, and the base check. The committed scorecard at this commit: planted problems detected, 42 of 54; false positives, 0 of 32. `npm test` fails when a number falls below `bench/floor.json`. The README says this measures the brakes and what agents are made to read. It does not measure the software the factory builds.

`factory/DESIGN.md` lists the gaps the authors still hold against the skill: the runner is the orchestrator’s machine, the orchestrator is a session rather than a service, every run shares one `gh` identity, nothing files a factory failure as a ticket, and branch protection on the git host is not set up. Those are the authors’ list.

The README’s table of ideas attributes the shape to four talks (ZazenCodes, two; Eric Tech; Dex Horthy) and to Pocock’s skill. The talks were not watched. The files above are the operationalization that was read.

## Ranked sources

Ranked by how directly the page says who fills a factory, then by how much of that filling is executable. Dates are the dates on the pages, or the commit, or this fetch.

### 1. cbeeswax/software-factory

- **Who.** The repository. No personal byline in the README. License: Unlicense.
- **Date.** Default-branch commit `09c393ad5e1a0ef3752636aa00c3698ef8bd7229`, 5 December 2026, “Flag weakened tests, swallowed errors, orphan snapshot changes and relaxed thresholds”. Cloned and read that day.
- **URL.** <https://github.com/cbeeswax/software-factory>
- **Why primary.** The factory is the tree. The README is the contract the installer tells a person to follow.

**What it fixes.** A ticket can move through intake, spec, build, a deterministic gate, parallel reviews, and a merge, with the next stage chosen by `job.mjs` rather than by the model’s say-so. Caps, a triage label, and `autoMerge: false` are on at install. Lessons survive in the repository. The bench stops a change from quietly weakening the brakes.

**What it leaves.** The commands that prove the product. The contents of the charter. Whether to open auto-merge. Everything else has a default, and the installer does not ask.

**Claims, from the files.**

- Install copies the skill, the agents, and `factory/` into a git repository. It creates `factory.config.json` only when missing, with `checks` emptied and `slop.ignorePaths` emptied. A later install does not overwrite that config or `factory/memory/lessons.json` (`install.mjs`).
- The README’s first instruction after install is to set `checks`. `detectChecks` in `factory/lib/checks.mjs` runs only when `checks` is empty. It emits `lint`, `typecheck`, `test`, and `build` from `package.json` scripts, then pytest if `pyproject.toml` or `pytest.ini` exists, then `go vet` and `go test`, then `cargo test`. The comment above the function: configure them explicitly for anything real.
- `DEFAULT_CONFIG.playbooks` in `factory/lib/core.mjs` is the workflow. Feature: design when risk is not low or the change is hard to reverse; test-first thin slices. Bug: no design; a failing test first; no refactor along the way. Refactor: characterization tests; behavior unchanged. Docs, chore, and spike: no design and no spec check. Spike also sets `autoMerge: false`, and `decideApproval` turns that into “a spike is never merged without a human.” `planJob` skips the spec check when the playbook sets `specCheck: false`. `mergeConfig` overlays a project JSON on these defaults. The shipped `factory.config.json` has no `playbooks` key, so the defaults stand.
- `skills.sources` names `addyosmani/agent-skills` and `mattpocock/skills`. `skills.autoInstall` defaults true. The orchestrator runs `skills.mjs ensure` at the start of a run. Agents carry fallback instructions so a missing skill still has a procedure. A test fails if an agent names a skill the factory neither installs nor lists as optional.
- `REVIEW_CONTRACT.md` allows a reviewer to skip re-running the suite only when the gate file’s check lines match a `node --test` summary: passed at least 1, and passed + skipped + todo equals run. Any other shape, including “Test counts unavailable: the output has no node --test summary”, is a stale record.
- Suppression rules in `core.mjs` match `eslint-disable`, `biome-ignore`, `# noqa`, `pylint: disable`, `nolint`, `@ts-ignore`, `@ts-nocheck`, `# type: ignore`, JS `.skip` / `.only`, pytest and unittest skip, Go `t.Skip`, and Java `@Disabled` / `@Ignore`. Prose extensions `.md`, `.markdown`, `.rst`, `.adoc` are exempt from those rules. The extension list is a constant, not a config key.
- `surfacePaths.deps` includes `composer.json` and `composer.lock`. `detectChecks` does not read them. `surfacePaths.ui` includes CSS, HTML, JSX, TSX, Vue, Svelte, and `components/`. A matching path adds the UX and UI reviewers.
- `approval.escalatePaths` defaults to `**/migrations/**`, `**/billing/**`, `**/auth/**`, `.github/**`, `factory/**`, `.claude/**`. `charter` defaults to `PRODUCT.md`, `DESIGN.md`, `CONSTRAINTS.md`, `GLOSSARY.md`, `CONTEXT.md`, and `docs/adr/**` at the repository root. A change to a charter file goes to a human. An empty list turns the charter off. The factory does not create those files.
- Models default to Claude names: `fable` for intake, `opus` for the other stages, `sonnet` for low and medium review, `opus` for high. The README says Copilot treats the names as hints.
- Known limits the README prints: the Sentry source has not been run against a real account; the Copilot path has not been run in Copilot; job files under `factory/jobs/` are local and uncommitted; a label on GitHub does not start work until `/factory run`.

### 2. Matt Pocock, `software-factory` skill

- **Who.** Matt Pocock.
- **Date.** Fetched from `main` on 5 December 2026. The 3 November 2026 read is `17-unattended-runs.md`. This fetch is the design vocabulary. The November claims about explore, decompose, and the dictionary are not re-derived here.
- **URL.** <https://github.com/mattpocock/skills/blob/main/skills/in-progress/software-factory/SKILL.md>
- **Why primary.** The factory’s `DESIGN.md` says to use this skill’s terms, and only these, when changing the factory. `disable-model-invocation` is set. A person loads it.

**What it fixes.** It separates a slot from the product that fills it, and it gives five questions that finish a task: what starts it, what it reads and writes, what it starts next, where a human re-enters, what stops two runs. A run never waits. It ends. The human’s later edit starts a new run.

**What it leaves.** Every product, and every task. The skill is the language. It is not a pipeline.

**Claims, this fetch.**

- A software factory is a system of agents that turns tickets, pull requests, and schedules into merged code, deployed on remote infrastructure the user chooses.
- Services are slots: ticket tracker, ticket source, git host, orchestrator, runner, observability platform. One product may fill several slots. Three sketches sit side by side: all on GitHub, Linear plus GitHub, and an application the user owns. The runner examples include Actions, E2B, Daytona, or a VPS.
- “Buy the services and build the tasks: the tasks carry the user’s design, the services are generic.”
- Three brakes: automated checks, a separate review run that reads the diff cold, and a human reading the pull request. What the human catches becomes a check. Add one trigger at a time. Cap a loop at a few tries. The skill publishes no count.
- A design is finished when every slot names a product, or a deliberate none for observability, and every task has an answer to every question.
- The runner is disposable. Nothing on it survives the run. Memory of earlier runs is the ticket tracker, the git host, and the orchestrator. The shipped factory’s `DESIGN.md` says its runner fails this test: job state lives on the orchestrator’s disk.

The skill’s “services are generic” is the agnostic claim, and it applies to the slots. It does not say the tasks are generic. The shipped factory fills the tasks as well.

### 3. Jack Greenfield, “The Case for Software Factories,” and Greenfield and Short, OOPSLA 2003

- **Who.** Jack Greenfield, Microsoft. The paper is with Keith Short, Visual Studio Enterprise Frameworks and Tools.
- **Date.** Article, July 2004. Paper, OOPSLA 2003 companion, 26 October 2003.
- **URL.** <https://learn.microsoft.com/en-us/previous-versions/aa480032(v=msdn.10)>
- **Also.** <https://s23m.com/oopsla2003/greenfield.pdf>
- **Why primary.** These are the pages that defined the term as a configured environment for one family of applications. The 2004 Wiley book was not used. Standish figures in the article were not re-audited and are not used below.

**What it fixes.** It says why a factory that fits every product fits none. Economies of scope come from a product family whose members vary and share features. The factory captures how to build that family: patterns, frameworks, models, tools, and a process for using them.

**What it leaves.** The family. A schema for portfolio-management applications does not build a compiler. The article’s industrialization analogy is a prediction about demand and capacity. It is not a measurement of an agent harness.

**Claims.**

- July 2004, the summary: a software factory is a development environment configured to support the rapid development of a specific type of application.
- The recurring pattern he names, after Roberts and Johnson: reusable abstractions for a domain, a runtime that codifies them, then a language and tools that automate assembly. A framework defines an archetypical product. Mapping each variant onto it is the step the language is supposed to cheapen.
- OOPSLA 2003, section 1.4: a software factory systematically captures knowledge of how to produce the members of a specific product family and applies those assets to automate development of the members. There is a cost to building the factory. The trade-off is the product-line trade-off.
- Section 2.4: a software schema for a product family, the processes for capturing and using that information, and the tools that automate the process, form a software template. An IDE loaded with that template is a factory for the family. “This is what we call a software factory.”
- The same section: powerful abstractions that hide a lot of code address highly specialized domains. A general-purpose modeling language is the wrong tool for the automation they want. They refuse UML for that job and ask for domain-specific languages.
- Tools “for banking and health care” are the picture. They are different tools. They are not one tool with a check command swapped in.

The agent factories below reuse the word and drop the family. Pocock’s tasks-carry-the-design sentence is the part that still matches Greenfield. A single installable pipeline does not.

### 4. GitHub Spec Kit, workflow engine

- **Who.** GitHub, Spec Kit.
- **Date.** `docs/workflows/overview.md` and `workflows/speckit/workflow.yml` fetched 5 December 2026. The workflow file’s `version` field is `1.0.2`. It requires Specify CLI `>=0.15.1`. The command sequence and the bug-fix gate are already in `05-outer-workflow.md` (27 October and 4 November 2026). This fetch is the engine that runs a sequence.
- **URL.** <https://github.com/github/spec-kit/blob/main/docs/workflows/overview.md>
- **Also.** <https://github.com/github/spec-kit/blob/main/workflows/speckit/workflow.yml>
- **Why primary.** The YAML is the artifact the CLI executes. The overview is the project’s own description of gates, resume, and overlays.

**What it fixes.** A multi-step process becomes a resumable run: agent commands, prompts, shell, control flow, and a human gate. State is per run. A gate pauses until a verdict. An overlay can fill a slot or insert, replace, and remove steps. It cannot change the base input schema. The overview says a catalog listing is not a code review, and community workflows are checked for form, not audited.

**What it leaves.** The constitution, the checks, the domain, and any step the bundled file does not contain. The engine will run a workflow the user writes. The bundled `speckit` workflow is one workflow.

**Claims, this fetch.**

- Bundled workflows: `speckit` (specify, plan, tasks, implement, with review gates after specification and planning), `bugfix`, `assess`.
- `workflows/speckit/workflow.yml` steps, in order: `speckit.specify`, a gate `review-spec` whose reject aborts, `speckit.plan`, a gate `review-plan` whose reject aborts, `speckit.tasks`, `speckit.implement`. There is no constitution step and no separate verify step. The last command is implement.
- The integration input defaults to `auto`. The file lists claude, copilot, gemini, opencode, and alquimia as an advisory `any` set, and says the set is not closed.
- Approving the specification does not approve the plan. An empty verdict keeps the pause.

The engine is a substrate in Greenfield’s sense: a tool that can be loaded with a template. The bundled template is still a process. Note 05 already recorded that Spec Kit’s task template blocks every story on a horizontal foundation and then orders models, services, endpoints. Running `speckit` as the factory reinstalls that process. An overlay can insert a step. It does not, by itself, replace the task order inside `speckit.tasks`.

### 5. BMad Method

- **Who.** BMad Code.
- **Date.** `README.md` on `main`, and the customize page, both fetched 5 December 2026. The README describes v7. The game-dev module page was not fetched. The README says that module is still v6.12.
- **URL.** <https://github.com/bmad-code-org/BMAD-METHOD/blob/main/README.md>
- **Also.** <https://docs.bmad-method.org/customize/customize-bmad/>
- **Why primary.** The project’s own install contract and the page that says where a project’s overrides live.

**What it fixes.** A shipped method can be overridden without editing the installed skills. Team overrides sit in committed files under `_bmad/custom/`. Personal overrides sit in gitignored files. An update is not supposed to wipe them. The README’s sizing rule: a small change goes to `bmad-build`; larger work gets specs, UX, architecture, and tickets. Optional modules exist for founding a company, creative work, test architecture, and game development.

**What it leaves.** The module. Installing `method` still installs a software-delivery cast and a facilitation engine. Customization is a layer on that cast. The user asks `bmad-customize` to write the override. The agent chooses the file.

**Claims.**

- Requires an agent that loads skills, `uv`, Node 22 or newer, and git. The headless example is `npx bmad-method install -m method -t claude-code -y`.
- Core Tools is mandatory. BMad Method adds the delivery agents and the build workflows. The README names a chief-of-staff agent and specialist roles for analysis, planning, UX, architecture, tickets, and implementation.
- The customize page: agents keep fixed names so “talk to Mary” stays stable. Role focus, principles, standing facts, workflow settings, document sections, and cross-skill rules are the overridable part. A cross-skill rule can tell every `bmad-*` skill to read a file such as `docs/api-standards.md`.
- `bmad-build-auto` is described, on the skills reference linked from the README’s tree, as one unattended implementation iteration. The customize examples include raising review depth to `thorough`. The default depth is whatever the installed skill ships. This fetch did not open that skill file.

This is the same shape as the factory’s config-over-defaults, with a wider override surface and a more explicit domain split: a game module is a different factory from the default method. The default method is still one agile process, with named roles and a PRD.

### 6. Addy Osmani, agent-skills

- **Who.** Addy Osmani.
- **Date.** `README.md` on `main`, fetched 5 December 2026.
- **URL.** <https://github.com/addyosmani/agent-skills>
- **Why primary.** software-factory installs this set and tells its stage agents to apply it. The README is the author’s statement of what the skills encode.

**What it fixes.** A phase of the lifecycle has a skill and a command: spec, plan, build, test, constraints, review, ship. The skills are written to load when the work looks like that phase.

**What it leaves.** Whether this lifecycle is the project’s. The factory’s installer answers yes unless `skills.autoInstall` is set false.

**Claims.**

- “Skills encode the workflows, quality gates, and best practices that senior engineers use when building software.”
- The diagram is idea, spec, code, test, QA, ship.
- `/build auto` generates the plan and implements every task in one approved pass. The human approves the plan once. The command removes the human between tasks. It still pauses on failures or risky steps. Each task stays test-driven.
- Installing the repository installs 26 skills. Individual skills can be added alone. The factory’s config lists a subset and installs that subset.

Loaded beside Pocock’s skills, one brief carries two methods. The builder agent says to use the ones that fit. Which method wins on a clash is not a check.

### 7. Stripe Minions, already digested

- **Who.** Stripe.
- **Date.** Recorded in `01-harness-definition.md` and `17-unattended-runs.md`. Not re-fetched on 5 December 2026.
- **URL.** <https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2>
- **Why it is here.** It is the shipped precedent for “some nodes are code.” The factory’s `job.mjs` is that idea as an installable file, with the nodes already chosen.

**What it fixes.** Anticipatable steps stay in code so the model is not spending tokens on them. Lint and push are ordinary code. Agent nodes keep latitude inside the box. After the second CI run the branch returns to a person.

**What it leaves.** The blueprint is Stripe’s, for Stripe’s repository, on Stripe’s devbox. The posts do not offer it as a template for an arbitrary stack. The isolation (no production data, no arbitrary egress) is the safety property. A worktree on the user’s machine is a different property.

## Where this sits against the digest

Inference, from the files above and from the rules already chosen in the digest. Not a factory, and not a change to [workflow.md](<../Practical tools/workflow.md>).

The digest’s recommendations become operational when each one is either a check the runtime can fail or a gate that stops the chain. The factory’s gate, caps, and `NEXT:` line are that move for a pipeline of its own. They do not become that move for this digest by being installed next to it. Several of the digest’s choices are the opposite of the defaults.

**Domain.** The digest’s constitution is the invariants, the allowed edges, and the routing posture. Note 20 left the glossary out of §6 on purpose: a sentence does not pin behavior, and the spec’s examples do. The factory’s charter is a list of root files, including `GLOSSARY.md` and `CONSTRAINTS.md`, treated as binding when they exist. It does not say what a missing charter means, and the pipeline still runs. Intake rates worth-building. In the digest that decision is G1, and it is the steward’s. A Laravel translation already refused a second authorization mechanism, a second error shape, and a product route in `routes/api.php`. Those refusals are domain fitness checks. They belong in the gate of a factory built for that application. They are not implied by a `billing/` or `auth/` path glob.

**Tech.** The recipe binds commands: `./init.sh`, `php artisan test`, Pint, `tsc`, Playwright against the booted origin, a domain-boundary test. The factory’s detector will not emit those commands from a Composer project. A tree that also has `package.json` scripts named `test` and `build` gets the JavaScript scripts. The reviewer’s permission to trust the gate record is specified for `node --test` output. A Pest or PHPUnit log falls through to “run what you need.” That is a safe fallback and a tech default: the path the contract writes down is Node’s test runner. The digest’s rule that a sensor’s failure text must say how to comply is the factory’s gate, generalized. The markers the scan knows are a language list. A marker the list omits is a bar the gate cannot see, which the factory’s own README says in another form: the gate is only as good as the project’s checks.

**Workflow.** [workflow.md](<../Practical tools/workflow.md>) has four lines. Product, slice, bug, and ship. The bug line does not re-enter G1. The factory has one line and a type flag: a bug skips design, and docs, chore, and spike skip the spec check. The digest’s rule is that a small change still gets a spec, and the spec stays the contract. Spec Kit’s bundled workflow stops at implement, after two human gates. The digest’s slice line continues through a fresh verifier, lenses, an auditor, G3, and G4. The factory’s QA reviewer reads the acceptance criteria. The gate’s evidence table, by the review contract, only proves that each cited file exists. G3 asks whether a small rule change fails the frozen example. Those are different stops. Decompose files tickets that carry the `factory` label and starts them when their dependencies close. Note 17 already refused a decompose that ships a plan the person has not accepted. The factory does that filing.

**How much AI, and where.** The digest’s placement: a model may research, specify, plan, implement, verify, and review in fresh contexts; the steward blocks at intent, spec, evidence, and the routing posture; the agent does not approve or merge its own change; an agent’s approval is not a person’s. The factory’s placement matches the merge ban while `autoMerge` is false, and the README tells the user to leave it false until the checks earn trust. Opening it is a 20 percent sample (`auditRate` 0.2) plus a forced human on high risk and on the escalate paths. That sample is a read of some pull requests. It is not the digest’s Metrics posture, which leaves the diff unread and still reads the evidence. The factory has no Metrics switch. The builder’s self-review happens in the writing role, before the fresh reviewers. The digest keeps the author and the judge in different sessions and lets only the verifier set `passes`. `maxAutoAnswers` lets the factory accept the spec check’s own recommendations. The digest’s G2 is the steward accepting the guesses. Cherny’s ablation, already in §19, deletes a compensatory instruction when the model changes. `skills.autoInstall: true` puts two packs back at the start of every run. The agents’ fallback text, used when the packs are missing, is the thinner procedure. The default installs the thicker one.

Stripe’s blueprint and GitHub Agentic Workflows, the second already in note 17, place the model differently again. Stripe keeps lint and push in code and returns the branch to a person after the second CI run. Agentic Workflows keep the agent job read-only and apply writes in a later job. The factory’s builder commits inside the worktree, and the script merges. The model does not hold a GitHub token inside the review file. The orchestrator session, on the machine where `gh` is logged in, does. `DESIGN.md` calls the single identity a gap.

A user-built factory, given only the choices this project has already written down, would look like this. Still a description. Not a tree.

- The state machine is the substrate worth keeping from software-factory: one writer of state, a refused out-of-order command, a gate before any reviewer, a cap, a repeated failure escalates, the merge pinned to the commit that was gated. Those pieces do not know Laravel or the domain.
- The stage graph is [workflow.md](<../Practical tools/workflow.md>). Product line once. Slice line per feature. Bug line when accepted behavior is already broken. Ship line for promote. A docs edit is a slice with a spec, or it is an explicit exception the steward has accepted. It is not a skipped spec check copied from a playbook.
- The checks are the recipe’s commands, plus the fitness checks the numbered files already name: domain boundary, one repository binding, one error shape, no product route in `routes/api.php`, a journey that boots. The failure text is the remedy the agent reads. A suppression scan is added for the markers this stack can actually write, in the slice that turns that scan on.
- The charter is `docs/constitution.md`, the current slice spec, and the architecture edges. A glossary is added only by the later pass note 20 described, with a person present. An empty charter does not start the implementer.
- G1 and G2 stay human. The model may draft the intake and the spec. It may not accept them. `maxAutoAnswers` stays 0. The plan-alignment check, a second mechanism for auth, storage, errors, or logs, fails before code. That is the digest’s sensor. The builder’s “should this code exist” ladder is a later, weaker copy of it.
- The verifier is a fresh session and the only role that sets `passes`. Reviewers are read-only. The approver agent is omitted. Merge stays with a forge identity that is not the implementer, which is the recipe’s refusal. `autoMerge` is not a throttle to open later. Read and Metrics stay the constitution’s pair. The factory’s audit-rate sample does not stand in for either.
- Skills are loaded when a stage needs a procedure the model does not already follow, and a model change removes them under §19. They are not installed because a factory config listed two repositories.
- An unattended start stays inside §21: a person, a clock, or a failed check. A collector that files `factory:triage` and waits matches the person-start. A decompose that labels its own tickets `factory` does not. The model job still does not hold the token that writes issues, reviews, or the default branch.

Greenfield’s cost sits on that list. Building those checks and that graph is the factory. Until they exist, the digest and the recipe are the schema without the IDE loaded. That is a true gap. Filling it by copying a pipeline whose defaults already answered the four knobs spends the cost on someone else’s family.

## Conflicts

| Question | What the pages do | What this digest already chose |
| --- | --- | --- |
| Who decides the ticket is worth building? | software-factory: the intake agent. Spec Kit’s bundled workflow: a person, after a generated spec, or the run aborts. | G1 is the steward. Non-goals are part of the acceptance. |
| Who accepts an open question in the spec? | The factory accepts the grill’s recommendations when no item is marked for a person, up to `maxAutoAnswers`. | The steward accepts guesses at G2. An open clarification is not an acceptance. |
| Does a small change get a spec? | Docs, chore, and spike skip the spec check. Spec Kit’s quick path is a different product (Kiro), already in note 05. | A small change still gets a spec. |
| Who sets the pass? | The builder cites a file per criterion. QA judges it. The gate checks that the citation exists. | Only the verifier sets `passes`, in a fresh session, after the journey matches. |
| May the factory merge? | Default no. The setting exists, and the README describes opening it. High risk and some paths still force a person. | The implementer does not merge. An agent’s approval is not a person’s. Opening a self-merge is the choice note 17 rejected. |
| Are the tasks generic? | Pocock: the services are generic, and the tasks carry the user’s design. The install ships the tasks. | The four lines are this project’s tasks. They are a synthesis. They are not a default to overlay. |
| One method for every repository? | Greenfield: one template per product family. BMad: modules, plus an override directory. Spec Kit: an engine, plus a bundled workflow and overlays. software-factory: one pipeline, per-project checks. | One abstract digest, then a constitution, then a stack folder. The Laravel folder is one family. It does not claim to be the next family’s factory. |

## What this note does not install

No `factory/` tree, no `workflow.yml`, no BMad module, no skill install, no `autoMerge` switch, no change to the four lines, no rewrite of §7 or §21. The recipe stays the operational card for one Laravel and React application. The digest stays the reason for a rule. A later pass that builds a runtime would start from the state machine and the empty slots, and would fill the slots from the constitution and the recipe. It would not start from `install.mjs`.

## Also read, not ranked

- The four talks named in the software-factory README. Not watched. The attribution table is the repo’s account of its influences.
- `17-unattended-runs.md` for StrongDM, Factory.ai, GitHub Agentic Workflows, and the November text of Pocock’s skill. StrongDM removes the human read and stores scenarios outside the repository. Factory.ai is a product whose automations have a trigger and an instruction. Neither is a template a user fills from this digest. They stay in note 17.
- `01-harness-definition.md` for Stripe’s blueprint and for Böckeler’s guides and sensors. Guides without a sensor are the failure this note’s “gate” paragraph is about. Her page was not re-fetched.
- `05-outer-workflow.md` for Spec Kit’s constitution, task template, and bug workflow. This note adds the engine and the bundled YAML. It does not reopen the October claims.
- Greenfield and Short, Wiley, 2004, beyond the July 2004 article and the OOPSLA paper.
- BMad’s game-dev module, Test Architect module, and the body of `bmad-build`. Named from the README and the customize page. Not opened.
- Pocock’s slot surveys (`TICKET-TRACKERS.md`, `GIT-HOSTS.md`, `RUNNERS.md`, `OBSERVABILITY-PLATFORMS.md`). The skill points at them. They were not fetched.

## Rejected

- Reading “install it into a project” as a claim that the factory is domain-agnostic or tech-agnostic. The files claim a shared stage graph, two harnesses, and user-supplied checks.
- Treating the bench scorecard as evidence the factory builds good software. The README says it does not measure that.
- Adopting Spec Kit’s bundled `speckit` workflow as the transcription of this digest. The engine can run a different file. The bundled file ends at implement and inherits the task order note 05 already refused.
- A factory with empty checks and an empty charter, offered as the neutral starting point. `detectChecks` and the playbook defaults fill that emptiness. An empty slot is neutral. A default is a decision.
- Copying Greenfield’s Standish figures, or his prediction of an order-of-magnitude demand gap, into a capacity argument for agent factories.
- Implementing any of the runtime described under “Where this sits against the digest.”
