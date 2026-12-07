# A design the agent is allowed to use

## The answer

A model draws a generic interface when the visual decisions were never written in a form a later session can obey. The tools that improved this in 2026 do not make the model a designer. They give it a system a person has already published, and a way to check the result against that system.

Four layers, and they fail in order. Tokens without components still let the model redraw every button. Components without a line the agent will actually open still sit unused in `node_modules`. A rule with no command is a guide. A screenshot with no accepted baseline cannot say the screen moved.

1. **Tokens.** `DESIGN.md`, Google Labs, open-sourced 21 April 2026. The spec is alpha. A file is prose plus YAML. The tokens are the normative values. The prose says what each token is for. The spec converts colors to sRGB so contrast can be checked, and it points the components section at real source with an `@` reference. A token file is not a component library.
2. **Components.** Two ways to bring in a system that already exists, including one from another project. A versioned package: the other project publishes the components, and this product depends on a version. A registry: shadcn’s CLI distributes components, hooks, pages, config, and rules into the consuming project, and the MCP server can search and install from a private registry named in `components.json`. A package moves when the dependency is upgraded. A registry install is a copy, and the copy does not move when the source moves.
3. **Rules the agent reads.** One line in this product’s `AGENTS.md` pointing at the installed system. A skill that names which component does which job. An MCP server is a second channel. Storybook’s own page says skills are the default, and the MCP server is up only while Storybook is running. A document the agent is not pointed at stays unread.
4. **A check before anyone looks.** Claude Design extracts a system from a repo, a file, or a deck, and a person publishes it. On a team plan an owner can reserve who publishes and who sets the default. Figma’s MCP server gives the agent variables, components, and layout, and names Code Connect as the way generated code reuses the actual components. A raw color, a primitive imported from outside the named system, and a screenshot of a named state that differs from the accepted baseline are the sensors. The command is theirs to name. Until they name it, the sensor is absent. Accepting a new baseline is a person.

What the agent may do is draft. It may extract a candidate system from a codebase, a design file, or a live page. It may compose a screen from components that already have names. It may install from the registry the product named. It may run the check and fix what the check reports.

What a person accepts is the system, including one that comes from another project. Publishing it. A new component, a new token, or a new color. A new visual baseline. Whether a prototype is the product. Taste stays there. The model is the wrong place for the first drawing, and an adequate place for staying inside a drawing that exists.

Stitch, Figma Make, v0, and Lovable produce a first picture or a runnable prototype. With no system attached, those pictures share a family resemblance. The output is a candidate until a person publishes it. It is not the system.

## What the pages keep apart

| | What it is | What it is not |
| --- | --- | --- |
| System | A named set of tokens and components a person has published. Own repo, a pinned package from another project, or a registry they named. | A fresh palette the session invented. “Make it look good.” |
| Tokens | The normative values. `DESIGN.md`: YAML, with prose for intent. The spec says the tokens win when the prose and the values disagree. | A mood board. A component. |
| Components | The Button the product already ships, imported. A package carries the version. A registry copies the files in. | A second button written because the prompt asked for a button. |
| Rules | One line in the product’s `AGENTS.md`, plus a skill, pointed at the installed version. | A wiki, or an MCP server nobody was told to call. |
| Check | A command that fails a raw value, an import from outside the system, or a named screen whose pixels differ from the accepted baseline. | The agent grading its own taste. A green lint does not mean the screen is the right screen. |
| Prototype | A candidate, from Claude Design, Stitch, Figma Make, v0, or Lovable. Handing it to the coding agent is a later step. | The design system, until a person publishes it. |

A session with no named system is not using a design. It is designing.

## Ranked sources

Ranked by how directly the page says a person publishes the system before a session draws, and by whether a later check can tell that the session left it.

### 1. Google Labs, `DESIGN.md`

- **Who.** Cassia Xu, Google Labs, for the announcement. The spec is the `google-labs-code/design.md` repository.
- **Date.** Announcement 21 April 2026. The spec’s `version` field is `alpha`.
- **URL.** <https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-design-md/> and <https://github.com/google-labs-code/design.md/blob/main/docs/spec.md>
- **Why primary.** Google Labs wrote the format and open-sourced the draft so agents outside Stitch could read it.

**What it fixes.** One file carries the visual identity across sessions and across tools. Prose may use a descriptive color name. The token is the normative value. Tokens cover colors, typography, spacing, radius, motion, and a components map. A `{path.to.token}` reference points at another value in the same file. The components section may point at HTML or JSX with an `@` reference, so the token file can name the source instead of restyling a button in prose. Colors are converted to sRGB for WCAG contrast checking. The announcement says an agent can then validate a choice against WCAG rules instead of guessing what a color is for. An omitted section can be declared, with a reason, so a missing section is a decision rather than an oversight.

**What it leaves.** The components block in the spec is a map of style tokens (background, text, radius, padding), and the spec says that block is still evolving. It is not the component’s props and it is not the import. The announcement does not name the lint command. A command string from a third-party docs site was not taken as Google’s. While the product has not named the command, the contrast sensor is absent. The format is alpha.

**Claims, from the spec and the announcement.**

- The file is plain text so a person and an agent can both read it, and so it can move from project to project.
- Tokens are normative. Prose is context for how to apply them.
- The token shape is inspired by the Design Tokens JSON spec. That JSON spec was not fetched.
- Unknown section headings are preserved. A flat token and a grouped token that would flatten to the same CSS variable are an error.
- Do’s and Don’ts are prose guardrails. The WCAG AA line in the spec’s example (4.5:1 for normal text) is an example of such a guardrail. It is not, by itself, a gate this note installs.

### 2. Anthropic, Claude Design

- **Who.** Anthropic Labs, for the product announcement. The help center, for how a design system is set up.
- **Date.** Announcement 17 April 2026. Help center article 30 October 2026.
- **URL.** <https://www.anthropic.com/news/claude-design-anthropic-labs> and <https://support.claude.com/en/articles/14604397-set-up-your-design-system-in-claude-design>
- **Why primary.** Anthropic ships the product. The help center is the setup contract.

**What it fixes.** The person who owns the brand sets the system up once. Source material is a codebase, a deck or a document, or brand assets. From a chat, Claude builds a system from connected apps, uploads, and Figma files, which the help center says fits fonts, colors, and guidelines. From Claude Code, `/design-sync` reads tokens and components when the system already exists as React components. Claude generates a palette, type, components, and layout patterns. The person reviews it by making a test project. Publishing is a toggle. After that, new projects in the organization use the published system. On Enterprise, design systems stay off until an owner turns them on, and an admin can reserve publishing, the organization default, and deletion. The announcement says that, once access is given, Claude applies the team’s system to every project. Teams may keep more than one system.

**What it leaves.** The help center’s own test of a system is three prompts: a landing page, a dashboard, a one-pager. That is a person’s eye, not a failing command. The announcement’s exports are a URL, a folder, Canva, PDF, PPTX, or HTML, plus a handoff bundle for Claude Code. A bundle is not a merge. A design system moved across from the standalone product can be deleted under an artifact retention policy if nobody opens the system itself. Opening a design that uses it does not count. The standalone site’s closing date is on the get-started article, which was not fetched in full. The sentence that Claude checks its own output against the system and corrects it before you see it is on the product page and the get-started article. Those two pages were read as extracts, not fetched in full, so the sentence is not used as a gate.

**Claims, from the announcement and the setup article.**

- Extraction is a draft. Publishing is a person, or an admin who has reserved that right.
- One source is enough to start. More sources give the extraction more to copy. A finished page tells it more than a palette alone, which is the help center’s tip, not a requirement.
- `/design-sync` is the path when the system already lives as React components. What the mirror contains, that it is a snapshot rather than a live link, and that Storybook stories can grade it, is a practitioner article (Nitay Neeman, 28 September 2026). That article is not Anthropic’s spec. It is listed below and not used as a rule.
- Live component previews in the design-system editor cannot be reached with Tab. The component’s name and notes can be read. The system’s own editor has an accessibility gap the help center states.

### 3. Figma, MCP server

- **Who.** Figma, developer docs.
- **URL.** <https://developers.figma.com/docs/figma-mcp-server/>
- **Why primary.** Figma documents the server an agent calls.

**What it fixes.** The agent can pull variables, components, and layout from a file, generate code from a selected frame, and write native frames, components, variables, and auto layout back to the canvas. Code Connect is the named way to keep generated code consistent by reusing the actual components. Skills package a workflow (which tool, in which order). The page says skills do not add a capability the server does not already have. Cursor is listed as a client for the remote server, including write-to-canvas. The remote endpoint is `https://mcp.figma.com/mcp`.

**What it leaves.** Writing to the canvas outside drafts needs the remote server and a Full seat. The page does not say what Code Connect puts in the prompt. A help-center article describes import statements, snippets, and per-component instructions. That article was not fetched in full, so those fields are not claimed here. Without a mapping, the server still has the frame. The intro does not say the agent then guesses. That guess is the failure a mapping exists to close, and it is not a sentence from this page.

### 4. shadcn, registry and MCP

- **Who.** shadcn/ui docs.
- **URL.** <https://ui.shadcn.com/docs/registry> and <https://ui.shadcn.com/docs/mcp>
- **Why primary.** The project documents how a registry is distributed and how an agent installs from it.

**What it fixes.** A registry distributes components, hooks, pages, config, rules, and other files to any project. The docs say it is not limited to React. The MCP server lets an agent list, search, and install from registries named in the project’s `components.json`, including a private registry with a bearer token and a namespace such as `@acme`. The example prompts are “add the button” and “build a landing page using components from the acme registry.” That is install, not redraw. A system that lives in another project can be that registry, if that project publishes one.

**What it leaves.** An install copies files into this repo. The docs page fetched here does not say the copy follows the source afterwards. A later edit there and a later edit here are two copies. A `registry:base` item that installs a whole system in one command is described in a 14 August 2026 write-up. That write-up is not the docs page. It is not used as a feature this note requires. The docs also do not say the agent’s older training data will call a renamed prop. A skill that names the current API is the compensation, and topic 16 already dates a compensation to the model and deletes it when the model changes.

### 5. Storybook, MCP server

- **Who.** Storybook docs.
- **Status.** The page says the AI capabilities are in preview and the API may change.
- **URL.** <https://storybook.js.org/docs/ai/mcp/overview>
- **Why primary.** Storybook documents how an agent reads the components the repo already renders.

**What it fixes.** The server gives the agent the same capabilities as the skills, through tools. `docs-list` and `docs-show` look up documented components and props, once a components manifest exists. `test-run` runs story tests and, when that addon is set up, accessibility checks, then tells the agent to interpret the results and resolve what failed. The page’s stated aim is that generated UI reuses existing components and follows the documented guidelines.

**What it leaves.** The page recommends skills for most setups. MCP is the path when the agent should call tools instead of the CLI. The server runs inside the Storybook dev server. Storybook down means the tools are down. The agent still has to run shell commands. The page does not say a cold agent will call the tools unprompted. A blog that puts “never invent a prop, check the tool first” into `AGENTS.md` is that blog’s sentence. It is not on this page.

## Where this sits against the digest

The digest already refuses a session that adds a design system, auth, and a queue in one commit, in the worked failure of doing too much at once. That sentence is about batching. It does not say where a visual decision comes from.

Evidence in the digest is a frozen example that still holds, and a small rule change that fails it. A screenshot of a named state can be that example. A screenshot with no named state, and no baseline a person accepted, is not. The author does not accept their own pixels, for the same reason the author does not set `passes`.

Instructions in the digest are a short map. The constitution is not pasted into the always-loaded file. The design system’s rules belong in the package or the registry, at the version installed. The map points at them in one line. Pasting the palette into `AGENTS.md` is the compensation topic 16 already deletes when the model changes.

A new dependency is already ask-first. Installing the design system is that decision, once. A later slice that imports from it is inside the decision. A later slice that adds a component the system did not have is a new dependency of a different kind, and it waits.

This note does not add a workflow line. A UI slice still goes spec, plan, implement, verify, evidence, merge. The visual bar is a field on evidence. While the system is unset, that bar has nothing to measure, and the suggestion says so.

## What the grill asks

One decision, in two places.

In cluster C the person names the system, the way they name the framework. This repo, a pinned package from another project, or a registry they name. Unknown stays `unset`. A detector’s guess is not a choice. While it is unset, a UI slice has no visual bar: the check reports and does not block.

Topic 19 asks the dial. The digest stance, the looser end, and the stricter end are written there. A package version, a registry URL, and the sensor command stay `unset` until they name them. Naming `DESIGN.md` does not by itself name the lint command.

## What this note does not install

No default kit. No shadcn, no Radix, no Tailwind, no Figma seat, no Claude Design plan, no Storybook. No claim that a generated screen which uses the right components is the right screen. No rewrite of evidence, of instructions, or of the new-dependency rule. No sensor command invented here. A message that only says a violation was detected leaves that sensor absent.

## Also read, not ranked

- Claude’s get-started article and the product page, 30 October 2026, read as extracts. They add the sentence that Claude checks output against the system and corrects it before showing it, and that `/design-sync` is also the way back from a design into the codebase. Not fetched in full. Not a gate.
- Nitay Neeman, “How to Sync a Design System with Claude Design,” 28 September 2026. The mirror is a compiled bundle plus types, a usage guide, and a README of rules. It is a snapshot. Storybook stories can be the reference screenshots. Useful mechanism. Not Anthropic’s spec.
- A 14 August 2026 write-up of shadcn registries, including a `registry:base` item and a skill that bans a raw `<button>` and an arbitrary spacing value. The ban is the right shape for a sensor. The write-up is not shadcn’s docs.
- Subvisual, on shipping `AGENTS.md` inside the npm tarball, and Correct by Design, on a package whose rules travel with the version. Correct by Design reports that eight cold runs opened source or types and none opened the docs unprompted. Their trial. Not replicated here. The one-line pointer in the product’s `AGENTS.md` is why that result matters.
- Figma’s best-practices help page, read as an extract. It says that without Code Connect the agent has to guess the component, and that variables should carry spacing, color, radius, and type. Not fetched in full.
- Vendor comparisons (Mowgli, Taskade, a one-brief scoreboard from 19 October 2026). They sort tools by the artifact each one emits. The scores are one brief, scored once. They are not a ranking this note adopts.

## Rejected

- Letting the session design because the product has no system yet. Extraction can draft the first system. Publishing it is still a person. Until then the visual bar is unset.
- Treating a prototype tool’s output as the design system. Claude Design, Stitch, Figma Make, v0, and Lovable are candidates. A person publishes.
- Pasting the palette and the component list into the always-loaded file. The installed package or the registry is the copy. The map points at it.
- A screenshot baseline the author updates because the new pixels look better to them. The baseline moves when a person who did not draw the screen accepts it.
- Installing a public kit the product did not name, because the agent knows that kit. That is a system they did not choose.
- A leaked copy of Claude Code’s sync script, used as if it were the docs. The help center is the source.
