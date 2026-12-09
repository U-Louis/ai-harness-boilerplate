<div align="center">

# ai-harness-boilerplate

*Foundationals for an AI harness. A research on the state of the art, transcribed into leverageable skills.*

</div>

---

## What you get

A decision list, not a package. Nothing to install.

- Where a human stays in the loop
- How to keep an agent from "fixing" a test so the bug survives
- Two skills: [new-harness](.cursor/skills/new-harness/SKILL.md) for a project with no harness yet, and [existing-harness](.cursor/skills/existing-harness/SKILL.md) to suggest one improvement at a time

The shared prompt is **[build-harness-prompt.md](<Abstract boilerplate/Practical tools/Skills/build-harness-prompt.md>)**. The map is **[build-harness-map.md](<Abstract boilerplate/Practical tools/Skills/build-harness-map.md>)**. The notes below are the assumptions those tools start from.

---

## Abstract boilerplate

### A harness is an empty bag that cannot stand upright

The first assumption is that a harness cannot be effective unless it knows what it is supposed to harness: a domain, with its specifications and use cases; an implementation, with its technologies, constraints, and physical and financial limits; and, finally, a confrontation with real developers, real data, and ultimately real users. An empty bag cannot stand upright. Starting from that, what can we still find that remains relevant to any project? How can we determine the outlines of this bag? This folder is an attempt to bring together the state of the art on that question.

---

### The main variable is the human

The second assumption is that the paradigm has shifted. We moved from a human workflow into which we injected more or less AI, to an AI workflow into which we inject more or less of the human. So, first: how much of the human do we want to inject? And then: where do we want it?

For this folder, we will pick a side. Let us treat AI-written code as a new step of abstraction, comparable to the move from assembly to higher-level programming languages *(Uncle Bob's take)*. In that case, we developers — *code writers? engineers?* — are left with guiding the AI and making sure it does the job well.

That is it.

Well, actually, that is still a lot, right? The main variable is the human.

Choosing where to put the human is very important. For example: should our code lean toward low cyclomatic complexity, so an AI can read it easily, or toward low cognitive complexity, so a human can? Both are valid choices. If we decide there will be no more human review, the answer is low cyclomatic complexity. But since both will work, why not ask the AI to write code a human can read effortlessly, just in case? *Old habits die hard.* So, in this abstract boilerplate, we will leave room for these choices whenever we can. There are so many choices to make, even before stepping a single foot in the actual project.

---

### Harness is code

The third assumption is that LLMs have come to a point where they are capable of doing without a harness, or that it will do better without it. Ok, then this boilerplate would come more as a decision making process than actual guidelines for efficiency. Plus, maybe when not using the best models *(why? money.)*, this boilerplate might still find itself relevant. Still, we have to be aware that some prompts will be counter effective, that therefore, they need, by design, maintenance. So let's treat the harness like any other organic code : it needs to be thought, debated, structured, reviewed, rewritten, etc. Harness is code.

---

### It drifts unless you constrain it

Say we do not read the code anymore. We used to have automated tests to prevent drifts in the app's behavior. Now, if the AI is also in charge of writing the tests ? The code drifts, the test breaks, best case scenario : it fixes the code, worst case : it fixes the test and extends the drift to it.

*All green, silently broken.*

And no, asking the agent for TDD is not enough to prevent that, especially when using correction loops. It drifts unless you constrain it. I do not have the solution yet. Constraint more ? Build very thorough acceptance specs ? Human review on functional tests ? Rely on Q&A ?

---

### On - oh boy... - security : a serious leap of faith

We used to put serious work into security. What AI is asking from us now, or is us asking it, is some kind of leap of faith. When it comes to securing the app it is indeed scarier than for the usual domain feature or refactor topics and such. So the ideas are : integrate the security first prerogative into the harness. Fingers crossed. And then, use ai to perform analysis and pentests. Again, fingers crossed. I guess, this is business as usual but with a super-tool, so... to say so, putting some serious work into the leap of faith. A serious leap of faith. What would be the alternatives ? When it comes to security, the first rule is to let professionals handle it, which I'm not, and neither is my AI, so... I'll leave this one to you.

---

## Practical tools

The shared basis is **[build-harness-prompt.md](<Abstract boilerplate/Practical tools/Skills/build-harness-prompt.md>)**.

The picture of that basis is **[build-harness-map.md](<Abstract boilerplate/Practical tools/Skills/build-harness-map.md>)**.

**[workflow.md](<Abstract boilerplate/Practical tools/workflow.md>)** draws the digest as four sets of skills: **product**, **slice**, **bug**, and **ship**. It adds no rule.

| **New project** | **Improve an existing project** |
| --- | --- |
| [new-harness](.cursor/skills/new-harness/SKILL.md) asks the open choices for a product that has no harness yet. | [existing-harness](.cursor/skills/existing-harness/SKILL.md) reads the repository and suggests one improvement at a time. |
