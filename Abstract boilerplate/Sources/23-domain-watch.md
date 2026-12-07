# How a domain is watched

Source dossier. Research date: 7 December 2026. The question was how a person who owns the product stays aware that the domain keeps moving, and how a regular check or a wake on change is set up, when the things worth watching depend on the domain. Prices, public pages, new products, other companies, regulation, the product’s own history, and conversations with customers were the examples in view. Read against the Observe step in [workflow.md](<../Practical tools/workflow.md>), which reviews harness signals, and against topic 14 in [build-harness-prompt.md](<../Practical tools/Skills/build-harness-prompt.md>), which already allows a clock written in the decision log to start a run. This note does not make that clock a license to change the product. No rule in [Abstract-boilerplate.md](<../Digest/Abstract-boilerplate.md>) was rewritten from this note. The question sits in the grill basis.

Pages below were fetched in full unless a claim is marked as an abstract, a quotation of an unread book, or a vendor page used only for the mechanism it ships. “Primary” means the person or the office that owns the practice wrote the page.

## The answer

A watch is a question a person has accepted, pointed at a source they named, with a past they kept. It is not a feed.

The domain moves whether or not the product is looking. George Day and Paul Schoemaker, MIT Sloan Review, 18 November 2019, on 118 companies: what separates the vigilant ones is not the tools. It is a scope, then guiding questions, then a targeted look, then a choice of which weak signals to amplify. A pile of familiar data feels like control and is not, because the shift often arrives outside that pile. The UK Government Office for Science Futures Toolkit says the same gate in operational language: a horizon scan starts from a scoping question, or the exercise wanders. Jan Herring’s 1999 abstract calls the missing piece a management-needs interview. Three kinds of need come back: a decision, an early warning, and a picture of a key player. Valona’s page, updated 27 September 2026, states the failure in one line a model will otherwise obey: “monitor our competitors” is too broad to be a requirement, for an analyst or for an AI.

Constancy is a published demand, and it is not the same as fetching everything. The Competitive Intelligence Alliance, 4 August 2025, quotes Leonard Fuld that competitors do not wait for the planning cycle, so gathering is day in and day out. The book was not read. The same page still starts the cycle at orientation: what do we need, and which players matter. The Futures Toolkit allows a scan for one project or a continuous function, and on its “gathering intelligence” pathway calls an ongoing scan the best practice. Firecrawl’s `/monitor`, 27 May 2026, is the small machine under that demand: a schedule, a stored snapshot, a diff against the last snapshot, and a wake only when the diff is non-empty. The schedule is the user’s. The vendor will also turn a plain-English sentence into the URLs and the cadence. That second offer is the looser end. It fills the question the person has not asked.

Two stores are easy to confuse. Martin Fowler’s event sourcing keeps every change to the application’s own state, so a later session can ask what was true at a time. His bitemporal note separates when a fact held in the world from when the record learned it. A table that stores only the current row cannot answer either question. A competitor’s price is the other store: a snapshot of a named public field, kept so the next fetch can say the field moved. An HTML diff of the whole page reports a cookie banner. A structured diff of the named fields reports a price. The Live Data Playbook states that split for pricing pages. Browseract’s agent note adds the sentence the model must not collapse: a changed field is an observation; “they changed strategy” is an inference, and only if the company said so is the inference a fact.

What the check may touch is a line the person records. SCIP’s code, fetched 7 December 2026, requires compliance with applicable law, identity disclosed before an interview, and honesty about the conclusion. Its FAQ says a password to a competitor’s site taken without authorization is illegal, a pretend customer or student on a call breaks the disclosure rule, a patent filing is a public record, and a former employee’s confidential information is not to be used. Ropes & Gray, May 2026, summarizing Van Buren and the hiQ litigation: the US computer-access statute, as those courts read it, is a weak tool against a page the public can already open, and a strong one against a bypassed login. The contract claim is the live one. The firm’s alert is not a permission to scrape, and it is not this product’s law.

The product’s own customers are a third watch, and it is a conversation. Teresa Torres, on her site: continuous discovery is the team that builds the product talking to customers on a weekly cadence, in small inquiries, toward an outcome. The opportunity space is revised as stories accumulate. That is not a crawl of a person.

Simon Wardley’s climatic pattern “everything evolves” is why the watch exists at all. Activities, practices, and the models people use to make sense of them move from the novel toward the commodity under supply and demand. The map is fluid. A component’s stage is something a person can re-read. It is not a URL.

A finding that changes what is worth building re-enters intent, with a person. A finding that changes nothing is a retained row. The Observe step in the workflow reads harness signals. It does not read the market. This note does not add a fifth line.

## What the pages keep apart

| | What it is | What it is not |
| --- | --- | --- |
| Question | A decision, a surprise they refuse, or a player they need to understand (Herring’s three, from the abstract and later descriptions). Day and Schoemaker: questions that show where the company is ignorant. | “Monitor the market.” Valona: that sentence is not a requirement. |
| Scope | Where a signal would show up: a zone (Day and Schoemaker: political and social forces, customers and channels, competitors and complementors, technology, media), a named page, a public filing, the product’s own history. The Futures Toolkit: looking ahead, across, and around, past the usual sources. | A tool catalog. Day and Schoemaker: the tools are not what distinguished the 118. |
| Collection | A clock the person named, or a wake when a stored field differs. Internal history (Fowler) and an external snapshot are different stores. | A constant fetch with no baseline, and a model rereading the whole page because nothing was kept. |
| Observation | The field, the source, the time, the previous value. Many pages repeating one announcement are one development (Valona). | A strategy, a motive, or a trend. Those are interpretations. |
| Action | Alert, a later briefing, a deeper look, or retain as context (Valona’s four). A change of intent, of a price, or of a public claim waits for a person (Browseract: do not rewrite a public comparison from one detection). | The agent editing the product because a page moved. |
| Limit | Law, the company’s own rule, identity on an interview, no borrowed password (SCIP). Terms of a site are a contract question (Ropes & Gray). | A prompt that decides the fetch is fine because the page loads. |

A cadence with no question, no source, no stored field, and no person who may act is not a watch. It is a subscription.

## Ranked sources

Ranked by how directly the page says the person names the question before anything is collected, then by whether a later check can compare against a stored past. Dates are the dates on the pages, or this fetch.

### 1. George S. Day and Paul J. H. Schoemaker, MIT Sloan Management Review

- **Who.** Day (Wharton) and Schoemaker. The article is theirs.
- **Date.** 18 November 2019.
- **URL.** <https://sloanreview.mit.edu/article/how-vigilant-companies-gain-an-edge-in-turbulent-times/>
- **Why primary.** The authors state the result of their own study.

**What it fixes.** Leaders scope where to look, including past the familiar sources, then write guiding questions, then scan to test a hunch, then choose which signals to amplify. Weak signals stay ambiguous. Some are missed even by the vigilant. Volume is the operational failure: lack of data is rarely the problem, noisy signals spend the leadership’s attention. An internal miss (a festering problem inside the firm) counts as much as an external one. A price cut is their example of a fact that means little alone and means something inside a scenario.

**What it leaves.** No list of sources that every firm should watch. No interval. The three-to-five-year frame and the survey of 118 are their study, not a setting. Their 2004 paper and 2006 book were not read. A US Forest Service review quotes the 2006 book as five stages (scope, scan, interpret, probe, feedback) and was not used as a rule.

**Claims, from the article.**

- Vigilant firms are separated by where they look and how they explore, not by tools.
- Scanning only inside the comfort zone produces a lot of data and still misses the shift that arrives from outside it.
- Guiding questions are sorted as learning from the past, interrogating the present, and anticipating the future. One present-tense example in the article is a rumor that a competitor is cutting prices. The insurance case in the article turned out not to be a price problem.
- Zones they name: socioeconomic and political forces, customers or channels, competitors and complementors, emerging technologies, media and influence. Specific concerns differ by product and by industry.
- Triangulation is more than one vantage point on the same signal. A single source is not the confidence.
- Sensing is a continuous learning process, not a one-time event, and it cannot all be done at once.

### 2. Government Office for Science, Futures Toolkit

- **Who.** GO-Science, UK government.
- **Date.** The HTML edition fetched 7 December 2026. The publication page describes it as the updated 2024 version. The horizon-scanning chapter was read there. A May 2025 Building Safety Regulator guide was fetched and not used as the rule.
- **URL.** <https://www.gov.uk/government/publications/futures-toolkit-for-policy-makers-and-analysts/the-futures-toolkit-html>
- **Why primary.** The office published the method for its own policy analysts.

**What it fixes.** Horizon scanning is the systematic collection of insights on emerging trends and weak signals. It can be a bounded exercise for one project or a continuous function, done as part of people’s jobs, into a store. A scoping question is required at the start. Scans are stored with a date, a source, and why the item matters. Analysis is separate from collection. An ongoing scan is refined by what the last review decided to keep. Original material is preferred to someone else’s retelling. The gathering-intelligence pathway says an ongoing exercise is best practice, and that the pathway can be repeated to see what changed.

**What it leaves.** Who scans, and how often, for a given organisation. “One short scan per week” and “ten authors, six weeks, sixty scans” and “four to eight drivers” are the toolkit’s suggestions for a staffed exercise. They are not copied into a constitution. The toolkit notes that AI tools can gather basic information which is then structured. It does not hand the scoping question to the tool.

### 3. Jan P. Herring, Key Intelligence Topics

- **Who.** Herring. The 1999 paper is his. This note read the abstract on the Wiley page, not the paper. The interview protocol is taken from a later slide deck that presents his method, and from a consulting summary of the same three categories. Both are marked secondary.
- **Date.** The paper: Competitive Intelligence Review, volume 10, issue 2, 1999. Abstract page first published online 3 January 2001.
- **URL.** <https://onlinelibrary.wiley.com/doi/10.1002/(SICI)1520-6386(199932)10:2%3C4::AID-CIR3%3E3.0.CO;2-C>
- **Why it is here.** The abstract is the published statement that intelligence needs are identified in a dialogue with the decision-makers, and that the needs are of three kinds.

**What it fixes.** The first step is an interview with the person who will use the result. The abstract’s three kinds: strategic decisions and actions; early-warning topics; descriptions of key marketplace players. The needs are not mutually exclusive. A decision-focused topic may also need a player profile and an early warning. The process is repeated with those users. It is how the unit learns what to collect and what resource that collection requires.

**What it leaves.** The paper’s sample protocols were not read. A secondary deck states the questions as: which decisions in the coming period would change if you knew more; which topics you do not want to be surprised by; which players you need to understand, and what about them. That deck is not the paper. A second 1999 paper, on KIT patterns across twelve firms, was not read past the abstract.

### 4. SCIP code of ethics

- **Who.** Strategic and Competitive Intelligence Professionals. The FAQ credits Cliff Kalb, Dale Fehringer, Joe Goldberg, Tim Kindler, Richard Horowitz, and Craig Fleisher.
- **Date.** Fetched 7 December 2026. The page does not print a revision date. The code is presented as the current one.
- **URL.** <https://scip.world/ethics/>
- **Why primary.** The association published the code and the answers.

**What it fixes.** A line a watch can be checked against, once the person adopts it. Comply with applicable law. Disclose identity and organisation before an interview. Do not take a password to a competitor’s site without authorization. Do not pose as a customer or a student to extract information. Patents are public and are expected to be read. A former employee is told not to reveal a prior employer’s confidential information, and if they do, it is not used. Confidential records received unasked go to management or counsel. Mystery shopping is acceptable where it does not break a retailer’s own rule, such as a ban on photography. Pretending to recruit in order to interview a competitor’s staff is treated as unethical and possibly unlawful. The code is a guideline. SCIP says it is not itself a corporate policy. Corporate counsel writes the company’s rule. The code tells members to follow that rule.

**What it leaves.** Whether a given public page may be fetched by a program. The code does not mention scraping, robots.txt, or a rate.

### 5. Ropes & Gray, web scraping alert

- **Who.** The firm. An alert, not a judgment.
- **Date.** May 2026.
- **URL.** <https://www.ropesgray.com/en/insights/alerts/2026/05/web-scraping-in-the-age-of-ai-guidance-for-data-owners-and-scrapers>
- **Why it is here.** It is a dated statement of how one US firm reads the cases a product will otherwise flatten into “public means allowed.”

**What it fixes.** The distinction the alert draws, from Van Buren and from hiQ v. LinkedIn. Accessing a page the public can already open is, on the Ninth Circuit’s reading in hiQ, not “without authorization” under the Computer Fraud and Abuse Act. Bypassing a login is a different case. The contract claim is the one that survived in that litigation: terms that forbid automated collection can be enforced against a party that agreed to them. The alert says terms bind only when they are an enforceable contract. It is US-oriented. It is not a survey of other jurisdictions, and it is not advice to this product.

**What it leaves.** A yes for any particular URL. The grill records the line the user states. It does not derive one from this alert.

### 6. Simon Wardley, Wardley Mapping

- **Who.** Wardley. The book is his, on his site.
- **Date.** The copy fetched 7 December 2026. The passage used is the climatic-pattern chapter. He dates his own learning from 2005 and says he was still learning in 2016. The PDF’s publication date was not a separate line on the pages read.
- **URL.** <https://www.swardleymaps.com/docs/wardley-maps-book.pdf>
- **Why primary.** He defined the pattern.

**What it fixes.** “Everything evolves.” Activities, practices, and mental models move from genesis toward commodity under supply and demand competition. Climatic patterns happen whether or not the firm acts. They can be anticipated and used. They cannot be stopped. A map is a learning tool, redrawn as the landscape moves. Doctrine (“focus on user needs”) is a choice, and the needs themselves differ by landscape. The evolution of a component is a fact about the domain. Watching it is re-reading the map, not scraping a competitor by default.

**What it leaves.** A schedule for redrawing. A later commentary that says “quarterly at minimum” was fetched and not used. The book, on the pages read, does not set that interval.

### 7. Teresa Torres, continuous discovery

- **Who.** Torres, on producttalk.org.
- **Date.** Fetched 7 December 2026. The pages do not carry a single publication date. The book she cites is Continuous Discovery Habits.
- **URL.** <https://www.producttalk.org/adopting-continuous-product-discovery/> and <https://www.producttalk.org/opportunity-solution-trees/>
- **Why primary.** The definition is hers.

**What it fixes.** The domain of customer needs moves, and the team that builds the product is who hears it. Continuous discovery, in her words, is weekly contact with customers, small research activities, in pursuit of an outcome. A research department’s report is not a substitute for that contact. The opportunity space is mapped after a few stories and then revised as further stories arrive. She says every three or four interviews, which at a weekly interview is about every three or four weeks. Those counts are hers.

**What it leaves.** A scraper, a review-site feed, or a social listening post as a stand-in for the conversation. She is not describing those.

### 8. Martin Fowler, event sourcing and bitemporal history

- **Who.** Fowler.
- **Date.** The event-sourcing page and the bitemporal article, fetched 7 December 2026. The bitemporal examples use dates in 2021 as illustration.
- **URL.** <https://martinfowler.com/eaaDev/EventSourcing.html> and <https://martinfowler.com/articles/bitemporal-history.html>
- **Why primary.** He wrote both.

**What it fixes.** The internal half of “aggregate over time.” Event sourcing stores each change as an event kept for the life of the state, so the state at a past time can be rebuilt. Bitemporal history separates actual time (when it was true) from record time (when the system learned it). Record history is append-only. He prefers to avoid bitemporal structure when the domain does not need retroactive correction, because it complicates the system. A current value plus a log of business events is enough for many questions. A current value alone is not a history.

**What it leaves.** Which of this product’s facts need a past. That is the user’s list. A temporal table, which stores successive row states without the business reason, is described by Oskar Dudycz (event-driven.io) as a lighter audit. That page was fetched. It is not Fowler, and it is not a requirement to adopt event sourcing.

### 9. Competitive Intelligence Alliance, the five-step cycle

- **Who.** Alex Walton and Charley Gale, for the Alliance.
- **Date.** 4 August 2025.
- **URL.** <https://www.competitiveintelligencealliance.io/the-competitive-intelligence-cycle/>
- **Why it is here.** A current practitioner statement of the cycle, including the Fuld sentence people use to justify a constant wake.

**What it fixes.** The cycle is orientation, gathering, analysis, reporting, action, then orientation again. Orientation asks what the business already knows, what decision the gathering serves, and which competitors are worth the time. Gathering may be internal (sales, a win/loss conversation, the CRM) or public (a changelog, a help page, a filing, a news alert). Fuld is quoted: gather constantly, because competitors do not wait for the annual plan. The book was not opened. Analysis on that page is often informal. Frameworks (PESTLE, SWOT, VRIO) are offered as optional starters, not as the intelligence. A report that is never actioned is the same as not having collected.

**What it leaves.** A source list. One of their interviews says a competitor with no web presence is normal in some industries, and the substitutes were filings, trade data, and customers. Automation is recommended so that gathering does not consume the analysis. The page does not describe a diff or a baseline.

### 10. Valona Intelligence, continuous monitoring

- **Who.** The vendor. A commercial page.
- **Date.** Published 26 November 2024. Last updated 27 September 2026.
- **URL.** <https://valonaintelligence.com/resources/blog/best-practices-for-competitive-intelligence-monitoring>
- **Why it is here.** It is the clearest current vendor statement that an AI watch still starts from a question, and that coverage is not solved by the model.

**What it fixes.** The chain is business question, then entities and topics, then signals, then evidence. Competitors are one part of the environment. Regulation, customers, technology, and partners are others. One announcement copied by many outlets is one development. A later filing that adds capacity or timing is new evidence, not a duplicate. Monitoring, analysis, and delivery are three questions: what changed, what it means, who needs it. Four dispositions: alert now, include in a recurring brief, trigger a deeper look, retain as context. The output of monitoring is not necessarily an alert. Measures they name are early detection, duplicate noise, missed sources, and whether a finding changed a decision. Volume collected is the measure they reject. An intelligence picture is kept, so the next question does not start from an empty search.

**What it leaves.** A guarantee of coverage. The page says websites block automated crawling, sources sit behind paywalls, and languages and regions differ. AI search does not remove that. The medical-device cadence on the page (immediate alerts, quarterly briefs) is one company’s, not a default.

### 11. Firecrawl, `/monitor`

- **Who.** The vendor.
- **Date.** 27 May 2026.
- **URL.** <https://www.firecrawl.dev/blog/firecrawl-monitoring-launch>
- **Why it is here.** A concrete wake: schedule, snapshot, diff, notify. Ranked below the pages that say who chooses the question.

**What it fixes.** The pipeline is short. A monitor names pages or a site. A scrape runs on a schedule and stores a snapshot. The next check diffs against that snapshot. A signed webhook or an email goes out when the diff is non-empty, with a permalink. Nothing changed means nothing is sent. The user can point the monitor at specific fields. The examples are pricing pages, catalogs, job listings, docs, changelogs, filings, and regulations.

**What it leaves, and the failure it reopens.** “Describe what you want in plain English, and Firecrawl configures the URLs, the logic, and the schedule.” That is a vendor filling the slot. The “up to 90% fewer tokens” figure is the vendor’s. The cadences they list (five minutes, hourly, daily, or a cron) are options on the product, not a recommendation this note copies. The page does not say who may change a price or a public claim when the webhook fires.

### 12. Live Data Playbook, pricing-page diffs

- **Who.** The playbook. No author byline on the page fetched via search. Treated as a vendor method note, not as a standard.
- **Date.** The search fetch did not print a publication date. Read 7 December 2026.
- **URL.** <https://livedataplaybook.com/posts/detecting-pricing-page-changes-across-a-competitor-set>
- **Why it is here.** It states the comparison that makes a price watch a check rather than a page reread.

**What it fixes.** Fetch, then compare, then route. A timestamped structured snapshot is what the next run compares. The schema names plan, price, billing cadence, included features, limits, trial terms, and the call to action. The same fields are used across competitors, under each competitor’s own plan names. A locale and a currency belong in the snapshot, or a regional price looks like a change. A selector breaks when the page is redesigned. A model extraction tolerates the redesign and costs more. The note’s range for that trade is “dozens to hundreds” of pages, not millions. An alert carries the competitor, the URL, the field, the old value, the new value, and the time. A completed fetch is not itself an alert. A log row is written even when nothing changed.

**What it leaves.** Which plans matter. The playbook assumes a pricing page is the object. Many domains have no such page.

### 13. Browseract, agent competitive intelligence

- **Who.** The vendor.
- **Date.** The search fetch did not print a publication date. Read 7 December 2026.
- **URL.** <https://www.browseract.com/blog/ai-agent-competitive-intelligence-live-web-data>
- **Why it is here.** It is the vendor page that keeps the model’s summary on the far side of a deterministic diff, and that requires a person before a public claim changes.

**What it fixes.** Compare typed fields first. Then named sections of text. A screenshot is evidence, and a visual change is not a fact until it is tied to text. The model receives the change, the source, and the business rule. It does not receive the whole history as the thing to interpret. The summary separates what changed, where, whether the source is the primary one, what product or region it touches, who might care, the confidence, and what is still unknown. Materiality is source authority, magnitude, relevance to a decision, confidence, novelty, and urgency. A known high-impact field, such as a price, is a rule. It does not wait for the model to notice. A “no alert” class exists, and most diffs belong in it. The measure is reviewed signals that were useful, not notifications sent. A rejection is stored with a reason: cosmetic, wrong region, an experiment, a duplicate, a bad extraction, immaterial wording. A public comparison page is not rewritten from one detection.

**What it leaves.** The rules themselves. The page describes the shape. The product fills the fields.

## Where this sits against the digest

The Observe step reviews slice resolution, line churn, defects after production, time at the spec gate, attempts to weaken an example, and verifier rejects. Those are signals about the harness. A price, a filing, a customer story, and a component’s stage are signals about the domain. Mixing them makes a market move look like a failed build, or a failed build look like news.

Topic 14 already allows a clock, written in the decision log, to start a run. A domain watch may be that clock, or a wake when a named field differs from the stored value. The start is not the acceptance. Intent, a price the product charges, a public claim, and accepted behavior change when a person accepts the change. Until then the row is evidence.

A repeated miss inside the harness becomes a check, by the rule already in the digest. A repeated miss of the domain is a watch the person did not name, or a source that was empty. The remedy is to add the question or to record the gap. It is not a tighter prompt.

## What the grill asks

One decision, in two places, because the domain and the dial are different questions.

In cluster B the person names which movements would change a decision they have already accepted. Each named movement is a candidate. Prices, public pages, other companies, new products, regulation, the product’s own history, and conversations with customers are examples. They are not installed. An unnamed movement stays `unset`.

Topic 18 asks the dial for each candidate they kept. The digest stance, the looser end, and the stricter end are written there. A cadence, a URL, a competitor, and a threshold stay `unset` until that person names them. SCIP’s line and the contract-versus-statute split are stated so the suggestion can point at them. Neither is copied in as the product’s rule.

## What this note does not install

No crawler, no cron, no vendor account, no default competitor set, no default interval, no rewrite of Observe, no fifth workflow line, and no permission to fetch a page because it is public. The legal line is a field the user fills. While it is `unset`, an agent fetch of a source they did not name does not start.

## Also read, not ranked

- The US Forest Service general technical report on horizon scanning. It summarizes Day and Schoemaker’s 2006 book as five stages and quotes their warning that a scope can be too narrow or too wide. The 2019 article is the later text by the same authors. The report was not used as a rule.
- Herring’s paper, beyond the abstract. The slide deck and the Umbrex summary supplied the interview questions. They are labeled secondary above.
- Fuld, *The New Competitor Intelligence*. Quoted by the Alliance page. Not opened.
- A second Day and Schoemaker paper, Long Range Planning, 2004, “Peripheral Vision.” Citation only.
- Dudycz on temporal tables versus event sourcing. Fetched. Used only as the nearby lighter mechanism, not as a requirement.
- A RoadmapOne commentary that a Wardley map should be redrawn at least quarterly. Not Wardley. Not used.
- Kompense’s compliance guide and a training-vendor scenario about terms of service. They repeat the public-versus-login line. SCIP and the Ropes & Gray alert are the pages cited instead.
- MarketGeist’s 2025 best-practices post, from a search snippet: tiered competitors and a daily, weekly, monthly, quarterly stack. Not fetched in full. The tiers are that vendor’s. They are not a default.

## Rejected

- A constant wake defined as “scrape the relevant sites.” Constancy in these pages is gathering against a question. The machine, where a page describes one, is a schedule plus a stored snapshot plus a diff.
- Treating Firecrawl’s plain-English setup as the digest. The person names the watch. A vendor that invents the URLs from a sentence has already answered.
- Installing Torres’s week, the toolkit’s scan-per-week, Day and Schoemaker’s three-to-five-year frame, Valona’s quarter, or Firecrawl’s five minutes. Each is an anecdote or a product option.
- Using event sourcing as the way to watch a competitor. It is the memory of this product’s own state.
- Using a customer conversation as a license to collect a person’s private data, a password, or a discarded confidential file. SCIP’s page is why that is out.
- Collapsing observation and interpretation into one model pass, then editing intent, a price, or a public page from the result.
- Adding the domain watch to the Observe scoreboard. The two reads answer different questions.
