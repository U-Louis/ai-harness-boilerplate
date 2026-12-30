# A record a person can still read

## The answer

The agent does not use every document, and its documentation is not a settled problem that humans can now skip. Three published limits say what an agent is given. A person is a different reader, and the page or the picture that reader gets is chosen by a question, not by what a model can narrate.

**What an agent is given.** Claude Code’s best-practices page says to write down only what the model cannot find by reading the repository, or what it would otherwise rediscover at the start of every session. The test is two questions: could it find this by reading the code, and would it actually look? When both answers are yes, the page says to leave it out. `/init` generates a starting file from the codebase, and the same page says the work from there is mostly removing lines. Codex reads `AGENTS.md` files and then stops. It skips empty files, ignores a filename that is not on its discovery list, and stops adding files once the combined size reaches `project_doc_max_bytes`, 32 KiB by default. Gloaguen et al.’s abstract, fetched 7 December 2026, says that context files do not generally improve task success, that they raise inference cost by over 20% on average, that this holds for generated files and for developer-written files, that agents follow the instructions, and that repository overviews are not helpful. The remainder they call useful is a non-standard practice. That remainder is the short map this digest already keeps. This note does not lengthen it.

The February reading in the digest is a finer cut: generated files lowered resolution, and developer-written files beat generated files. This note does not relitigate those figures. The sentence both readings support is that an overview of the repository is not what helps the agent, and a generated overview is the worse file.

**What a person still needs.** The agents.md site keeps `README.md` for humans (a quick start, what the project is, how to contribute) and `AGENTS.md` for the extra context that would clutter that file. Diátaxis separates four needs, and its reference page says that generated reference is not all the documentation required. Some reference, such as an API description, can be generated from the software it describes, and that generation is how the page stays the same as the code. Explanation is the place for why, for a decision, and for an alternative, and the page says a why question is what keeps that writing bounded. Nygard, 15 November 2011, writes the reason an architectural decision was taken because the code does not carry it. Without that reason a later person accepts the decision blindly or reverses it blindly. He says large documents are never kept up to date, and that nobody reads them. One decision, short, written as a conversation with a future developer.

A picture is for a relation a person will not recover by opening every file. The C4 site says the levels tell different stories to different audiences, that a team does not draw all four, and that the system context and the container diagrams are enough for most teams. The code diagram is the level a person can skip, because the code is that picture. Simon Brown’s published interview says a picture drawn from a large codebase shows too much, because it shows the code, and that the same codebase usually lacks the metadata for who uses the system. A hundred running copies are one box, with the variation recorded somewhere else. Structurizr’s component finder says a class diagram is the code level, and that grouping those classes into components takes rules written from knowledge of that codebase. A generic extraction does not know the grouping. The interview’s other option, updating the picture when the change lands, is the one he calls the more effective of the two.

**How to choose what to build.** A page or a picture exists when someone can name the question, the reader, and whether the answer is already in the tree.

| The answer is | Build | Leave out |
| --- | --- | --- |
| In the code, and a session would look | Nothing in the always-loaded file | A tour, an overview, a generated encyclopedia |
| A fact the machinery states, and a person looks it up | A page generated from that machinery, by a command they named | A model essay about the same code |
| A relation, at an altitude they named | A picture. Each box cites a file. Grouping rules are theirs | A class diagram. A gallery of every module. A box with no citation |
| Why, or an alternative rejected | One short record, written by a person when the decision is made | A second corpus, generated later, of decisions the log already holds |
| A question a person asked a second time | That one page | A question nobody asked |

Diátaxis asks which need the reader is in: doing or understanding, studying or working. A tutorial, a how-to, a reference page, and an explanation answer different arrivals. Mixing them is how a generated page becomes a novel.

A plan the agent restarts from is already the execution plan. It is the slice’s restart file. It is not redrawn as a map of the product. The four lines in the workflow file are the harness picture. A second plan is a second copy.

The agent may draft a named picture from an extract, or a named page from the boot command and the accepted intent. It does not add a page, a diagram, or a tour. A person accepts the list, the altitude, and the grouping. A picture with no citation cannot be checked. Until they name the command, the sensor is absent, and a stale picture is a guide that can lie.

This note does not add a workflow line. A slice still goes spec, plan, implement, verify, evidence, merge. The decision log, the short map, and the specs stay, because those are already rules.

## What the pages keep apart

| | What it is | What it is not |
| --- | --- | --- |
| Agent instructions | A short map, plus a fact the model cannot see or would rediscover every session. Instructions are followed. Overviews are not what helps. | Every document in the tree, loaded every time. A generated repository overview. |
| Human README | What the product is, how to boot, where the decisions live. The agents.md site assigns this file to humans. | The constitution pasted into a second file. A generated tour of the modules. |
| Reference | A lookup, generated from the machinery it describes, so the page and the code are the same text. Consulted, not read through. | All the documentation. A model’s prose about the code. |
| Explanation | Why, the alternative, the constraint. One why question, written when the decision is made. | A wiki. A restatement of the files. |
| Picture | One question, one altitude, each box citing a file. Context and container are the levels the C4 site says suffice for most teams. | A class diagram. Four mandatory levels. A box the extract did not find. |
| Plan | The execution plan the next session restarts from, already in the digest. | A human map of the product, generated beside it. |

A session that narrates the tree is not writing documentation. It is duplicating files the agent can open and a person will not maintain.

## Ranked sources

Ranked by how directly the page says what to leave out, and by whether a later check can tell that a generated page has left the tree.

### 1. Anthropic, Claude Code best practices

- **Who.** Anthropic, Claude Code documentation. Living pages.
- **Date.** Fetched 7 December 2026.
- **URL.** <https://code.claude.com/docs/en/best-practices> and <https://code.claude.com/docs/en/memory>
- **Why primary.** The product documents what to write down for the agent and what to delete.

**What it fixes.** The best-practices page says the model already finds the layout, the conventions, and the test framework by reading the code. Write down a decision made in a meeting, a deploy that lives in someone’s head, an environment variable the tests need, and a fact that is in the repo but costs a fresh search every session. The two-question test drops the rest. `/init` drafts a file. The work after that is deletion. The memory page’s size target is under 200 lines per `CLAUDE.md`, because a longer file consumes context and reduces adherence. A multi-step procedure moves to a skill or a path-scoped rule. Imports do not reduce the cost, because an imported file loads with the file that imports it. The same pages say a line in the file is not a guarantee. A check that must always run is a hook or CI.

**What it leaves.** The 200-line target is their target. This note does not copy it into a field. The constitution already has an `AGENTS.md` line budget the product names, or leaves unset. `/doctor` and `/doctor prompt-audit` are Claude Code commands. They are not installed here. Auto memory, the first 200 lines or 25 KB of `MEMORY.md`, is a per-user learning file. It is not the repository’s record, and this note does not adopt it.

### 2. Gloaguen et al., context files

- **Who.** The arXiv abstract of 2602.11988.
- **Date.** The digest’s February 2026 reading is in §6. This note uses the abstract fetched 7 December 2026.
- **URL.** <https://arxiv.org/abs/2602.11988>
- **Why primary.** It is the controlled comparison of generated context files, developer-written context files, and no file.

**What it fixes.** The abstract says context files do not generally improve task success and raise inference cost by over 20% on average, for the models and agents they tried, and for both generated and developer-written files. Agents follow the instructions. Repository overviews are not helpful. The useful case they name is a non-standard coding practice, and they say an attempt to improve performance should be measured before it is kept.

**What it leaves.** The paper measures issue-solving on Python repositories. It does not measure a design review, a decision record, or a picture a person reads. The digest’s February figures stay in §6. This note does not replace them, and it does not install a cost percentage as a gate.

### 3. AGENTS.md

- **Who.** The format site, stewarded by the Agentic AI Foundation under the Linux Foundation.
- **Date.** Fetched 7 December 2026.
- **URL.** <https://agents.md/>
- **Why primary.** The format’s own page draws the line between the human file and the agent file.

**What it fixes.** `README.md` is for humans: quick starts, what the project is, contribution guidelines. `AGENTS.md` holds the extra context that would clutter that README: build steps, tests, conventions. There are no required fields and no required length. In a nested tree the closest file to the edited file wins, and a user prompt overrides the file. The site states use in over 60,000 open-source projects. That figure is the site’s claim. This note did not count the projects.

**What it leaves.** The page also invites a project overview, style, security notes, and “anything you’d tell a new teammate.” That list is wider than Claude’s two-question test and wider than Gloaguen’s remainder. This note keeps the audience split and does not adopt the wider list. The page says an agent will try to run the test commands it finds. A command in prose is still a guide until a check runs it outside the agent’s edit.

### 4. Diátaxis

- **Who.** Daniele Procida, diataxis.fr.
- **Date.** Fetched 7 December 2026. The pages do not print a publication date.
- **URL.** <https://diataxis.fr/>, <https://diataxis.fr/compass/>, <https://diataxis.fr/reference/>, <https://diataxis.fr/explanation/>
- **Why primary.** It is the published way to decide which document a reader needs, and which documents generation cannot replace.

**What it fixes.** Four needs: a tutorial (learning a path), a how-to (doing a task), a reference (looking up a fact), an explanation (understanding why). The compass is two questions, action or understanding, study or work. Reference describes the machinery and only describes it. One consults it. The reference page says too many projects treat generated reference as all the documentation required, and that generating an API page from the software is how that page stays accurate. Explanation is where a decision, a constraint, and an alternative are discussed, and a why question is what bounds it. Without that question the page has no edge.

**What it leaves.** Diátaxis is a way of arranging documents. It is not a generator, a renderer, or a gate. It does not say a product needs all four forms. A form nobody’s question asks for is the page this note does not create.

### 5. Michael Nygard, documenting architecture decisions

- **Who.** Michael Nygard, Cognitect.
- **Date.** 15 November 2011.
- **URL.** <https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions>
- **Why primary.** It is the page that says why the code is not the record, and why a large document fails.

**What it fixes.** The failure is a decision with no recorded motive. A later person accepts it blindly or changes it blindly. The record is one architecturally significant decision: context, the decision, status, consequences, including the consequences that are not benefits. A reversed decision is marked superseded and kept. The document is one or two pages, written as a conversation with a future developer. Large documents, he writes, are never kept up to date, and nobody reads them.

**What it leaves.** The one-or-two-page length is his. This note does not install it. His path `doc/arch/adr-NNN.md` is his layout. The digest already stores why, and the alternative rejected, in the decision log. This note does not add a second directory. The post is from 2011. The failure it names is the one OpenAI later hit with a single giant instruction file.

### 6. Simon Brown, the C4 model, and the component finder

- **Who.** Simon Brown. The C4 site is his. The component-finder page is Structurizr’s documentation of his tool. The interview is the CaSE podcast transcript.
- **Date.** The diagrams page and the component-finder page were fetched 7 December 2026 and do not print a publication date. The transcript was fetched the same day. The transcript page does not print a publication date.
- **URL.** <https://c4model.com/diagrams>, <https://docs.structurizr.com/java/component/introduction>, <https://www.case-podcast.org/39-simon-brown-on-software-architecture/transcript>
- **Why primary.** These are his pages on which pictures to draw, and on what generation from code can and cannot see.

**What it fixes.** A picture has an audience. Most teams, the diagrams page says, are served by the system context and the container diagrams. All four levels are not required. The model is independent of notation and of tooling. The interview says generation from code has two failure directions: the low picture shows too much, because it shows the code, and the high picture cannot see users and neighboring systems, because that metadata is usually absent. Many running copies are one box. The component finder shows the step between: a reverse-engineered class diagram is the code level, and a component diagram exists only after someone who knows the codebase writes the grouping rules. The page says a generic set of rules cannot be applied blindly. The interview’s reliable option is to update the picture as part of the change.

**What it leaves.** The component finder is a Java tool, demonstrated on Spring PetClinic. This note does not install it, and it does not install Mermaid, Structurizr, PlantUML, or D2. The transcript’s “million lines” is his illustration. It is not a threshold. A citation on each box is this note’s check. Brown’s pages do not name that command. Until the product names it, the sensor is absent.

### 7. Jeremy Howard, llms.txt

- **Who.** Jeremy Howard. The page is v2.1 of the proposal. The original date on the page is 3 September 2024. The page says v2.1 incorporates two years of adoption.
- **Date.** Fetched 7 December 2026.
- **URL.** <https://llmstxt.org/>
- **Why primary.** It is the published website convention for a small map with the detail behind links, and it says why the whole site is the wrong input.

**What it fixes.** Pages are built for people. An agent is served by a short file: a title, a short summary, and links to markdown, fetched when needed. The file stays small enough for the context. A sitemap is the counter-example he gives, because the aggregate is too large and includes pages the agent does not need. The H1 is the only required section.

**What it leaves.** This is a file for a website, not a repository instruction file. A product repository already has the short map. Requiring `llms.txt`, or loading an `llms-full.txt` dump into every session, is the encyclopedia the digest already refused. Documentation platforms that emit the file automatically are named on the page. None of them is installed here.

### 8. OpenAI Codex, how much of the instruction file is read

- **Who.** OpenAI, Codex documentation. Living page.
- **Date.** Fetched 7 December 2026.
- **URL.** <https://learn.chatgpt.com/docs/agent-configuration/agents-md>
- **Why primary.** The product documents that it does not read every instruction file.

**What it fixes.** Codex concatenates `AGENTS.md` from the repository root down to the working directory, closest file last. It stops when the combined size reaches 32 KiB by default. A filename such as `TEAM_GUIDE.md` is ignored unless it is listed in `project_doc_fallback_filenames`. The page’s remedy for truncation is to raise the limit or to split files. This note uses the page as evidence that “the agent reads the docs” is false inside one vendor. It does not adopt the remedy as a setting.

**What it leaves.** 32 KiB is their default. A GitHub issue on the Codex repository, read as a secondary report and not as the manual, says the budget is cumulative and that a large root file can drop a nested file. This note does not depend on that issue for the rule. The default is not a line budget. The constitution’s line budget stays the one the product names.

## Where this sits against the digest

The digest already refuses a giant always-loaded file, a generated encyclopedia, and an overview the agent does not need. Progressive disclosure stays: a short map, and a deep file read when the slice needs it. This note does not add a pointer for its own sake, and it does not paste a human page into `AGENTS.md`.

The decision log already stores why and the alternative rejected. Nygard’s record is that log. A generated set of decision files beside it is a second writer on the same fact.

`architecture.md` already stores allowed dependency edges. A picture of those edges is a rendering of that file. It becomes a second architecture when a box appears that the file does not name. The author of the picture does not accept it as the architecture, for the same reason the author does not set `passes`.

OpenAI’s tree, recorded in `Sources/04-artifacts.md`, keeps one generated reference, `docs/generated/db-schema.md`, beside the docs a person maintains. That is the shape of a page generated from the machinery. It is not a license to generate the rest of the tree.

The gardener already scans for a document that disagrees with the code. A picture whose boxes cite files can be that scan, once a command exists. A picture with no citation cannot fail the scan, so it stays a guide.

Evidence stays a frozen example. A diagram that looks like the system is not that example. A metrics posture, where a person does not read the diff, is the reader most in need of one picture. The picture does not replace the play-test or the evidence record.

“Read everything first” is a compensation the evolvability rule deletes when the model changes. This note is the same refusal, applied to generated prose.

A glossary does not pin behavior. A picture does not either. Accepted examples do.

## What the grill asks

One decision.

Topic 21 asks the dial. The digest stance, the looser end, and the stricter end are written there. `human-docs` is the list of questions they named. Each kept item has the question, the reader’s need, the form (`picture` or `page`), and whether the answer is derived from the tree or written as a decision. While the list is unset, no picture and no generated page is required. The short map, the constitution, the specs, and the decision log stay.

A generator command, a renderer, and a citation check stay unset until they name them. A line budget stays the `AGENTS.md` field they already have. Claude’s 200 lines and Codex’s 32 KiB are not copied into it.

## What this note does not install

No Mermaid, no D2, no Structurizr, no PlantUML, no docs site, no `llms.txt`, no ADR tool, no four mandatory diagrams. No 200-line gate and no 32 KiB gate. No second decision log. No workflow line. No claim that a picture whose boxes cite real files has grouped them the way the team means. A folder is not a component until they say so.

## Also read, not ranked

- The AGENTS.md v1.1 proposal, <https://github.com/agentsmd/agents.md/issues/135>. It discusses frontmatter, a short description used to decide whether to load a file, and a reading in which the README is a fallback for the agent rather than a file for humans. A proposal. Not the page at agents.md. Not a rule.
- John Hodge, “Should documents have a separate section for AI agents?”, fetched in search on 7 December 2026. The audience split matches the agents.md site. A success-rate figure in that post is his reading of a later PDF. The figure is not used.
- Vendor pages that generate C4 or Mermaid from a repository and ask for a citation on each edge. The citation discipline is Brown’s problem, stated here without their commands. Their products are not installed.
- A Vercel academy page on `llms.txt` fetch rates. A course. Not a measurement this note adopts.

## Rejected

- Treating agent documentation as settled because the agent can open every file. Codex stops at a byte budget and ignores files off its list. Claude’s page says to leave out what the model can see. Gloaguen’s abstract says an overview does not help.
- A generated tour, wiki, or class diagram. Nygard’s large document, and Brown’s picture of the code at the wrong altitude.
- A picture with no question, no altitude, and no citation. It cannot be checked, and it can invent a box.
- The author of a picture accepting it as the architecture.
- Pasting the human pages into the always-loaded file. The map points. The constitution stays where it is.
- A second plan beside the execution plan, drawn so a person can see the slice. The workflow lines are already that picture for the harness.
- Requiring every Diátaxis form, or all four C4 levels, because the frameworks have them. A form nobody asked for is the page that rots.
