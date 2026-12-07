# How a domain language is kept

Source dossier. Research date: 30 November 2026. The agent question — what these artifacts change in the efficiency, robustness, and correctness of a coding agent — was set against the sources on 4 December 2026, in [Perspective](#perspective-efficiency-robustness-correctness). Read against [§6](<../Digest/Abstract-boilerplate.md>) of `Abstract-boilerplate.md` and against `14-matt-pocock.md`. The digest was not rewritten from this note. The October note on Pocock was not rewritten. Skill files it already quoted were read again on 30 November 2026; the delta is in the Pocock section.

Pages below were fetched in full unless a claim is marked as a table of contents, a public pattern page that points at an unread book, or an already-digested note. “Primary” means the person or organization that owns the practice wrote the page.

## The answer

A domain reference is three commitments, and they do not fit in one file. None of them is a pure source of truth.

The language is one word for one concept, inside one bounded context, used in speech, in the spec, and in the code. Eric Evans’ ubiquitous language is that commitment. A second context may use the same spelling for a different concept. The relation between the two is a translation, written on a context map.

The pin is the set of examples and constraints that exclude the other readings of those words. A sentence does not do that. Guarino, Oberle, and Staab: a vocabulary can be interpreted in arbitrarily many ways, and what can actually be shared of a conceptualization is an approximation made of examples and of meaning postulates. Sharing is partial. The digest already freezes examples in the slice spec and invariants in the constitution. Those are the pin.

The why is a short record of a decision that would otherwise be accepted blindly or reversed blindly. Michael Nygard’s architecture decision record is that file. It is not a definition.

A domain bible, or a single source of truth for the whole business, is the move these pages refuse. Evans’ reference says multiple models are inevitable on a large project, and that a model expression has meaning only in a context. Martin Fowler quotes Evans that total unification of the domain model for a large system will not be feasible or cost-effective, and gives the recurring polysemes: meter, Customer, Product. ISO 704’s own example is the same object, water, with a different definition in chemistry, in physics, and in biology, and the standard says a domain’s border is drawn for a purpose. Gruber’s ontological commitment is consistency with the definitions under partial knowledge. An agent that commits is not required to answer every query, and “I am not aware of any” is not a proof that none exist. ISO 704 states its own limit in the introduction: the goal is unambiguous terminology for communication between humans, and the document does not cover knowledge modelling, information modelling, or data modelling.

OWL can check a logical theory, if a reasoner is actually run. A markdown glossary cannot. Installing the formalism without the reasoner and without a competency question adds a file no build can fail.

For a coding agent the three artifacts are three levers, and the sources keep them apart. Evans’ language is the efficiency of deciding a word once inside one context, and the robustness of not carrying that word into the next context. An ontology, in Gruber’s and Guarino’s sense, is a specification that stays partial: examples and postulates, not a complete truth. OWL adds a robustness and a correctness check only when a reasoner runs. Pocock’s glossary is the language as a file a session will write, and his own page is why that file does not make the behavior correct. The table after the sources is that perspective. No page fetched here measures any of the three against a coding benchmark.

## Definition and advice

Transcribed from the questions asked on 30 November 2026, once the sources below had been read. The definitions are Evans’ and Pocock’s. The advice is the recommendation those sources support for an agent that builds software. This section does not add a file to §6.

### Ubiquitous language

**Question.** “Evans’ ubiquitous language? what is that”

**Definition.** A ubiquitous language is the shared vocabulary of one bounded context. Evans’ reference defines it as a language structured around the domain model and used by all team members within that context to connect the team’s work with the software.

The same words name the same concepts in conversation, in the spec, and in the code. Class names, operation names, and the rules that can be said out loud come from the model. A change in the language is a change in the model: the term is agreed in conversation, and the code is renamed to match.

“Ubiquitous” holds inside the boundary where that model applies. Evans defines a bounded context as that boundary, typically a subsystem or the work of one team. Sales and billing may both say “Customer” and mean different concepts. Each context keeps its own language. Between contexts, the context map records a translation.

The practice stops a fractured vocabulary: domain jargon in one mouth, a design dialect in another, and the sharpest phrase from a conversation never reaching the code.

### Pocock’s glossary

**Question.** The opening request was for a domain reference an agent can share, with his docs placed against that aim. The file his skills actually specify is this one.

**Definition.** `GLOSSARY.md` is a prose terminology for one context, and it is the file form of a ubiquitous language.

| Slot | What he requires |
| --- | --- |
| Term | The one word the context will use |
| Definition | One or two sentences on what the thing is |
| `_Avoid_` | The synonyms the context refuses |
| Related terms | Bold in the sentence, which says how the two relate |
| Out of the file | Implementation, paths, schema, behavior, decisions |

A `GLOSSARY-MAP.md` exists only when the repository has several contexts. It names each context, links to that context’s glossary, and lists a few integration sentences. It is thinner than Evans’ context map: no partnership, no influence, no anticorruption translation.

A term is written at the moment a person and the agent resolve it, during a session the person invoked (`grill-with-docs` driving `domain-modeling`). The agent challenges a use that conflicts with the current definition. When the code and the person disagree, the agent asks which reading is right. The code stays his source of truth for what the product does. A decision reaches an ADR only when it is hard to reverse, surprising without the context, and a real trade-off. Every other answer from that interview has to be carried into the spec before the session is cleared, or it exists only in that window.

### Advice, for an agent that builds software

**Question.** “to serve as a domain reference for an ai agent to build software, would you recommend evans? OWL?”

**Advice.** Use Evans’ ubiquitous language. Give the agent Pocock’s glossary as the file. Leave OWL out of that role.

An agent writes software by reading a short vocabulary and using those words in the code, the spec, and the tests. That is the job of Evans’ language. Pocock’s glossary is the shape a session will maintain: created on the first resolved term, one context per file, a person present when a term changes.

OWL is a theory a reasoner can reject. Use it when that reasoner is a check the build can fail, or when the product’s job is inference over a shared formal model. An agent that reads markdown and never runs a reasoner gets the syntax and misses the property that distinguishes OWL from a glossary.

The glossary names the concepts. The spec’s examples and the tests pin what those names do. The code is what the product does. A one-sentence definition still fits many programs. One root glossary is enough while the product has one context. A second meaning of the same word is a second glossary and a line on the map.

## Ranked sources

Ranked by how directly the page should decide what a repository stores as the domain’s words. The agent-facing practice is Pocock, further down, after the pages that say what a language is and what it is not allowed to claim.

### 1. Eric Evans, Domain-Driven Design Reference

- **Who.** Eric Evans, Domain Language, Inc.
- **Date.** The print note in the fetched PDF is June 2014. The file’s title page is the 2015 reference. Definitions are the pattern summaries he extracted from the 2004 book and placed under Creative Commons Attribution 4.0, with Pearson’s agreement, as he recounts in that PDF.
- **URL.** <https://www.domainlanguage.com/wp-content/uploads/2016/05/DDD_Reference_2015-03.pdf>
- **Why primary.** This is his short text of the patterns, licensed for reuse. The 2004 book was not used. Fowler’s page, below, is the quotation of the unification sentence, which this reference does not reprint.

**Definitions he prints.** A domain is a sphere of knowledge, influence, or activity. A model is a system of abstractions that describes selected aspects of a domain and can be used to solve problems related to that domain. A ubiquitous language is a language structured around the domain model and used by all team members within a bounded context to connect all the activities of the team with the software. A context is the setting in which a word or statement appears that determines its meaning. A bounded context is a description of a boundary, typically a subsystem or the work of a particular team, within which a particular model is defined and applicable.

**The three-point summary.** Focus on the core domain. Explore models in a creative collaboration of domain practitioners and software practitioners. Speak a ubiquitous language within an explicitly bounded context.

**Bounded context.** Multiple models are in play on any large project. Combined, code based on distinct models becomes buggy and communication becomes confused. Therefore define the context within which a model applies. Set the boundaries in team organization, in usage within specific parts of the application, and in physical manifestations such as code bases and database schemas. Keep concepts and terms strictly consistent inside the bounds. Do not let issues outside the bounds rewrite the model.

**Ubiquitous language.** The failure he names is a fractured language: domain experts on their jargon, technical people on a design dialect, speech and writing diverging, the sharpest phrases never reaching the code. Translation blunts the knowledge. Therefore use the model as the backbone of a language, in diagrams, in writing, and especially in speech, and in the code. A change in the language is a change to the model. Resolve a confused term in conversation, then rename the code to match.

**Continuous integration, of the model.** Once the context exists, as few as three or four people fragment it. Merge code and other implementation artifacts frequently, with automated tests to flag fragmentation. Relentlessly exercise the language so that the shared view is hammered out as the concepts evolve in different people’s heads. Smaller and smaller contexts are not the free escape: past a point, integration and coherency are what get lost.

**Context map.** An individual bounded context leaves the other models vague. People on other teams blur the edges. Therefore identify each model in play, including the implicit models of non-object subsystems, name each context, and make those names part of the language. Describe the points of contact, the explicit translation, any sharing, the isolation, and the level of influence. Map the existing terrain before transforming it. The relationship patterns that follow in the reference include partnership, shared kernel, customer/supplier, conformist, anticorruption layer, and the upstream/downstream distinction. The names of the contexts belong to the language. The relationship is not itself a glossary entry.

### 2. Martin Fowler, “Bounded Context”

- **Date.** 15 January 2014.
- **URL.** <https://martinfowler.com/bliki/BoundedContext.html>
- **Why primary.** The short public statement of the strategic pattern, including the sentence he attributes to Evans and the examples that make polysemy concrete.

**What he adds to the reference.** A model has to be internally consistent. As the domain grows, one unified model gets harder, because groups use subtly different vocabularies. The precision of a model runs into that. His electricity-utility example: “meter” meant the connection between the grid and a location, or between the grid and a customer, or the physical device that can be replaced. Conversation could smooth the polysemy over. Software could not. He names Customer and Product as the polysemes he sees recur. He quotes Evans that total unification of the domain model for a large system will not be feasible or cost-effective, and describes bounded contexts as a way of structuring multiple canonical models. The dominant force drawing a boundary is human culture, because the language changed. A second force is representational: an in-memory model and a relational model of the same application are already two contexts. Shared concepts are mapped. They are not merged by spelling.

His “Ubiquitous Language” page of 31 October 2006 (<https://martinfowler.com/bliki/UbiquitousLanguage.html>) adds the test Evans requires: use the language with domain experts, and let the language evolve as the understanding grows. He quotes Evans that domain experts should object to terms that are awkward or inadequate, and developers should watch for ambiguity that will trip the design.

### 3. Thomas R. Gruber, “A Translation Approach to Portable Ontology Specifications”

- **Date.** The fetched PDF is Knowledge Systems Laboratory technical report KSL 92-71, September 1992, revised April 1993. It says it appeared in Knowledge Acquisition, 5(2):199–220, 1993.
- **URL.** <https://tomgruber.org/writing/ontolingua-kaj-1993.pdf>
- **Why primary.** The sentence every later page is reacting to. An ontology, in this paper, is an explicit specification of a conceptualization.

**What he specifies.** A conceptualization is an abstract, simplified view of the world that we wish to represent for some purpose. Every knowledge base or knowledge-level agent is committed to some conceptualization, explicitly or implicitly. For a knowledge-based system, what exists is exactly that which can be represented. The point of writing the ontology down is to define the common vocabulary in which shared knowledge is represented, so that systems can share and reuse it.

**What a commitment is.** Agents that commit agree to use the terminology in a manner consistent with the axioms and the documentation strings. In his bibliography example, an author is a person, has exactly one name, and has created at least one document. A program that receives an author identifier may ask for that one name and stop. The same commitment does not require the agent to store the authors, or to answer every query about them. He is explicit that the commitments stay useful under partial knowledge: a server that is not aware of any book by a given author has not established that no such book exists.

**What this is not.** The specification is a logical theory plus human-readable text, written so it can be translated into several representation systems. A prose glossary is the documentation string without the axioms. Gruber’s paper does not say the string is enough.

### 4. Nicola Guarino, Daniel Oberle, and Steffen Staab, “What Is an Ontology?”

- **Date.** The fetched PDF is the chapter circulated from the 2009 handbook text. Page numbers in the file run with the chapter.
- **URL.** <https://www.iaoa.org/isc2012/docs/Guarino2009_What_is_an_Ontology.pdf>
- **Why primary.** The page that says which parts of Gruber’s sentence were added later, and what “shared” can actually mean.

**The sentence, and who added which word.** Gruber, 1993: an explicit specification of a conceptualization. Borst, 1997, as they cite him: a formal specification of a shared conceptualization. Studer, Benjamins, and Fensel, 1998, as they cite them: a formal, explicit specification of a shared conceptualization. Borst’s thesis and the Studer paper were not fetched. The merged sentence is used here as this chapter’s attribution.

**Formal.** They say “formal” means machine-readable, and that natural language is excluded from that criterion. A glossary written in sentences sits on the informal end of the continuum they draw. OWL sits toward the end where a reasoner can operate, and even there expressiveness trades against efficiency.

**Shared, and why it is partial.** A conceptualization is private to a mind. What can be shared is an approximation: a limited set of examples showing where a relation holds, and meaning postulates such as “cooperates-with is symmetric.” Those postulates already assume agreement on the primitive terms, and postulates cannot fully characterize the primitives. Sharing of conceptualizations is at best partial. Without at least that minimal shared commitment, an ontology used against the way its stakeholders understand the primitives is useless. Their conclusion: any ontology will always be less complete and less formal than would be desirable in theory.

**The sign, the concept, the thing.** They use the semiotic triangle. A sender uses a sign such as “Person” to stand for a concept and to refer to something. The receiver invokes a concept of their own. Correspondences are weak. A common ontology limits which conclusions a sign may carry, because not every relation among signs is allowed, and some consequences follow from the theory. The ideal of a message that has become completely unambiguous is the right-hand figure in the chapter. It is the limit, not the starting file.

### 5. ISO 704:2022, Terminology work — Principles and methods

- **Org.** ISO/TC 37, Language and terminology, SC 1.
- **Date.** Fourth edition, July 2022. It cancels ISO 704:2009.
- **URL.** The catalogue page is <https://www.iso.org/standard/79077.html>. The text read here is the SIST preview of ISO 704:2022, which runs through the introduction, the scope, the terms, and clause 5 up to 5.4.5. Clause 6, which the contents list as the writing of definitions, was not in that preview. Claims below stop where the preview stops.
- **Why primary.** The standard whose job is a terminology. It is also the standard that refuses to be the data model.

**What the introduction assigns it.** Terminology work, quoting ISO 1087:2019 as the preview quotes it, is the systematic collection, description, processing, and presentation of concepts and their designations. The goal in this document is clarification and standardization of terminology for communication between humans. The same introduction says terminology work can support knowledge modelling, information modelling, data modelling, and classification, and that this document does not cover those fields.

**Domain.** Clause 3.1, from ISO 1087: the borderlines and the granularity of a domain are determined from a purpose-related point of view. If a domain is subdivided, the result is again a domain. Clause 5.1: different domains or subjects view the same objects differently, and the same objects can be abstracted into different concepts with different definitions. The preview’s example is water. In chemistry, a molecule of two hydrogen atoms and one oxygen atom. In physics, the colourless compound and its changes of state at 0 °C and 100 °C. In biology, the liquid essential to known life.

**Concept, intension, extension.** Objects are perceived or conceived and abstracted into concepts. A concept is a unit of knowledge corresponding to objects or groups of objects. The intension is the set of characteristics that make up the concept. The extension is the set of objects conceptualized as that concept. The intension determines the extension. An intensional definition, clause 3.3, states the immediate superordinate concept and the delimiting characteristics. The note in that clause says intensional definitions are preferable and should be used whenever possible. Essential characteristics are the ones whose removal yields a different concept. The preview’s wireless-mouse example: drop the wireless connection and the concept has changed; drop the colour and it has not.

**What the contents promise and this note did not read.** The contents list a substitution principle, and they list circular, inaccurate, and negative definitions as deficient. Those clauses were not in the preview. They are not used as rules here.

### 6. Natalya F. Noy and Deborah L. McGuinness, “Ontology Development 101”

- **Org.** Stanford University. The opening pages of the fetched PDF do not print a publication date. The guide cites Gruber 1993 and Gruninger and Fox 1995.
- **URL.** <https://protege.stanford.edu/publications/ontology_development/ontology101.pdf>
- **Why primary.** The practical method that starts from scope and from questions, and that says there is no single correct model.

**Three rules they print.** There is no one correct way to model a domain; the better solution depends on the application and the extensions you anticipate. Development is iterative. Concepts should be close to objects and relationships in the domain of interest, the nouns and the verbs of sentences that describe that domain.

**Scope before terms.** Four questions: what domain, what the ontology will be used for, what questions it should answer, who will use and maintain it. The answers may change, and at any time they limit the model. Their wine example excludes winery inventory and restaurant employees when the application is pairing wine with food, and would include synonyms if the application were parsing magazine prose. Competency questions, which they attribute to Gruninger and Fox 1995, are a sketch of what a knowledge base on this ontology should answer. That paper was not fetched. The questions are a litmus test, not an exhaustive list. Classes alone, they say later, will not answer them.

**What not to add.** Reuse an existing ontology when the system must talk to others already committed to it. Enumerate terms before deciding which are classes and which are relations. Then stop. Their experimenter example: an experimenter is a person and therefore a biological organism, and representing that would attach weight, age, and species to someone the application will never treat as a specimen. Leave it out, and record the decision so a later reader does not “repair” the omission. The scope that was set is what decides the slot.

### 7. W3C, SKOS and OWL 2

- **SKOS announcement.** W3C press release. The page’s published line says 16 August 2009. The announcement text says 18 August 2009. <https://www.w3.org/press-releases/2009/skos/>
- **OWL 2.** OWL 2 Web Ontology Language Document Overview (Second Edition), W3C Recommendation 11 December 2012. <https://www.w3.org/TR/owl2-overview/>
- **Why primary.** The two W3C documents that separate a vocabulary people can share from a logic a reasoner can check. The SKOS Recommendation and the SKOS Primer were not fetched. The press release is the statement used here.

**The split the press release draws.** SKOS and OWL can both define vocabularies. They were designed for different needs. SKOS is a simple language with a few features, for sharing and linking knowledge organization systems: thesauri, classifications, subject headings, taxonomies, folksonomies. OWL is a general framework for knowledge representation, where additional rigor can afford additional benefits. The example they give is business-rule processing.

**Who can agree on which layer.** The Health Care and Life Sciences note on that page, signed by Andrew Gibson, M. Scott Marshall, and John Madden: putting biomedical vocabularies into a Semantic Web context had generally meant an OWL representation, and community-scale agreement on even basic axiomatic OWL definitions requires a deep and widespread understanding of OWL semantics. SKOS, they say, is a level of representation at the lexical level rather than the semantic, where expert communities can already agree on terms and on relationships between concepts.

**What OWL 2 adds, and what it costs.** The overview calls ontologies formalized vocabularies of terms, often for a specific domain and shared by a community. Definitions are relationships with other terms. Reasoners and other tools use the semantics to answer class consistency, subsumption, and instance retrieval. The Direct Semantics is the model theory of the SROIQ description logic, under syntactic restrictions. Profiles (EL, QL, RL) trade expressive power for computational guarantees. A markdown file has none of these checks. A repository that commits an OWL file and never runs a reasoner has adopted the syntax and skipped the only property that distinguished it from SKOS.

### 8. Michael Nygard, “Documenting Architecture Decisions”

- **Date.** 15 November 2011.
- **URL.** <https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions>
- **Why primary.** The decision record. It is the page that explains why a large specification document fails as a memory, and it is the template Pocock later thins.

**What he stores.** One short file per architecturally significant decision: a decision that affects structure, non-functional characteristics, dependencies, interfaces, or construction techniques. Title, context, decision, status, consequences. Context states the forces in tension, in value-neutral language. The decision is active: “We will …”. Status is proposed, accepted, deprecated, or superseded. Numbers are sequential and not reused. A reversed decision stays, marked superseded, because it is still relevant that it was the decision.

**Why the file is small.** Agile methods, he writes, are opposed to valueless documentation. Documents that help the team have value only if they are kept up to date. Large documents are never kept up to date, and nobody reads them. He describes specification documents larger, in bytes, than the source. Bite-sized pieces have a chance of being updated. The failure the record exists to stop is the newcomer’s pair of blind moves: accept the decision without knowing whether the context still holds, or change it without knowing what it was carrying.

### 9. Alberto Brandolini, EventStorming

- **Origin page.** “Introducing Event Storming,” Ziobrando’s Lair, 18 November 2013. <http://ziobrando.blogspot.com/2013/11/introducing-event-storming.html>. The same page carries his later disclaimer that the format has evolved and that the format described there is no longer his favorite. The current entry point he names is the book.
- **Later wording.** Sample of *Introducing EventStorming*, the file’s own line says published 26 August 2021. <http://samples.leanpub.com/introducing_eventstorming-sample.pdf>. The sample is a narrative chapter, not the finished method.
- **Why primary.** The workshop that produces a language by walking a narrative with the people who hold it, and that refuses to freeze the wording at the start.

**What the 2013 page specifies.** A workshop for exploring a complex business domain in hours. The people with the questions and the people with the answers are in the same room. The notation starts from domain events: something meaningful that happened, written so a non-technical person can grasp it, orange stickies, placed on a timeline. A user action that causes an event is a command, blue. External systems and the passing of time are a third colour. An aggregate is found from the outside: the portion of the system that receives a command and decides whether to execute it, producing an event. He says the resulting model allows a quick determination of context and aggregate boundaries. The homepage at <https://www.eventstorming.com/>, read the same day, describes the format as collaborative exploration beyond silo boundaries and points at the book. It does not restate the colour legend.

**Wording, later.** In the 2021 sample’s narrative, duplicate stickies and near-duplicate wordings are kept. He has the facilitator say there is no right one at that moment, because looking for the perfect wording slows the room down. The wording is chosen later, once more of the flow is visible. A phase written where an event was asked for is marked and left in the flow. The language is a distillation after the narrative, not a bible the workshop is required to obey.

### 10. Gregor Hohpe, Canonical Data Model

- **Page.** The public pattern page. It says to read the rest in *Enterprise Integration Patterns*. The book body was not read.
- **URL.** <https://www.enterpriseintegrationpatterns.com/patterns/messaging/CanonicalDataModel.html>
- **Why it is here.** This is the published temptation to answer polysemy with one format. It is a message pattern. It is ranked because people reach for it when they ask for a single source of truth.

**What the public page claims.** Each application has its own internal data format. Design a canonical data model independent of any specific application, and require each application to produce and consume messages in that format. The payoff he gives is the number of translators. Direct translation between six applications that all talk to each other needs thirty translators. A canonical model needs twelve, two per application. He also says the extra indirection looks complicated when only a small number of applications participate.

**What the page does not claim.** It does not say the applications should share one domain model, one glossary, or one meaning of Customer. The independence it asks for is the independence of the message format from each application’s internal format. Evans’ context map keeps an explicit translation at the boundary. Hohpe’s pattern moves that translation to a single shared format so that adding a participant costs a constant number of translators. Both pages can be true of different artifacts. A product that uses the message pattern as its domain language has changed the subject.

### 11. OpenAI, the knowledge base that rots

Already digested in `04-artifacts.md`. Not re-fetched.

The 11 February 2026 harness post is the agent-repository evidence on a large document. One big instruction file crowded the task, taught the agent that everything was important, rotted because humans stopped maintaining it, and could not be checked for coverage, freshness, ownership, or cross-links. The replacement they describe is a short map plus a structured `docs/` tree, with linters, CI, and a recurring doc-gardening pass. Nygard’s “large documents are never kept up to date” is the same failure, observed later on an agent. A glossary with no owner and no check is that failure at a smaller size.

## Where Pocock’s docs sit

Read 30 November 2026 from `main` of `mattpocock/skills`. The October note already recorded the three ADR gates and the rule that the glossary holds no implementation detail. It did not record the multi-context map. The commit that renames the consumer-repo convention from `CONTEXT.md` / `CONTEXT-MAP.md` to `GLOSSARY.md` / `GLOSSARY-MAP.md` has committer date 17 September 2026, so the map was in the tree the October note did not describe. The format file’s latest change on this path is 25 November 2026: definitions bold the other glossary terms they mention, and the sentence says how the two relate.

His own rule, in the October note, still holds. The skill file is the instruction an agent is given. The docs page is his explanation. They were both fetched. Nothing below prefers the explanation where the skill file is more specific.

- **Skills.** `domain-modeling` (<https://github.com/mattpocock/skills/blob/main/skills/engineering/domain-modeling/SKILL.md>), with `GLOSSARY-FORMAT.md` and `ADR-FORMAT.md` beside it. `grill-with-docs` (<https://github.com/mattpocock/skills/blob/main/skills/engineering/grill-with-docs/SKILL.md>) is one line. It tells the agent to call `grilling` and `domain-modeling`, and it sets `disable-model-invocation`, so the person invokes it. The explanation is <https://github.com/mattpocock/skills/blob/main/docs/engineering/grill-with-docs.md>.

**What he stores.** Most repositories get one `GLOSSARY.md` at the root. A `GLOSSARY-MAP.md` at the root means several contexts: the map names each context, links to that context’s `GLOSSARY.md`, and lists relationships. His example relationships are integration sentences, an event one context emits and another consumes, and a shared identifier type. They are not Evans’ partnership, shared kernel, or anticorruption layer. System-wide ADRs sit in `docs/adr/`. A context may have its own `docs/adr/`. Files are created lazily, on the first resolved term or the first decision that qualifies. Nothing is set up in advance.

**What a glossary entry is.** A context name, one or two sentences on why the context exists, then terms. Each term is one or two sentences on what it is. Rejected synonyms go under `_Avoid_`. Other glossary terms mentioned in a definition are bold, and the sentence says how they relate. The format file tells the agent to be opinionated when several words exist for one concept, to keep programming vocabulary out even when the project uses it heavily, and to group terms only when a cluster has actually appeared. The skill forbids implementation detail, and forbids treating the file as a spec, a scratch pad, or a store of decisions.

**When an entry is written.** During the session, at the moment the term resolves, not in a batch at the end. The skill also tells the agent to challenge a use that conflicts with the current definition, to propose a precise term when the person’s word is overloaded, to invent scenarios that probe the boundary, and to check a claim about behavior against the code. The conflict is surfaced as a question: the code cancels entire orders, the person just allowed a partial cancellation, which is right? The skill does not say the file wins, and it does not say the code wins. The person is asked.

**What an ADR is, in his format.** One to three sentences: context, decision, why. Considered options and consequences are optional, and he says most ADRs will not need them. All three gates are required: hard to reverse, surprising without the context, a real trade-off. Miss one and the decision is not recorded. His qualifying examples include architectural shape, the integration pattern between contexts, a technology choice that would take a quarter to undo, a boundary (“customer data is owned by the customer context; others reference it by id”), a deliberate deviation from the obvious path, a constraint the code does not show, and a rejected alternative whose rejection is non-obvious.

**Behavior has a different owner.** The format file says the code says what the app does and stays the source of truth for it. An ADR adds why. When the code moves on, write a new ADR, mention the old approach among the options it considered, and delete the old file. Git keeps the deleted file. That is a real difference from Nygard, who keeps the superseded record in the tree, and from this digest’s `decisions.md`, which records the alternative rejected.

**What the docs page adds, and where it hurts.** The page calls the skill stateful: every other grilling skill leaves the session in the person’s head, and this one leaves files. It also says the files can be missing when you expected them, and can drift when more than one person writes them. The paper trail has three rows. A resolved term goes to the glossary immediately. A decision that passes all three gates becomes an ADR. Everything else stays in the conversation. The page says that third row is the one that catches people. A session that produces a sharper glossary and no ADR is working as designed, and most of what was agreed then exists only in that context window. The instruction is to hand the same conversation to `to-spec` rather than clear it. The page calls the loss of those decisions the most serious open complaint: ordering guarantees, negative requirements, and numeric defaults soften into weaker prose in later steps, and the result can look complete while missing the thing that was decided. There is no record linking a resolved answer to a spec, a ticket, and a test.

The page also records an objection, and does not answer it with a measurement. A term and its plain-English expansion may get the same result from the model, in which case the vocabulary shortens communication between the humans who share it, and the value goes to the humans. He does not publish a count either way. The same page records a bug: inside another orchestration layer, users report that the interview still runs and the file-writing half silently does not. The bug is filed and unfixed. A second failure mode is a missing dependency. The skill file is one line. If `domain-modeling` does not load, the interview runs and no paper trail is written.

**Where this sits against the pages above.** He built the language half, small enough that a session will write it, and he refused to let that file become the spec or the decision log. That refusal matches Evans’ separation of the language from any particular document, matches Nygard’s reason for small files, and matches the October note’s finding that his spec is disposable while the glossary and the ADRs last. The digest kept the opposite choice for the spec: frozen examples stay the contract, because a model that can see the code writes weaker tests. His docs page is a second, independent reason for that choice. The decisions that are not terms and not ADRs have nowhere to live unless the spec catches them.

His map is thinner than Evans’ context map. It says where each glossary lives and names a few integration sentences. It does not record partnership, influence, or an anticorruption translation. His ADR is thinner than Nygard’s, and it deletes what Nygard would mark superseded. His glossary is not an ontology in Studer’s sense and not an OWL theory. It is a terminology, close to the lexical layer the SKOS announcement describes, with none of SKOS’s identifiers and none of OWL’s reasoner. He does not check the file in CI. The in-session challenge is the only freshness mechanism the skill specifies, and it dies with the session unless the write happened.

The October note’s conflicts table still stands on the spec, the seams, and the review. This note does not reopen them. One cell changes in emphasis. “Glossary and ADRs last” is his durability claim. The docs page, read now, qualifies it: the glossary lasts, a qualifying ADR lasts until the code moves and the file is deleted, and most of the session lasts only if it is carried into the spec before the window is cleared.

## Perspective: efficiency, robustness, correctness

Set on 4 December 2026 against the sources above, and against the failure rows in [§3](<../Digest/Abstract-boilerplate.md>). Inference. Pocock’s docs page records that a term and its plain-English expansion may get the same result from the model, and he publishes no count. Gloaguen et al. measured always-loaded instruction files, not glossaries. The cells are why a run changes. They are not a measured speedup or a measured accuracy gain.

A coding agent loses a domain in three ways these artifacts can touch. It spends the window re-deciding a word. It carries one context’s meaning into another context, or a second synonym into the next session. It treats a short definition as permission to invent the behavior. Efficiency, robustness, and correctness are those three, and each source covers a different cell.

| | Efficiency | Robustness | Correctness |
| --- | --- | --- | --- |
| Evans | One language inside one context. Agree the word once, then rename the code once. A later slice that has copied `Client` beside `Customer` is a wide mechanical change. Total unification of the business is the cost he says will not pay. | Keep the terms consistent inside the boundary, and put an explicit translation on the context map. Fowler’s meter and ISO 704’s water are the bug a shared spelling hides. Three or four people already fragment one context, so the language has to be re-exercised as the model moves. | A change in the language is a change in the model. The word selects the rules: a `Cancellation` that means the whole order makes a partial cancellation a different model. The language includes operations and rules, not only type names. |
| Ontology | Noy and McGuinness limit the model to the questions the application asks. The wine ontology leaves winery inventory out. Gruber’s conceptualization is a simplified view for a purpose. A theory of everything is the scope those pages cut first. | Gruber’s commitment is consistency under partial knowledge. “Not aware of any” is not a proof that none exist, and a missing glossary line is not a license to invent the concept. OWL fails a theory that contradicts its own axioms, with nobody watching, and only when the reasoner runs. ISO 704 keeps terminology for human communication and leaves data modelling outside the standard, so the glossary is not asked to be the schema. | Guarino, Oberle, and Staab: what can be shared is partial, an approximation of examples plus meaning postulates. A sentence leaves the interpretations open. OWL checks the postulates (consistency, subsumption, an impossible instance). In an application those same sentences are already the domain invariant and the test. A second copy in OWL is a second account of behavior. |
| Pocock’s glossary | The file is created on the first resolved term and written at that moment, so the next session inherits the decision instead of repeating the interview. Load the glossary of the context in the slice. The map keeps the other contexts out of the window. His page records no token saving from shorter jargon, and it records the interview running while the write silently does not. | `_Avoid_` is a refusal the next diff can show. A clash between the glossary and the code asks the person which reading is right. Neither file is declared the winner. Several writers drift the file, and he names no single writer and no check in CI. The in-session challenge dies with the session unless the write happened. | The entry says what the thing is. The code says what the product does. An ADR says why, and only when three gates pass. Ordering guarantees, refusals, and numeric defaults reach the product only if the same conversation is handed to the spec before the window is cleared. |

OpenAI’s giant instruction file is the efficiency and robustness failure shared by all three rows when the artifact grows up: the window fills, every line looks binding, the file rots, and nothing can fail it. Nygard’s reason for a short decision record is the same observation, earlier.

The assembly that survives the table: the glossary constrains the nouns of one context; the spec’s examples pin the cases, including one refusal; the invariant states the postulate; the test locks it. An explicit translation at the boundary is what makes one context’s object fail to enter another. The glossary does not do that job. The types at the edge do.

Still inference, and still not a file added to §6. A run that used this perspective would resolve a term, with the person present, before a slice depends on it. The implementer would read that context’s glossary and would stop on a missing term, on a name in `_Avoid_`, or on a clash with the code. Behavior the sentence does not state would be written as an example, an invariant, and a test. An OWL axiom would arrive together with the reasoner that can fail the build on it.

## What the stores are

Inference, from the pages above. Not a schema the digest adopts.

| Commitment | What it holds | What it refuses | Where the digest already put it |
| --- | --- | --- | --- |
| Language, one file per context | The preferred word, a sentence or two on what it is, the words refused, a mention of the related terms | Behavior, paths, schema, the reason a mechanism was chosen | Nowhere. `architecture.md` names domains and dependency edges. It does not define the words |
| Pin | Examples of the concept holding and of it being refused, plus the invariants that exclude other readings | The vocabulary list | The slice spec’s given / when / then, and the constitution’s invariants |
| Behavior | The code the accepted tests lock | The why | The product tree |
| Why | The hard, surprising trade-off, including the alternative rejected | The definition of a word | `decisions.md` |

A one-sentence definition is Gruber’s documentation string. Guarino’s point, applied here, is that the string fixes a sign and leaves the interpretations open. The spec’s examples are the extensional approximation he says can be shared. The constitution’s invariants and the domain code are the meaning postulates. Drop the examples and the glossary reads as every model that fits the sentence. Drop the glossary and the examples still pass under whatever synonym the next session invents, which is the fractured language Evans describes, now across sessions rather than across a team.

A second inference, also not installed. The session in which a person resolves a term is the session that may write it. Pocock’s skill asks the person which reading is right, and his format file also tells the agent to be opinionated. Those coexist while the person is watching the write. An implementer that “sharpens” the glossary in order to finish a slice is editing the language under the spec, which is the same class of drift as editing an accepted example. His page already says the files drift when more than one person writes them, and it names no single writer. The digest’s single-writer rule is the stricter pattern. It was not applied to a file this note does not add.

A third, on freshness. Evans’ continuous integration of the language is a human practice plus a test suite that flags a fragmented model. Pocock’s equivalent is the in-session challenge. OpenAI’s equivalent for a knowledge base is a linter and a gardening pass. A report that lists domain type names absent from that context’s glossary, and glossary terms absent from the spec and the code, would be a drift report. It would not be a proof the language is whole. Evans’ language includes operations and rules, not only type names. Absence of a name is a prompt to look.

## Conflicts

**One vocabulary for the business, or one per context.** The request for a domain bible is the unified model Fowler says DDD gave up. ISO 704 draws a domain’s border for a purpose and gives water three definitions. Evans binds a language to a context and puts translation on the map. Pocock’s default is still one root glossary, and the map appears only when someone creates `GLOSSARY-MAP.md`. A product with one context can live on the default. A product whose groups already mean different things by Customer cannot, and a single file will record one of the meanings and teach the agent that the others are mistakes.

**The glossary as the source of truth.** Pocock’s format file gives behavior to the code. Evans makes a change in the language a change to the model, so the code is renamed to follow a resolved term, and a term that the code has outgrown is resolved in conversation rather than patched around. Gruber’s commitment is consistency with the axioms, not a victory of the document over the implementation. When the glossary and the code disagree, the honest next step in Pocock’s skill is the question to the person. An automatic winner is not in any of these pages.

**Prose, SKOS, or OWL.** ISO 704 is human terminology and says it does not cover data modelling. SKOS is the interchange form for that kind of vocabulary. OWL is a theory a reasoner can reject. Guarino’s chapter puts natural language outside the “formal” criterion in Studer’s sentence. Pocock ships prose, with no identifiers and no reasoner. For a product whose agents read markdown and whose build does not run a description-logic reasoner, the prose glossary is the file that will be maintained. SKOS becomes relevant when the vocabulary must be linked to someone else’s. OWL becomes relevant when a reasoner is a sensor that can fail the run. Adopting either syntax without that consumer repeats the giant-file failure: a document whose checks do not exist.

**Write the language first, or let it fall out of a slice.** Noy and McGuinness start with scope and competency questions and then iterate. Brandolini keeps conflicting wordings until the narrative is visible. Pocock creates the file on the first term a session actually resolves. Evans expects the language to change, and treats the change as a model change. A complete glossary written before any slice is the one-shot the digest already refuses for the product, applied to the words.

**Does the file make the agent better?** Pocock’s docs page records the objection and offers no measurement. Gloaguen et al., already in the digest, measured always-loaded instruction files, not glossaries. That result does not transfer. The reason to keep a glossary, on the evidence in this note, is Evans’ reason and the HCLS note’s reason: people, including the next session, stop re-deriving the polyseme. It is not a measured gain on a coding benchmark.

**Keep the old decision, or delete it.** Nygard marks a reversed ADR superseded and leaves it. Pocock deletes it and trusts git, after the new ADR has mentioned the old approach. The digest’s `decisions.md` records the rejected alternative in the tree. This note does not switch that.

**Canonical message format, or translated contexts.** Hohpe reduces the number of translators by adding one shared message format. Evans pays for an explicit translation so that each context keeps a consistent model. A shared identifier, which Pocock’s map allows, is a shared kernel of a name. It is not a shared definition of the object. Using the canonical format as the glossary collapses the two patterns.

## What this note does not install

No `GLOSSARY.md` in §6. No OWL file, no SKOS export, no reasoner, no competency-question template, no name-drift linter, no single-writer rule for a file that is not in the tree. The spec stays the contract for behavior. The constitution stays the invariants. `decisions.md` stays the rejected alternative. `architecture.md` stays domains and allowed edges.

A later pass that adds the language file would be adding the cell the table leaves empty, under a writer and a check. It would not be promoting the glossary to the source of truth for what the product does. Pocock’s own page is why the spec remains: the decisions that fail his three gates have no other home.

## Also read, not ranked

- Evans’ 2004 book. The Creative Commons reference is the text used. The unification sentence is taken from Fowler’s quotation of it.
- Gruninger and Fox, 1995, on competency questions. Cited by Noy and McGuinness. Not fetched.
- Borst, 1997, and Studer, Benjamins, and Fensel, 1998. Cited by Guarino, Oberle, and Staab for the words “formal” and “shared.” Not fetched.
- The SKOS Recommendation and the SKOS Primer. The press release is the distinction used here.
- ISO 704 clause 6. Named in the contents of the preview. The body was not in the file that was fetched.
- *Enterprise Integration Patterns*, beyond the public pattern page.
- Brandolini’s book, beyond the 2021 sample and the 2013 origin page.
- `14-matt-pocock.md`, for the chain `grill-with-docs` → `to-spec` → `to-tickets`, and for the conflicts this note does not reopen.

## Rejected

- A generated glossary as the starting model of the domain. Noy and McGuinness iterate from scope and from questions a person can judge. Brandolini spends the workshop in the room with the people who know. Pocock writes a term when a person and the agent have just resolved it. A file produced ahead of that commitment is a conceptualization nobody has committed to, which is the state Gruber says every system is already in implicitly.
- The glossary as a substitute for the slice spec. His format file forbids it. His docs page says the decisions that are not terms and not ADRs then exist only in the window, and soften.
- One enterprise definition of Customer, installed because a shared file feels like a source of truth. Fowler’s polysemes, ISO’s water, and Evans’ bounded context are the same refusal.
- OWL, or a knowledge-graph stack, as the harness’s domain reference. The overview is explicit that the benefit is the semantics a reasoner uses. No such sensor is proposed here.
- Transferring Gloaguen’s instruction-file result onto glossaries, in either direction. The measurement was not of this artifact.
- “Single source of truth” articles that define the phrase for a data warehouse or a configuration store. None was fetched. The refusal of one model in this note comes from Evans, Fowler, ISO 704, and Gruber, not from that phrase.
