# How we test that an application is secure

Source dossier. Research date: 26 November 2026. Read against [§10](<../Digest/Abstract-boilerplate.md>) and [§13](<../Digest/Abstract-boilerplate.md>) of `Abstract-boilerplate.md`. On 31 December 2026 the placement of secret scanning, SCA, SAST, and DAST was carried into §10, §11, §13, and §14. The rest of this note was not. How the application is secured in the first place is `18-securing-an-application.md`. The pass/fail product list remains `08-quality-attributes.md`. Who may block a merge on a noisy check remains `09-quality-gates.md`.

Pages below were fetched in full unless a claim is marked as a vendor’s own sentence or as a run this dossier did not repeat. “Primary” means the project or the agency wrote the page.

## The answer

Security testing is several activities on different clocks, and a green run is the result of one of them. OWASP’s web security testing framework, retrieved 26 November 2026, names six activities and refuses a single sequence. NIST SSDF 1.1 says the organization decides, on risk, whether a change gets code review and executable security tests, and then performs the ones it selected. The list those tests are trying to satisfy is ASVS, at the level the constitution chose, one requirement ending in pass or fail.

Automated tools cover the known-pattern slice: a code pattern, a dependency with a published advisory, a secret in a file, a misconfiguration in infrastructure code, a risky CI workflow, and a request against a running application the tester is allowed to hit. Authorization and business rules fail when an allow or a deny from the spec is missing or wrong. That is the critical-path row §10 already has. An agent that writes an exploit as a test has produced a lead. The lead becomes an oracle when a different context accepts an expected value that came from the spec, which is the rule in `11-testing.md`.

## Ranked method sources

### 1. OWASP Web Security Testing Framework

- **Org.** OWASP Web Security Testing Guide, a flagship project. The page warns that “latest” changes often.
- **Date.** Retrieved 26 November 2026.
- **URL.** <https://wstg.owasp.org/latest/03-The_OWASP_Testing_Framework/0-The_Web_Security_Testing_Framework/>
- **Why primary.** The current OWASP statement of where security testing happens. It replaces the picture of a pentest as a phase at the end.
- **The six activities.** Requirements and policy, with ASVS and the cheat-sheet series as the reference controls. Design, architecture, and threat modeling, including a pass when the architecture changes and a smaller pass on a work item; the page names OWASP Threat Dragon and pytm as aids, and STRIDE as one prompt. Code review together with SAST, secret scanning, and SCA, aimed at the IDE, a pre-commit hook, and the pipeline on every commit or pull request. Dynamic and penetration testing of the running application, including a configuration review, aimed at staging or production, on demand or on a schedule, by insiders, a consultant, or a bug-bounty program. CI gates: SAST, SCA, and secrets at build time; DAST and image or IaC scanning in staging; a sign-off and a threshold before release. Continuous and crowd-sourced testing: monitoring, a later re-run, and external researchers.
- **What the page refuses.** There is no fixed order and no obligation to start every activity on day one. A fast team may start with review and SAST in CI. A team of many services may start with threat modeling. A cloud deploy may start with IaC. An API product may start with API testing. Sensitive data may start with classification and the requirements. A pentest that finds a business-logic hole is supposed to go back into the threat model. The page points at SAMM and SSDF for how to scale, and at its own introduction for cost. This dossier did not fetch that introduction, and did not fetch Appendix B’s tool list or Appendix G’s pentest methods as full pages. Tools named on the framework page itself, and not re-read at the vendor, are recorded below as names only.

### 2. NIST SSDF 1.1, the testing tasks

- **Org.** NIST. Full citation and the four groups are in `18-securing-an-application.md`.
- **URL.** <https://nvlpubs.nist.gov/nistpubs/specialpublications/NIST.SP.800-218.pdf>
- **The tasks that govern a test.** `PW.7.1` decides whether code review or analysis applies to the change. `PW.7.2` performs it. `PW.8.1` decides whether executable testing applies. `PW.8.2` scopes it, designs it, and runs it. The first notional example under `PW.8.2` is functional testing of security features. `PW.4.4` verifies acquired software, including a recurring check of published vulnerabilities, and points at `PW.7` and `PW.8` for reviewing the code. `RV.1` keeps gathering public reports and points at the same two practices for what the toolchain re-runs. The examples are notional. A tool that exists is not a practice the SSDF requires.

### 3. OWASP ASVS 5.0.0

- **Already digested** in `08-quality-attributes.md` and applied in §10. Repeated here only as the contract the tests serve.
- **The sentence that matters for tooling.** ASVS specifies product outcomes and does not prescribe the CI pipeline. A scanner finding is evidence toward a requirement when someone can point at the requirement id. A finding with no requirement, and a requirement with no check, are both open. The release row is the full level, pass or fail per requirement. It does not replace the every-change row or the critical-path row.

### 4. Google, static analysis as a gate

- **Already digested** as chapter 20 of *Software Engineering at Google* in `09-quality-gates.md` (Caitlin Sadowski, 2020, <https://abseil.io/resources/swe-book/html/ch20.html>). Not re-fetched today.
- **The sentence that decides which security tool may block.** A finding developers can ignore is not a gate. A blocking check is fast and reliable. A compiler-grade check is actionable, has no effective false positive, and is about correctness. Existing violations are fixed or suppressed, then the check turns on, so a new rule does not fail unrelated work. A security scanner with a wide default ruleset fails that test on the day it is installed. It can still run and report. It blocks when the rule that fires has earned the same trust as a type error.

### 5. FIRST, Exploit Prediction Scoring System

- **Org.** FIRST.
- **Date.** Fetched 26 November 2026. The page describes the current model and does not pin a model version in the text read here.
- **URL.** <https://www.first.org/epss/>
- **What it is.** A machine-learning estimate of the probability that a published CVE will be exploited in the wild in the next 30 days. The score is a probability from 0 to 1, with a percentile, published daily, free as CSV, API, and a Git repository. FIRST’s claim is that this offsets a judgment of severity with observed exploitation. The methodology, the calibration, and the misuses live on linked pages this dossier did not open.
- **How it ranks work.** EPSS orders known CVE findings. It does not find them, and it does not score a missing authorization check, a secret, or a logic bug that has no CVE. A high CVSS and a low EPSS can both be true. The page tells the reader to combine EPSS with CVSS and with the KEV catalog. A threshold is a local policy. This note does not install one.

### 6. CISA Known Exploited Vulnerabilities catalog

- **Org.** CISA.
- **Date.** Fetched 26 November 2026. The page says it was updated to reference Binding Operational Directive 26-04, issued 10 June 2026.
- **URL.** <https://www.cisa.gov/known-exploited-vulnerabilities>
- **What it is.** CISA’s list of vulnerabilities with reliable evidence of exploitation in the wild. Three gates for inclusion: a CVE id, reliable evidence of active exploitation, and a clear remediation such as a vendor update or removal of an end-of-life product. Active exploitation includes attempts that failed because the target was not vulnerable. A public proof of concept is not, by itself, inclusion. Scanning is not inclusion. Research is not inclusion.
- **Who must act.** Federal civilian executive branch agencies remediate KEV entries on the timelines in BOD 26-04. Everyone else is recommended to treat the catalog as an input to prioritization, including SSVC, which the page names. The catalog is the RV practice in SSDF made concrete: a vulnerability the agency has already seen used moves ahead of one that only has a score.

## What each class of check can fail

| Class | Fails the build when | Stays silent about | Clock |
| --- | --- | --- | --- |
| Secret scan | A known credential pattern is in the files, or in git history if the tool was asked to read history | A secret the pattern does not match; a token printed only at runtime | Every change. The digest already requires a push block and a pipeline scan, because forge push protection skips large agent diffs. |
| SCA | A dependency version matches a published advisory | A vulnerable package with no advisory yet; a safe version used unsafely; application code | Every change for a newly named dependency. Again whenever the advisory lists update (SSDF `RV.1`). |
| SAST | Source matches a rule, or a data-flow query, for a known code defect | A rule the pack does not contain; an authorization rule that is local business logic; a bug that appears only when the service runs | Every change only for rules that meet the Google gate. The rest report. |
| IaC and CI scan | A configuration or a workflow matches a known risky shape | The application’s allow function; a cluster setting that is not in the repository | The change that edits that file. |
| DAST and template scan | A running application responds in a way a check defines as vulnerable | Code that is not reachable from the crawled routes; a check the template set does not include; anything the scanner was not allowed to hit | Staging, on a schedule and before release. Not on the authoring keystroke. |
| Requirements tests | An allow, a deny, or a security feature from the spec comes out wrong | A threat nobody wrote down | The critical-path diff, and the release level. |
| Manual pentest and bug bounty | A person reaches a behavior the automated rows missed, especially business logic | Whatever the engagement’s time box did not touch | The WSTG cadence: on demand, at release, or continuous if outsiders are invited. |
| KEV and EPSS | Nothing by themselves. They reorder CVE findings that SCA or a register already holds. | Findings with no CVE | Between scans, when the feeds update. |

AISVS `AC.4.2`, already quoted in §10, asks for SAST, IAST, DAST, secrets, IaC, and SCA on every AI-generated pull request, at Level 2. IAST, an instrumented agent inside the running process, had no primary tool page in this pass. It stays a named class. Claiming the control while skipping a class is the miss note 08 already records. This note does not add IAST to the slice gate.

## Tools whose own pages were read

Versions move. The sentence quoted is from the page fetched on 26 November 2026, not a pin.

### SAST

**Opengrep** (<https://github.com/opengrep/opengrep>, README). LGPL-2.1. The README says it is a fork of Semgrep v1.100.0, created by Semgrep Inc., and is not affiliated with or endorsed by Semgrep Inc. It claims a consortium of Aikido, Amplify, Endor Labs, Kodem, and Orca Security. The README’s own feature list: 30+ languages, semantic and type-aware matching, cross-function and cross-file taint tracking, SARIF and JSON output, and compatibility with Semgrep rules. An engine without a rule pack matches nothing. The CybeDefend scanner image, below, ships 12 bundled rules and does not download a registry ruleset. Running that image and running Opengrep with a pack you chose are different checks.

**CodeQL** (<https://codeql.github.com/docs/codeql-overview/about-codeql/>). GitHub’s code-query toolchain. Three steps: build a database that extracts a relational snapshot of one language, run QL queries, interpret the results. Compiled languages are extracted by watching the build. Interpreted languages are extracted from source. A query can return a single location or a data-flow path. GitHub’s own description of variant analysis: take a known vulnerability as a seed and look for the same shape elsewhere. That is the reason a semantic engine finds defects a text rule misses, and the reason it costs a database build. Standard query packs were not inventoried here. The page’s “most efficient way” sentence is GitHub’s claim about variant analysis.

**Semgrep, SonarQube, Bandit, gosec, Brakeman.** Named, not read. Semgrep is the upstream Opengrep forked, and the WSTG framework page names Semgrep and SonarQube as examples. CybeDefend’s README lists Bandit, gosec, and Brakeman as language scanners a team might keep. None of those four project pages were fetched.

### Dependencies

**Trivy** (<https://github.com/aquasecurity/trivy>, README). Apache-2.0, an Aqua Security project. The README’s targets: container image, filesystem, remote git repository, virtual-machine image, Kubernetes. The README’s scanners: OS packages and language dependencies (it says SBOM), known CVEs, IaC misconfigurations, secrets, and licenses. One binary therefore crosses SCA, IaC, secrets, and images. Aqua sells a commercial layer on top; the README points at it. Coverage of languages and operating systems is on a docs page this dossier did not open.

**OSV-Scanner** (<https://google.github.io/osv-scanner/>). Google’s CLI and Go library in front of the OSV.dev database. The page’s claim: advisories come from open authoritative sources, affected versions are stored so they map onto a lockfile, and the result is fewer, more actionable notices than a closed database. That comparison was not re-measured here. OSV-Scanner does not scan source for injection, and it does not rank by EPSS on the page that was read.

**OWASP Dependency-Track** (<https://docs.dependencytrack.org/>). The page fetched is the v4 documentation, which says v5 documentation lives at `dependencytrack.github.io/docs`. This dossier did not read the v5 site, so a version pin and an end-of-life date are not taken from a vendor blog. What v4’s introduction says the platform does: ingest and produce CycloneDX SBOMs and VEX, track components across every version of every application, match them to NVD, GitHub Advisories, OSS Index, Snyk, Trivy, OSV, and others, prioritize with EPSS, and apply a policy engine. It also names a native DefectDojo integration. It is a portfolio inventory. It does not read an allow function.

**OWASP Dependency-Check, Grype, Snyk Open Source.** Named, not read. Dependency-Check and Snyk are the SCA examples on the WSTG framework page. Grype is on CybeDefend’s “tools you keep” list.

### Secrets

**Gitleaks** (<https://github.com/gitleaks/gitleaks>, README). Detects passwords, API keys, and tokens in git repositories, files, and stdin. The README points at a write-up whose title says the engine is mostly regular expressions. It can run as a pre-commit hook or a GitHub Action, and the documented `gitleaks git` path walks history, which matters because a secret removed in a later commit is still in the history. The README’s warning, in force on the day it was fetched: the tool is feature complete, new features are not being merged, future releases are security patches, and the author is moving to Betterleaks. A pipeline that depends on Gitleaks needs that successor on a watch list. The license file linked from the README was not opened.

The digest’s every-change control is still the forge push protection plus a pipeline scan, because GitLab’s push protection skips or accepts the large diffs an agent produces. Gitleaks is one implementation of the pipeline half. It does not repair the forge skip by itself if the job never runs on that push.

### Infrastructure and CI

**zizmor** (<https://github.com/zizmorcore/zizmor>, README; docs at <https://docs.zizmor.sh/>). MIT. Static analysis for CI: GitHub Actions, Dependabot, and pre-commit. The README’s examples of what it finds: template injection that leads to attacker-controlled execution, credentials that persist or leak, permission scopes and credential grants that are wider than they need to be, impostor commits and confusable git references. The docs page that lists every audit was not fetched. A product with no GitHub Actions workflows gets nothing from this tool.

**Checkov, KICS, tfsec, Terrascan, Kubescape, actionlint, poutine.** Named by CybeDefend’s README as IaC or CI scanners a team might add. Not read. Trivy’s misconfiguration scanner is the IaC engine whose own README was read.

### Dynamic testing

**ZAP, Zed Attack Proxy** (<https://www.zaproxy.org/> and <https://www.zaproxy.org/docs/automate/>). The homepage calls it the world’s most widely used web app scanner and a free open-source project. That superlative is the project’s claim. The automation page lists six ways to run it: a short reconnaissance scan, a limited quick-start command, Docker packaged scans, GitHub Actions, an Automation Framework the page recommends for most non-trivial automation, and the API with daemon mode. The framework page of WSTG names ZAP as the DAST example that crawls and fuzzes. A packaged scan pointed at production is the activity WSTG allows and a constitution can forbid. This note’s assembly below uses a booted staging application.

**Nuclei** (<https://github.com/projectdiscovery/nuclei>, README). MIT. A scanner driven by YAML templates. The README says the templates are contributed by a large community, that checks simulate real-world conditions and therefore have zero false positives, and that the engine speaks HTTP, DNS, TCP, SSL, WHOIS, JavaScript, and more, and can sit in CI. “Zero false positives” is the project’s sentence, not a measurement repeated here. Nuclei sends traffic. The constitution names the host it may touch. Community templates are updated because new defects appear; an unpinned template set changes the test between two releases.

**Burp Suite.** Named by the WSTG framework page as the other crawl-and-fuzz tool, and by PortSwigger as the proxy behind its academy. The product page was not fetched. Community Edition is what the academy page says is free. Professional is a paid manual-testing suite. Burp is the usual tool when a person drives the pentest. It is a poor unattended gate until a scan policy is written and the false positives are known, which is the Google rule again.

### Registers, the layer above the scanners

A scanner emits its own identifiers, its own severity words, and its own file. Two scanners on one lockfile describe the same CVE three ways. Something has to keep one record, attach an owner, and apply the policy. That layer is what vendors call ASPM, application security posture management. Gartner’s definition was not re-read. The operational sentence, from the tools below, is: the register does not find the defect; it stores what the scanners found.

**DefectDojo** (<https://github.com/DefectDojo/django-DefectDojo>, README). BSD-3-Clause. The README calls it vulnerability management, DevSecOps, and ASPM, and says it orchestrates testing, tracking, deduplication, remediation, and reporting. It documents parsers for the reports of other tools. Local accounts are in the open-source edition. The README states that SSO (SAML, OIDC, OAuth), LDAP, and MFA are DefectDojo Pro features. A pricing page was not fetched, so claims about which deduplication and which EPSS enrichment are paid stay out of this note. The project’s YouTube channel is linked from the README and was not watched.

**CybeDefend’s 23 November 2026 run**, in Julien Zammit, “Open Source ASPM in 2026” (<https://www.cybedefend.com/en/blog/open-source-aspm>). This is a vendor article. One experiment in it is concrete enough to keep, and it was not repeated here. On that date the author scanned a one-line `requirements.txt` pinning `requests==2.19.1` with Trivy 0.76.1 and OSV-Scanner 2.7.0. Trivy reported 5 vulnerabilities, all in `requests`. OSV-Scanner reported 40 records on `requests`, `certifi`, `idna`, and `urllib3`, grouped as 20 vulnerabilities. Trivy’s five were five of those twenty. CVE-2024-47081 appeared as that CVE, as `PYSEC-2026-1872`, and as `GHSA-9hjg-9r4m-mvj7`, with severity written `MEDIUM`, `MODERATE`, and `5.3`. The article’s larger figure, 451 entries and 109 vulnerabilities across five SCA tools, is the same author’s and was not checked. The small run is why a register exists. It is also why “Trivy is green” and “OSV is green” answer different questions: one did not resolve the transitive packages the other resolved.

The same article’s map of open-source registers, read as the author’s notes of 23 November 2026 and not re-verified against each release: DefectDojo as a register you feed, Dependency-Track as the SBOM portfolio, SecObserve as a CI-oriented register, Faraday Community as an aggregator, GUAC as an OpenSSF graph of SBOMs, OSV, Scorecard, SLSA, and VEX, ArcherySec as a project whose maintenance the author dates to 2024, and OpenCVE as a watcher of new CVEs under the Business Source License. SecObserve, Faraday, GUAC, ArcherySec, and OpenCVE were not fetched for this dossier. EPSS and KEV, which the article also describes, were fetched from FIRST and CISA above.

## CybeDefend, the one-command audit

The user asked for tools of this kind. The pages read are the repository README (<https://github.com/CybeDefend/cybedefend>, raw README on `main`, 26 November 2026), the scanner repository README (<https://github.com/CybeDefend/cybedefend-scanners>), the product page (<https://www.cybedefend.com/en/open-source>), and the ASPM article above. The README says the project launches on Product Hunt on 4 December 2026. Treat the behavior below as the documentation of a young AGPL codebase, not as a matured standard.

**What the README says the command does.** `npx skills add CybeDefend/cybedefend -g`, then `/cybedefend` in a coding agent that can read skills. The README names Claude Code, Codex, Cursor, and any agent that reads skills. The product page also names Gemini CLI, GitHub Copilot, OpenCode, and Devin Desktop. Needs Docker, Compose 2.24.4 or later, about 4 GB, git, and Node. First run starts a dashboard with Compose, bound to `127.0.0.1`, on the first free port from 8080, creates an administrator, and stores a personal access token in `~/.cybedefend/appsec/credentials.json` mode 600. Default policy, when the team has none: critical and high findings block, any secret blocks, medium warns. The verdict is SHIP, or NOT YET with the blockers and a proposed fix. A block rule makes the process exit 1.

**License and hosting.** AGPL-3.0-only, copyright 2026 CybeDefend SAS. The README states the network clause: a modification that users reach over a network comes with an offer of that modified source. The scanners keep their own licenses. The README says this edition sends no telemetry. The platform the README describes is Docker Compose and PostgreSQL 18. SARIF 2.1.0 from any other tool can be imported. A CycloneDX SBOM is how the full package list arrives.

**The scanners the image set actually runs.** From the scanners README, six adapters: Opengrep for source, with the 12 bundled rules and no registry ruleset; Gitleaks for secrets in the files, not in git history, with matches redacted before upload; Trivy for Terraform, Kubernetes, Dockerfile, CloudFormation, and Helm, using embedded checks and no download; zizmor for GitHub Actions, offline unless `GH_TOKEN` is set; Trivy again for repository dependencies, downloading the vulnerability database on each run; Trivy again for a container image, same database download. The product README’s wider table (Bandit, Checkov, poutine, and the SARIF imports) is the set you add. The built-in six are the set one command runs.

**The two sentences about proof.** The headline says every flaw is proven with an exploit, written as a test in the repository’s own suite, and that a finding is a fact. Later in the same README the criterion is narrower and is the one to cite: a lead becomes a finding when a test in the project’s framework fails for the reason claimed, and every other lead is a note that cannot block. The AI scanner is the coding agent already in use. The README says there is no extra model and no extra API key. It also says the audit changes no application code, and that the AI scanner sends no request to a deployed system or a third party and uses no real credentials. A different command, `/cybedefend live`, replays the proven flaws on the application, on the operator’s machine, with throwaway data. The “no request” sentence covers the AI scanner step. It does not cover `live`. `/cybedefend fix` edits the product to clear blockers, each fix “proven by a test,” which is the builder writing code again.

**What the agent pass is aimed at.** The README’s description: list every entry point (routes, consumers, jobs, webhooks) with who may call it and which check enforces that; write the guarantees as sentences; on the first run read the whole repository; later read the branch diff and the entry points that reach it; review each row in scope, role by role. That is an attempt at the business-logic and access-control hole the ASPM article states plainly: a missing ownership check never appears in a scanner register, however good the ranking is.

**How this digest uses that claim.** The entry-point list is a useful inventory if a person can see it. The blocking test is an oracle only under the rules in `11-testing.md`: the expected value comes from the accepted spec, and the author of the implementation cannot be the context that blesses the oracle. A test the same agent writes, in the suite the same agent can edit, can encode the agent’s theory of the bug. The README’s `/cybedefend audit` says two agents that did not write the review then check it. A second agent is a second context. It is not the frozen spec, and note 11 already records that a separated judge stays generous until it is tuned. Default severities (critical and high, plus any secret) are CybeDefend’s policy. Note 08 refuses to hard-code a CVSS cutoff. SHIP is that policy engine’s word. It is not an ASVS level, and it is not SLSA.

## An assembly, not a standard

This is the set this note would wire for the digest’s three triggers, using only tools whose pages were read, and only checks that can fail closed. It is not a requirement of WSTG, SSDF, or ASVS. §10 now carries where the four scanners run. It does not carry the tools named here.

**Every change.** The forge secret push-protection the digest already cites, plus a pipeline secret scan that still runs when the push is large. Gitleaks is a candidate for that pipeline scan, with the feature-complete warning. A dependency scan of the lockfile with Trivy or OSV-Scanner; a new dependency the scan does not know about still stops the slice, because absence from a database is not a review. SAST blocks only on rules already treated as type errors. A fresh Opengrep or CodeQL pack reports until that trust exists, which is chapter 20.

**The diff touches a security-critical path.** The allow and the deny from the spec, unchanged. If the diff edits GitHub Actions, zizmor on that workflow. If the diff edits Terraform, Kubernetes, Helm, a Dockerfile, or CloudFormation, Trivy’s misconfiguration scanner on that file. The four questions from note 18 are the spec text, not a second scanner.

**Release.** The ASVS level, requirement by requirement. Against a booted staging application the constitution allows: ZAP’s Automation Framework, or a pinned Nuclei template set, scoped to that host. A person or a bug-bounty invitation for the business logic the templates do not encode, on the cadence WSTG allows rather than on every slice. CodeQL, where a database build is affordable, is a release candidate for the languages it extracts, because the cost is the database, not the merge.

**Between releases.** Put the CycloneDX SBOM into Dependency-Track, or keep the lockfile scan on a timer. Join KEV as the “fix these first” set. Use EPSS to order the rest of the CVE pile. Re-open a component when a new advisory lands, which is `RV.1` and the reason a green SCA job last week is not a property of the application today.

**When more than one scanner runs.** Import SARIF into a register so CVE-2024-47081 is one row. DefectDojo is the register whose README was read. CybeDefend is the register that also drives the scanners and an agent pass; its SHIP word stays outside the ASVS row.

A DAST job against production, an unpinned Nuclei template update, and a SAST pack that fails the build on the first day are the three ways this assembly violates the pages it is built from.

## Labs and talks

**PortSwigger Web Security Academy** (<https://portswigger.net/web-security>), fetched 26 November 2026. Free labs and text, plus video on some topics, from the makers of Burp Suite. The page says the academy exists so people can learn web security in a safe and legal setting, and that Community Edition is enough for the labs. Topics on the page include injection, XSS, CSRF, API testing, and a set of labs on AI-powered scanner vulnerabilities. This dossier did not open a lab and does not carry lab steps. The academy is how a person learns the bug classes ZAP, Burp, and Nuclei are built to recognize. It is not a requirements list.

**Adam Shostack, LeanAppSec, 15 October 2025.** Cited in note 18. The relevant testing sentence, from the transcript: teams that skip the four questions meet the defects at the pentest, and the conversation becomes an escalation. The pentest is the check. It is a late one.

**Tanya Janca, auto-transcript** (<https://www.youtube.com/watch?v=HpD_7JvK_-A>). Cited in note 18. Automated tools are one of the verification steps she lists after the coding practice, beside threat modeling and an expert review. The transcript does not name a tool.

**DefectDojo’s YouTube channel,** linked from the README. Not watched.

## Conflicts

**A green scanner and a secure application.** WSTG’s six activities can all be “done” in the sense that jobs exist, while ASVS still has open requirements. SSDF makes the tool an example inside a task. Google makes a noisy job a report rather than a gate. The status a merge may require is the check that is precise. The status a release records is the requirement list.

**The same CVE, two counts.** Trivy and OSV-Scanner disagreed on a one-line file in CybeDefend’s run, because one resolved transitive dependencies and because one flaw has several identifiers. A policy that fails on “more than N findings” measures the scanner’s verbosity. KEV membership and an EPSS probability are properties of the CVE. The finding count is a property of the tool.

**Who writes the exploit test.** CybeDefend’s headline treats a failing test the agent wrote as proof. Note 11’s sources say an oracle written by the author of the code, or written after the code is visible, tracks the code’s behavior. The README’s own narrower rule (a note cannot block; a finding needs a test that fails for the claimed reason) is closer to a lead than to an ASVS pass. `/cybedefend fix` then lets that agent change the product. The digest’s builder does not bless the oracle and does not merge its own fix.

**History versus the working tree.** Gitleaks can read git history. CybeDefend’s Gitleaks image reads the files, not the history, and redacts matches before upload. A pipeline that only runs the image will miss a secret that was committed and deleted. The digest’s push protection is what catches the commit. The history scan is what catches the secret already in the clone.

**EPSS versus KEV.** EPSS is a probability over the next 30 days. KEV is a statement that exploitation has been seen, with a remediation that exists. A high probability that has not been seen, and a KEV entry with a low probability score, are both worth a look. Neither one is a design defect. A logic bug sits in neither feed.

**Staging DAST versus the every-change row.** WSTG puts DAST on a schedule and on a release, against staging or production. AISVS `AC.4.2` asks for it on every AI pull request at Level 2. Running an active scanner on every slice makes the batch large, which is the reason note 08 keeps IAST and DAST off the M1 gate. A Level 2 claim has to pick the requirement up at release, or narrow the pull-request scan to a passive check whose false positives are already trusted.

## What this note does not install

No scanner product is named in §10. No CVSS cutoff, no EPSS threshold, no finding-count budget, no Nuclei template pin, no CybeDefend severity default. The three trigger rows in §10 are unchanged. Its fail line gained a vulnerable version the change introduces, and a SAST rule the constitution made blocking. A rule pack still reports until a project has seen its false positives and named the rules that block. The IaC and CI scans, the register, and the KEV and EPSS ordering stay candidates in the assembly above.

## Also read, not ranked

- OWASP WSTG framework, the source of the six activities. Appendices of tools and pentest methods were not full-page reads.
- CybeDefend scanner README, for the six built-in adapters and their limits (12 rules, no history, no vulnerability-database download on the IaC image, zizmor offline unless a token is set).
- SLSA source track v1.2, in note 18. It tests how a revision was produced. It does not test the running application.
- SAMM’s verification practices (architecture assessment, requirements-driven testing, security testing), named on the model page and not opened stream by stream.

## Rejected

- “Best pentest tools of 2026” listicles, and awesome-lists of OWASP projects, as a ranking. The WSTG framework page and the project READMEs are the sources. A list that includes a tool is not a finding about the tool.
- Pipeline blog posts that name a stack (CodeQL, Gitleaks, Checkov, Trivy, Dependency-Track, DefectDojo, or similar) without a requirement the stack can fail. Two such posts turned up in search and were not used for a claim.
- CybeDefend’s conclusion that CybeDefend is the open-source ASPM a team should adopt. The article is useful as a dated scanner disagreement and as a map of neighboring projects. The ranking of the author’s product is the advertisement.
- A SHIP line, a CVE count, or a coverage percentage as the sentence “the application is secure.” Note 18’s CISA citation already refuses the CVE count. Note 11 already refuses coverage as the oracle.
- Lab write-ups and scanner templates as material to copy into this repository. The academy and the template repos are where a person practices against systems built for that practice.
