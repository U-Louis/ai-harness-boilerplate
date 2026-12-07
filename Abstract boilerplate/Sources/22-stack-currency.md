# Stack currency

Source dossier. Research date: 7 December 2026. Read against the gardener in [Abstract-boilerplate.md](<../Digest/Abstract-boilerplate.md>), the named-dependency rule in §10, the trusted-robot sentence in §14, and `19-security-testing.md`. The digest was not rewritten from this note. Advisory matching, KEV, EPSS, and the SBOM register stay in note 19. This note is the standing watch around them: support horizon, deprecation, abandonment, and the question of a better package. The question sits in the grill basis as dial topic 20.

Pages below were fetched in full unless a claim is marked as an API sample or as an already-digested note. “Primary” means the organization that owns the practice wrote the page.

## The answer

A stack watch is four questions. Two of them can fail a run. Two of them are a proposal a person accepts. One job called “keep everything current” mixes them, and the sources disagree about what “current” means.

1. **Does a published advisory match a version we ship?** Already digested. SSDF `RV.1` is the ongoing watch. Note 19 is the scanner, the register, KEV, and EPSS. GitHub’s security update moves the dependency to the minimum version that includes the fix. A green scan last week is not a property of the tree today.
2. **Is this product cycle still inside the support horizon its publisher named?** The runtime, the framework, the database, the OS. Google’s third-party rule is to keep the library within upstream’s support horizon. endoflife.date is an aggregation of those dates, with separate fields for LTS, end of life, and “still maintained.” A failed horizon is a migration slice. A lockfile bump does not answer it.
3. **Is a newer release available inside the line we already accepted, or has the registry marked the package deprecated or abandoned?** An updater bot opens the pull request on a clock. Semantic Versioning says a patch or a minor is compatible only when the publisher followed the spec, and a `0.y.z` release may change anything. The bot’s own pages tell it to wait a few days before treating a brand-new release as a version update. Abandonment is a flag on the dashboard. It is not a merge.
4. **Would another package, or another technology, do this job better?** OpenSSF’s evaluation guide is the list to run before adding a dependency, and again when a package looks abandoned. Thoughtworks’ Technology Radar is a twice-yearly opinion of people who have used the thing, with rings that fade when nothing new is worth saying. The guide’s own last row is to avoid choosing it because a large company uses it or because it is the latest fashion. This question re-enters as intent. The gardener, whose done-means is that behavior stayed the same, cannot absorb it.

The wake is a clock. The improvement is a person. That split is the one this digest already uses for the gardener, and the one the user of this note asked to keep. An updater that merges its own pull request is a published alternative. This digest has not granted it: §14 names Dependabot as the example of a trusted robot SLSA would allow, and withholds that exception.

The coding agent drafts the classification and the brief. The updater bot, not the model, opens the mechanical pull request, because the bot is built to edit a lockfile. The model does not pick the replacement, does not merge, and does not start from the clock. A person assigns it once a row has been accepted.

## Ranked sources

Ranked by how directly the page says who watches, what is watched, and who is allowed to change the tree.

### 1. Google, `//third_party` owners’ and users’ responsibilities

- **Org.** Google Open Source. The page says it is a public mirror of a subset of internal documentation.
- **Date.** Last updated 2026-11-18 UTC. Fetched 7 December 2026.
- **URL.** <https://opensource.google/documentation/reference/thirdparty/responsibilities>
- **Why primary.** This is the owner contract. It is the closest page to “the person accountable for the stack keeps watching it.”
- **What it requires of an owner.** Follow the security policy. Monitor upstream for vulnerabilities. Patch in response to notifications, in a timely manner. Keep the library within the upstream support horizon. Unmaintained or unsupported versions are not acceptable except by special exception. Accept approved maintenance changes. If you stop owning it, hand it to someone else. If nobody will own it, delete it.
- **What it requires of a user.** Using the library includes spending time to make the codebase work with newer versions. Tests should break visibly when an incoming update is incompatible. The page’s default is that a working upgrade can be submitted with 30 days’ notice. More time needs a temporary exception to the one-version rule. The page calls that time “a non-negotiable part of the contract of using open source.”
- **What it does not do.** It does not name a scanner, a CVSS cutoff, or a cadence. “Timely” is the organization’s word. The 30 days and the two-month compliance window later on the same page are Google’s.

### 2. European Commission, Cyber Resilience Act summary, with BSI’s reprint of Annex I

- **Org.** European Commission, “The Cyber Resilience Act — Summary of the legislative text.” The vulnerability-handling sentences quoted from the regulation are the reprint in BSI TR-03183-1, version 1.0.0, a living document. The PDF header prints 31.07.2026. The changelog row prints publication on 2025-07-31. This note does not resolve that. Fetched 7 December 2026.
- **URLs.** <https://digital-strategy.ec.europa.eu/en/policies/cra-summary> and <https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Publications/TechGuidelines/TR03183/BSI-TR-03183-1_v1_0_0.pdf>
- **Why primary.** The regulation is the obligation that turns “we should watch” into a duty for a manufacturer who places a product with digital elements on the Union market. The Commission page is the institution’s own summary. BSI reprints the Annex the summary points at.
- **What the Commission page says.** The regulation entered into force on 10 December 2024. Reporting of actively exploited vulnerabilities and severe incidents (Article 14) applies from 11 September 2026. The main obligations apply from 11 December 2027. A manufacturer who integrates third-party components exercises due diligence so those components do not compromise the product. The manufacturer sets a support period, states its end as a month and a year at purchase, and handles vulnerabilities of the product through that period. Reporting deadlines on the same page: an early warning within 24 hours, a notification within 72 hours, a final report for an actively exploited vulnerability no later than 14 days after a corrective measure is available.
- **What BSI reprints from Annex I, Part II.** Identify and document vulnerabilities and components, including a software bill of materials in a commonly used machine-readable format covering at least the top-level dependencies. In relation to the risks, address and remediate vulnerabilities without delay, including by providing security updates. Where technically feasible, new security updates are provided separately from functionality updates. BSI’s own commentary on the post-market duty: monitor throughout the support period, and the support period is generally at least five years unless that duration is not appropriate for the product. Those durations are the regulation’s and BSI’s. This note does not decide whether a given repository is in scope.

### 3. GitHub, Dependabot version updates and the supply-chain split

- **Org.** GitHub.
- **Date.** Living docs. Fetched 7 December 2026.
- **URLs.** <https://docs.github.com/en/code-security/concepts/supply-chain-security/supply-chain-security>, <https://docs.github.com/en/code-security/concepts/supply-chain-security/dependabot-version-updates>, <https://docs.github.com/en/code-security/concepts/supply-chain-security/dependabot-security-updates>
- **Why primary.** The page that separates a security update from a currency update, and that states the cooldown.
- **The split.** A security update is triggered by an alert. It moves the dependency to the minimum version that resolves the known vulnerability. It does not follow the schedule in `dependabot.yml`, and the default cooldown does not apply to it. A version update requires `dependabot.yml`, runs on the schedule in that file, and moves the dependency to the latest version that matches the configuration, vulnerability or not. The version-update page says you check that tests pass, review the changelog in the pull request, and then merge it.
- **Cooldown.** By default, a version update waits 3 days after the release. The page’s reason: give the release time to stabilize. Security updates are exempt. The 3 days is GitHub’s default, not a bar this note installs.
- **The wake can go quiet.** When maintainers stop interacting with Dependabot pull requests, Dependabot pauses updates and says so. A clock that nobody reads stops being a clock.

### 4. Mend Renovate, dashboard, schedule, automerge, abandonment, release age

- **Org.** Mend, Renovate documentation. The fetched pages say they correspond to Renovate 45.18.1.
- **Date.** Fetched 7 December 2026.
- **URLs.** <https://docs.renovatebot.com/key-concepts/dashboard/>, <https://docs.renovatebot.com/key-concepts/scheduling/>, <https://docs.renovatebot.com/key-concepts/automerge/>, <https://docs.renovatebot.com/configuration-options/>
- **Why primary.** The other updater, and the one that writes the dashboard, the deprecation warning, and the abandonment flag on one issue.
- **Dashboard.** An issue listing pending, closed, and failed updates. Deprecation: packages the registry flags as deprecated, and packages with a community-sourced replacement, are called out at the top. Closed pull requests stay visible so a postponed major can be reopened. Approval before a pull request exists can be required for everything, for majors, or for named packages. Vulnerability remediation pull requests are still created immediately. The same page advises against requiring approval for every update, because the dashboard then has to be read often and “out of sight means out of mind.”
- **Abandonment.** `abandonments:recommended`, included in `config:best-practices`, sets `abandonmentThreshold` to 1 year, with community overrides for packages that look quiet and are still maintained. A package is `isAbandoned` when its most recent release plus that duration is in the past. The flag is a dashboard section. The 1 year is Renovate’s preset.
- **Schedule.** The process runs when its administrator runs it. Repository config can only narrow which dependencies are considered on that run. It cannot make the process run sooner than the administrator’s clock. Schedules are at least an hour. They are not a minute.
- **Automerge.** Renovate waits for required tests. It merges one branch per target per run. The maintainers’ recommendation: enable automerge where a person would have pressed merge anyway, often for dev-dependencies and for non-major updates of packages at `1.0.0` or above, and keep it off where someone wants to read the changelog. Lockfile maintenance, which refreshes the lockfile inside the existing constraints, is described as the lowest-risk automerge. `minimumReleaseAge` holds a version update until the release timestamp is old enough. The npm example on the option page is 3 days, because a package less than 72 hours old can still be unpublished. Security-alert scheduling is a separate object and, on the configuration page fetched, defaults to an empty schedule, so an alert is not held for the ordinary window.
- **What automerge still needs.** Passing checks. Renovate on the list of actors allowed to merge. If reviews are required, a bypass for that actor, or a helper that approves. Branch protection that forbids the push defeats `automergeType=branch`. The digest’s forge rules are exactly those obstacles, on purpose.

### 5. Semantic Versioning 2.0.0

- **Org.** The specification authored by Tom Preston-Werner.
- **URL.** <https://semver.org/>
- **Why primary.** The meaning an updater assumes when it treats a minor as safe.
- **The rules that bind an update policy.** MAJOR breaks the public API. MINOR adds compatible behavior, and is the increment used when something public is deprecated. PATCH is a compatible fix. Once a version is released, its contents are not modified. Major version zero (`0.y.z`) is initial development: anything may change, and the public API should not be treated as stable. Deprecation is announced in a minor, and removal waits for a later major, with at least one minor in between.
- **The limit the spec states itself.** “The real world is a messy place.” A publisher can ship a break in a patch. The FAQ’s remedy is a new release that restores the contract, not an edit of the version already published. An updater that equates “minor” with “behavior unchanged” is trusting the publisher.

### 6. Titus Winters, *Software Engineering at Google*, chapter 21

- **Org.** Google. Winters wrote the chapter. The book is edited by Winters, Tom Manshreck, and Hyrum Wright.
- **Date.** The O’Reilly record says March 2020. The HTML fetched is the public Abseil copy, read 7 December 2026.
- **URL.** <https://abseil.io/resources/swe-book/html/ch21.html>
- **Why primary.** The chapter on managing code the organization does not control. It is why “add the package” and “keep the package” are different problems.
- **Claims used here.** Prefer a source-control problem over a dependency-management problem when the organization can take that choice: inside one organization, a change is visible and the tests can run. External code changes without coordinating with you. Semantic Versioning is the de facto scheme, and Winters states the usual reading: major may break, minor should not, patch is the low-risk fix. A dependency that has been stable for years can still be the one that must move, because a security fix, or a dependency of that dependency, forces the network. “I got it to work” and “this is working in a supported fashion” are different states. The chapter’s caution, which this note keeps, is that a policy of constant upgrade has a cost, and a policy of never upgrading is the model that becomes false over a long enough life. He does not publish the day on which a project must switch.

### 7. OpenSSF, Concise Guide for Evaluating Open Source Software

- **Org.** OpenSSF Best Practices Working Group.
- **Date.** The page heading says 2025-03-28. The version history says the structure was refactored on 2025-04-23. Fetched 7 December 2026.
- **URL.** <https://best.openssf.org/Concise-Guide-for-Evaluating-Open-Source-Software.html>
- **Why primary.** The list for question 4, and for the moment a new dependency is proposed. The page says the tools it names are examples, and that a good project may score badly on some rows.
- **Rows that a wake can reuse.** Can the dependency be avoided? Is this the authentic package, not a typosquat or a fork? Has there been activity and a release in the previous 12 months? More than one maintainer is better, and many widely used projects have one. Is there a vulnerability-reporting path, and does the project ship fixes for older releases or keep an LTS line? Are known important vulnerabilities absent from the version you would take? Does the API stay stable enough that you can move when a fix arrives? Is the license a widely used OSI license? Is it actually a fit, rather than a fashion?
- **Rows a scanner will not close.** Secure defaults, an assurance case, a reading of recent commits for malicious changes, a sandbox run. The page sends the reader to deps.dev for Scorecard and known vulnerabilities. Those are inputs to a person.

### 8. Thoughtworks Technology Radar FAQ

- **Org.** Thoughtworks.
- **Date.** Living page. Fetched 7 December 2026. The rings on this page are Adopt, Trial, Assess, and Caution.
- **URL.** <https://www.thoughtworks.com/radar/faq>
- **Why primary.** The published form of “is there something better,” and the page that says what that form is not.
- **What it is.** A twice-yearly snapshot from Thoughtworks’ own project work. It is not a market survey, and the FAQ says it is not a list of approved technologies. Blips that do not move fade. Archived write-ups are not kept current. Trial requires that they have used it in production. Adopt means they think it would be a poor choice, in the right context, to do without it. Caution means they have had a bad experience, or they think the industry is misusing it. The “how do I keep up” answer is to start from Adopt and from Caution, and to treat Assess as the last priority.
- **What it refuses.** A blip is not a fitness function. Two readers can disagree, and the FAQ says the board argues about the ring. A radar entry does not fail a build. An organization that copies the rings still has a meeting and a paragraph per blip. The companion essay “How to create your enterprise technology radar” (6 March 2024, <https://www.thoughtworks.com/insights/blog/technology-strategy/how-to-create-your-enterprise-technology-radar>) describes that meeting. Hold, in that essay, means do not start new work on it. It does not mean delete it this week.

### 9. endoflife.date

- **Org.** endoflife.date.
- **Date.** Homepage fetched 7 December 2026. API samples below are the v1 JSON returned the same day.
- **URL.** <https://endoflife.date/> and `https://endoflife.date/api/v1/products/{product}`
- **Why primary.** The public aggregation a clock can query. It is not the vendor’s page.
- **What the site says.** End-of-life and support dates are badly presented, so the site aggregates them and exposes an API. The API changelog (<https://github.com/endoflife-date/endoflife.date/blob/master/CHANGELOG_API.md>) describes v1 as the current shape: `isLts` and `ltsFrom`, `isEoas` and `eoasFrom`, `isEol` and `eolFrom`, `isEoes` and `eoesFrom`, plus a computed `isMaintained`. v0 remains documented there as the older array.
- **A sample, so the fields are not collapsed.** OpenSSL 3.0, in the v1 payload whose `generated_at` was 2026-12-01: `isLts` true, `isEol` true, `eolFrom` 2026-09-07, `isMaintained` true. The same payload’s OpenSSL 3.5: `isLts` true, `isEol` false, `eolFrom` 2030-04-08, `isMaintained` true. LTS, end of life, and still-maintained are three answers. A check that fails on `isEol` alone fails a cycle the same payload still calls maintained. The product page is where that word is defined, and a maintainer note on the project’s discussion #4890 (25 March 2024) already said the support level behind each date varies by product.

### 10. OpenSSF Scorecard, the two checks that look like this watch

- **Org.** OpenSSF.
- **Date.** `docs/checks.md` on the default branch. Fetched 7 December 2026.
- **URL.** <https://github.com/ossf/scorecard/blob/main/docs/checks.md>
- **Why it is last.** It is a signal about a dependency you might take. It is a weak signal about whether your own watch is real.
- **Dependency-Update-Tool.** Looks for a Dependabot or Renovate config. The page says the check can see that the tool is enabled, and cannot see that it runs or that its pull requests are merged. A project that updates some other way can score low. A low score is not proof of risk.
- **Maintained.** Archived is the lowest score. At least one commit a week across the previous 90 days is the highest. The page’s own caveat: a small finished library may not need that traffic, and the reader has to judge. Projects younger than 90 days are not scored.

Böckeler’s placement rule is already in `09-quality-gates.md`: a slow drift sensor runs on a cadence, outside the change. This watch is that sensor. A prompt that says “remember to update” is the guide she says does not tell you whether the rule held.

## Four questions, one clock

| Question | Evidence a second person can check | What the clock emits | Who changes the product |
| --- | --- | --- | --- |
| Advisory matches a shipped version | The advisory identifier and the locked version. Note 19. KEV and EPSS reorder. They do not, by themselves, fail a build | A security-update pull request to the minimum fixed version, or a row when no fixed version exists | A person, under this digest. The pull request is the bot’s |
| Product cycle outside the horizon the constitution named | `eolFrom` / `isEol` / `isMaintained` for a product id the constitution lists, read against that product’s own definition of the field | A migration proposal. The row names the cycle, the date, and the field | A person, as a slice. Behavior and the platform may change |
| Newer release inside the accepted line, or registry deprecation, or abandonment | The version diff, the SemVer component that moved, the registry deprecation flag, `isAbandoned` under the threshold the updater was given | A pull request for the version bump. A dashboard warning for deprecation or abandonment | A person merges or closes the bump. Closing it leaves the row visible. Deprecation and abandonment do not merge themselves |
| A different package or technology would do this better | A short brief: what we use, the job it does, the candidate, the OpenSSF rows that were checked, the reason it might be fashion | A note. No pull request | A person, at intent. Ask-first already covers a new dependency. The gardener does not take this row |

The clock is one schedule. The exits are three. A compatible bump stays on the gardener’s rule: behavior unchanged, and, in this digest, not auto-merged. A horizon break, a major, or a removal of something the publisher deprecated is a slice with a spec, because SemVer’s major is the publisher saying the public API changed. A replacement is intent, because the mechanism changes.

“Latest” is not one of the rows. Dependabot’s version update aims at latest. Dependabot’s security update aims at the minimum fix. Google’s rule aims at the support horizon. Renovate’s release-age hold aims at not being first. A policy that always takes latest fails the cooldown and can walk onto a major. A policy that never moves fails the horizon and `RV.1`.

## What can fail a run

A bar here is the same shape as the rest of the digest: a measure, a place, and a fail. A sentence cannot be that bar.

**Can fail, once the constitution names the inputs.** A locked version matches an advisory the scanner was told to read (note 19). A product id the constitution lists is past the field the constitution named (`isEol`, or `isMaintained` false, or a date the steward wrote). A new direct dependency appears in the change and the spec does not name it (§10 already stops the slice). The registry marks a package deprecated and the change adds it.

**Reports, and does not block.** Abandonment. A minor or a patch is available. Scorecard’s aggregate. A Thoughtworks ring. “A blog says the other library is faster.” A raw count of CVEs. Note 18 already records CISA’s refusal to treat that count as a score, because a rising count can be the testing program starting to work. OpenSSL’s sample is why `isEol` is not installed as a universal fail: the same payload can say end of life and still maintained.

**Absent until a command exists.** endoflife.date queried for the named product ids, the updater’s run, and the advisory scanner from note 19. Each failure line says what to do: open the migration slice, or record the exception; merge or close the bump; do not add the deprecated package. A line that only says a violation was detected leaves the sensor absent, which is the digest’s rule.

While `supported-products` is unset, the horizon check has nothing to read. The release does not claim “we ship on supported versions.” The advisory scan is a separate command. Unset there means that scan does not start either.

## What the agent does

On the clock, a read-only pass:

- Reads the manifests, the lockfiles, and the product cycles the constitution names. A detector’s guess about which runtime the repository “probably” uses is not that list.
- Classifies each finding into the four rows. A major is not filed as a gardener bump because the tests might pass.
- Writes a brief a person can read in one sitting: the current pin, the candidate pin, which SemVer component moved, the advisory identifiers, the horizon dates and the field they came from, the deprecation or abandonment flag, and the OpenSSF rows that were actually checked. A row with no source is a rumour.
- Leaves the pull request to the updater bot when the row is a bump or a minimum security fix. The model does not hand-edit a lockfile to “help.”
- Stops after the brief when the row is a replacement or a horizon break.

A person then merges, closes, or accepts a slice. Accepting a slice is the existing spec gate. The agent that implements it is a later session, assigned by that person.

## What the agent refuses

- Merging the updater’s pull request, or adding the updater to the forge bypass list, unless the constitution has granted that actor. That grant is the SLSA trusted-robot departure §14 has not taken.
- Treating “latest,” a Scorecard number, or a radar ring as a failing check.
- Opening a pull request that replaces a package because a candidate looked better.
- Collapsing `isLts`, `isEol`, and `isMaintained` into one boolean.
- Starting itself from the clock. Topic 14 already allows a clock written in the decision log to start a job. The job that calls the model does not hold the token that writes the default branch. The updater bot is that clock’s writer of pull requests. The coding agent is not.
- Waiving an advisory because the bump is inconvenient. The waiver is the steward’s, on a recorded exception, and note 19’s ordering still applies: KEV first.
- Editing the constitution’s product list from the wake. Adding a product, or dropping one, is a decision.

## Where this would sit

No new stage on the slice line. The slice line already stops an unnamed new dependency. This watch is the other direction: the dependencies already in the tree, looked at when no feature is in progress.

The digest’s gardener scans for a second logging shape, a weak grade, docs that disagree with the code, and banned patterns. Each cleanup is a slice, behavior stays green, and a behavior change goes back through the spec gate. OpenAI automerges small cleanup pull requests. This gardener does not. A compatible dependency bump belongs to that gardener. A horizon migration and a replacement do not, because they are not “behavior unchanged.”

On the dial, the suggestion that matches the pages and the request is:

- **Automation.** The clock runs unattended. The updater bot opens the bump and the minimum security fix. The agent drafts the brief and the classification. The agent does not execute the replacement or the migration until a person has accepted the slice.
- **Human.** A person merges or closes every bump. A person accepts every migration and every replacement. “Does not look” is the failure Dependabot documents: the bot pauses, and the tree goes quiet while advisories keep arriving.
- **Quality.** The failing bars are the ones in the table above, and only after the product list and the scanner command exist. “Better” stays unset. It has no measure two readers must share.
- **Restriction.** A new dependency, including a replacement, stays ask-first. An EOL cycle of a named product asks first, as a slice, and does not ship as a silent bump. Automerge of the updater is the looser published end: Renovate’s maintainers recommend it where a person would have merged anyway, tests are required, and SLSA’s path is an explicit trusted-robot exception. Taking that end reopens the case §14 closed. The stricter end is approval on the dashboard before any pull request, including patches. Renovate’s own page says that end gets forgotten, while still recommending it for majors.

The looser end’s failure mode is a break that SemVer called a patch, or a release that was unpublished inside the cooldown window, landing with no person. The stricter end’s failure mode is a known fix sitting in a checkbox nobody opens. The middle, which is the suggestion, spends the person on the merge and spends the clock on the noticing.

A twice-yearly reading of question 4 is Thoughtworks’ meeting, not a number this note copies into a field. The decision log is where a date would be written before that session is allowed to start. Until a date is written, the replacement brief does not start on its own. The advisory clock and the updater clock do, because those are the watches `RV.1` and the updater docs already describe, and they emit a pull request or a row rather than a redesign.

## What the grill asks

Cluster C records the product cycles, the way it records the framework. Each product id and the field that fails are named by the person, or they stay `unset`. A detector’s guess about the runtime is not that list. While `supported-products` is unset, the horizon check does not start, and the release does not claim that the stack is on supported versions.

Topic 20 asks the dial. The digest stance, the looser end, and the stricter end are the suggestion above. A cooldown, an abandonment threshold, and a patch window stay `unset` until that person names them. This watch is not a workflow line.

## Conflicts

**Automerge.** Renovate recommends it for non-major updates when tests pass. This digest’s gardener does not automerge, and §14 does not grant the trusted-robot exception. Both are published. The suggestion keeps the digest’s end. A repository that wants the other end records it as a departure and names the bot as the actor the forge allows.

**Three meanings of update.** Minimum fixed version, latest inside the schedule, and “still inside the support horizon” are different targets. A single “update everything” preset takes the second and can violate the first’s caution and the third’s boundary.

**LTS is not a pass.** The OpenSSL sample is LTS, end of life, and still maintained, in one payload. A constitution that says “use LTS” still has to say which date fails.

**The config file is not the watch.** Scorecard scores the presence of the updater config. Dependabot pauses when people stop merging. The signal a person can trust is a recent merged bump or a recent closed row with a reason, not the existence of `dependabot.yml`.

**endoflife.date is a copy.** The vendor decides what the date means. The API can be wrong, late, or using a field the product defines oddly. A release gate quotes the field and the `generated_at` it read. It does not quote the homepage’s word “supported” as if every product used it the same way.

**Question 4 feels urgent and is the least checkable.** The OpenSSF guide and the Radar both say fashion is a known way to pick badly. An agent that is good at writing a comparison is also good at making a weak candidate sound decided. The brief lists the rows it checked. The acceptance stays with the person who already accepts intent.

## What this note does not install

No CVSS cutoff. No “patch within N days.” Google’s 30 days, GitHub’s 3-day cooldown, Renovate’s 1-year abandonment preset, OpenSSF’s 12-month activity example, BSI’s general five-year support period, and the regulation’s 24-hour and 72-hour reporting clocks stay their numbers. A harness field that needs a duration stays unset until someone fills it.

No claim that a given product is in scope for the Cyber Resilience Act. No new merge right for the coding agent. No rewrite of §10 or of the gardener. Note 19 remains the page for how an advisory is detected and ordered.
