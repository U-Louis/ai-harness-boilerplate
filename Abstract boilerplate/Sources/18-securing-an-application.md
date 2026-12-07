# How an application is secured

Source dossier. Research date: 26 November 2026. Read against [§10](<../Digest/Abstract-boilerplate.md>) of `Abstract-boilerplate.md`. The bars in that section were not rewritten from this note. How those bars are tested is `19-security-testing.md`.

Pages below were fetched in full unless a claim is marked as an indexed extract or an auto-transcript. “Primary” means the organization that owns the practice wrote the page.

## The answer

An application is secured by decisions that are true before a scanner runs. The organization writes the security requirements for the software and for the way it is built, and keeps them current (NIST SSDF 1.1). The product is built so the prevalent failures are expensive to introduce, and the safe configuration is the one a customer gets without paying extra or flipping a hidden switch (CISA and partners, October 2023). Each change can answer four questions: what we are changing, what can go wrong, what we will do about it, and whether that was enough (Threat Modeling Manifesto; Adam Shostack, 15 October 2025). OWASP Top 10:2025 is the current awareness list of how web software fails. OWASP ASVS, already digested in `08-quality-attributes.md`, is the list a release can fail. Scanners, pentests, and an agent audit check slices of that list. They do not replace it.

## Ranked sources

Ranked by how directly the page should govern the building of the product. A tool that finds a mistake after the fact is ranked in the companion note.

### 1. NIST SP 800-218, Secure Software Development Framework, version 1.1

- **Org.** NIST.
- **Date.** The PDF fetched is the final 1.1 publication. The file does not reprint a friendlier date on the pages read here.
- **URL.** <https://nvlpubs.nist.gov/nistpubs/specialpublications/NIST.SP.800-218.pdf>
- **Why primary.** This is the practice framework the digest already points at when it says review and executable tests are decided on risk (`PW.7.1`, `PW.8.1`). The page is the producer’s lifecycle, not the product’s requirement list.
- **What it requires.** Four groups. Prepare the Organization (PO): people, process, and technology are ready, and security requirements for the development infrastructure and for the software itself are written and maintained. Protect the Software (PS): source, executables, and configuration-as-code are stored with access control, and each release is archived with the provenance an acquirer can use (`PS.1`, `PS.3`). Produce Well-Secured Software (PW): prefer existing well-secured components, then verify them (`PW.4.1`, `PW.4.4`), review human-readable code when the risk says to (`PW.7`), and test the executable against the security requirements when the risk says to (`PW.8`). Respond to Vulnerabilities (RV): keep watching public reports and re-run review and test (`RV.1`). `PW.8.2`’s first notional example is functional testing of security features. `PW.4.4`’s examples include checking published vulnerabilities and point back at `PW.7` and `PW.8`.
- **What it refuses.** The SSDF does not prescribe the tool, the technique, or the mechanism. Implementation examples are notional. No combination of them is required. The table is not a checklist and not a priority order. Any stated frequency is notional. Terms such as “sensitive data” and “well-secured” are left for the organization to define. A shared platform splits the tasks: the agreement says which party attests to which practice.

### 2. CISA and partners, “Shifting the Balance of Cybersecurity Risk: Principles and Approaches for Secure by Design Software”

- **Org.** CISA, with NSA, FBI, and the national cyber agencies listed on the cover (ACSC, CCCS, NCSC-UK, BSI, NCSC-NL, and the others named in the footer).
- **Date.** October 2023. The fetched PDF says the three principles were expanded in the October 2023 update.
- **URL.** <https://www.cisa.gov/sites/default/files/2023-10/Shifting-the-Balance-of-Cybersecurity-Risk-Principles-and-Approaches-for-Secure-by-Design-Software.pdf>
- **Why primary.** A joint government guide aimed at the manufacturer, which is the role this digest gives the people who fill the constitution. It is the page that separates “we will patch what customers report” from “the product ships already refusing the common failures.”
- **What it requires.** Secure by design: protections are in the blueprint, from a risk assessment and a tailored threat model during development, and they are not bolted on after shipment. Secure by default: the product resists prevalent exploitation out of the box, at no extra charge, and a customer who leaves the safe path can see that they did. Three principles. Take ownership of the customer’s security outcome. Embrace radical transparency, including complete CVE records, while refusing to treat a raw CVE count as a failure score, because a rising count can be the testing program starting to work. Lead from the top: executives make security a business priority.
- **Tactics the PDF names.** Validate input and keep it out of the command, their example being parameterized queries. Prefer a memory-safe language where it removes a whole class; the examples they list are C#, Rust, Ruby, Java, Go, and Swift, with shorter-term mitigations named for legacy C and C++. Publish a high-level threat model. Ship an SBOM. Put CWE root causes on CVEs. Publish a vulnerability disclosure policy that authorizes testing, gives a legal safe harbor for tests inside that policy, and allows disclosure after a stated time. Phishing-resistant MFA for manufacturer staff who can reach customer data is one of their demonstrations. The PDF points these tactics at SSDF practices, including memory safety at `PW.6.1` and the SBOM at `PS.3.2` and `PW.4.1`.
- **What it does not do.** It does not set an ASVS level, a CVSS gate, or a tool list. A product that is secure by design “will continue to suffer vulnerabilities.” The claim is that a large set of them shares a small set of root causes, and the manufacturer writes a roadmap to remove the class.

### 3. OWASP Top 10:2025, with the Developer Guide’s reading

- **Org.** OWASP. The category list is the project’s own introduction. The per-category control sentences below are from the OWASP Developer Guide.
- **Date.** 2025 release. The Developer Guide page was fetched 26 November 2026 and says the latest version was issued in 2025. The introduction file does not print a day.
- **URLs.** <https://owasp.org/projects/top-ten>, <https://github.com/OWASP/Top10/blob/master/2025/docs/en/0x00_2025-Introduction.md>, <https://devguide.owasp.org/en/02-foundations/05-top-ten/>, rendered list <https://top10.owasp.org/2025/en/>
- **Why primary.** The awareness list. The project’s own page calls it a broad consensus of the most critical web application risks, and says it is an awareness document. SAMM places it in Education and Guidance. It is not a verification standard. ASVS remains that, in note 08.
- **The ten, and what changed.** A01 Broken Access Control stays first; server-side request forgery is folded into it. The introduction’s contributed data: on average 3.73% of applications tested had one or more of the 40 CWEs in this category. A02 Security Misconfiguration rises from 5th in 2021 to 2nd; 3.00% of tested applications had one or more of 16 CWEs. A03 Software Supply Chain Failures expands 2021’s vulnerable-and-outdated-components category to the build and distribution system. It was the survey’s top concern, has the fewest occurrences in the testing data, and the highest average exploit and impact scores. A04 Cryptographic Failures. A05 Injection, still the most tested category. A06 Insecure Design, which the introduction says has improved where teams threat-model. A07 Authentication Failures, renamed from “Identification and Authentication Failures.” A08 Software or Data Integrity Failures. A09 Security Logging and Alerting Failures, renamed so that a log nobody acts on does not count. A10 Mishandling of Exceptional Conditions is new.
- **The Developer Guide’s control, in one line each.** A01: authentication, authorization, and accountability, enforced so an actor cannot reach a resource the product did not grant; path traversal and privilege problems sit here, and so does coercing the application into calling a destination the actor could not reach. A02: a repeatable hardening process, and the Infrastructure as Code Security cheat sheet where configuration is code. A03: keep third-party dependencies current; the guide also names the build, the pipeline, and the update channel. A04: protect data at rest and in transit with the cryptographic storage and TLS cheat sheets, and audit the crypto rather than inventing it. A05: validate untrusted input, and keep data separate from code, parameterized queries being the guide’s example. A06: threat modeling, secure design patterns, and a lifecycle that writes security requirements. A07: resist automated guessing, refuse weak passwords, and use MFA where the mechanism is missing; a bought identity service is a cost decision, not a free pass. A08: do not treat untrusted plugins, unsigned updates, or untrusted serialized data as good. A09: logs that raise an alert a person acts on. A10: prevent, detect, and respond to the unusual case; the guide’s examples are an error that reveals sensitive detail, and a failure midway through a transaction that leaves the application open.

The introduction’s percentages are the project’s report of contributed testing data. This dossier did not recompute them.

### 4. Threat Modeling Manifesto

- **Org.** The working group listed on the page: Zoe Braiterman, Adam Shostack, Jonathan Marcil, Stephen de Vries, Irene Michlin, Kim Wuyts, Robert Hurlbut, Brook S.E. Schoenfield, Fraser Scott, Matthew Coles, Chris Romeo, Alyssa Miller, Izar Tarandach, Avi Douglen, Marc French. Loren Kohnfelder and Sheila Kamath are credited for the technical edit.
- **Date.** The page prints no publication date. Fetched 26 November 2026.
- **URL.** <https://www.threatmodelingmanifesto.org/>
- **Why primary.** The short consensus those authors were willing to sign. It is explicitly not a method.
- **What it says.** Threat modeling is analyzing representations of a system to highlight security and privacy concerns. Four questions: what are we working on, what can go wrong, what are we going to do about it, did we do a good enough job. The values prefer finding and fixing design issues over checkbox compliance, people over process and tools, a journey over a snapshot, doing it over talking about it, and continuous refinement over a single delivery. The useful moment is early and frequent, scoped to a manageable portion, aligned with the way the team already ships, and valuable to the stakeholders. Documents record a dialogue. They do not replace it. Anti-patterns they name: the hero modeler, admiring the problem without a remedy, over-focusing on adversaries or on a single perfect diagram.

### 5. Adam Shostack, “The Four Question Framework for Threat Modeling,” LeanAppSec Live

- **Org.** Shostack & Associates, in a lightning talk hosted with Jenn Gile of Endor Labs.
- **Date.** 15 October 2025.
- **URL.** <https://www.leanappsec.com/resources/the-four-question-framework-for-threat-modeling>
- **Why primary.** The author of the four questions, later than the manifesto, on how a team with no extra headcount actually does it. A transcript is on the page.
- **What he adds.** Threat modeling has a reputation for being heavy, so teams skip it, ship, fail a pentest, and then escalate. He calls the practice “measure twice, cut once”: a model drops detail so the whole of the thing being changed is visible, and a threat is a possible future problem. The same four questions work for software written from scratch and for an assembly of open-source, commercial software, and local business rules. They also give a CEO and an engineer a shared question with different answers. He refuses the consulting move of replacing the team’s delivery process with a threat-modeling process. The questions are asked inside the process the team already uses to ship.

A YouTube keynote of his, “Stop Trying to Manage Risk” (<https://www.youtube.com/watch?v=THSfJIlPGPk>), was fetched as an auto-transcript on the same day. The indexed text has him saying he created the four-question framework and that the manifesto adopted it. The transcript was too noisy to quote past that sentence. The LeanAppSec page is the one this note uses.

### 6. OWASP SAMM, the model page

- **Org.** OWASP SAMM. The page credits Pravir Chandra with the original model in 2009. Version 2 is the one the page describes.
- **Date.** The model page prints no release day. Fetched 26 November 2026. This dossier did not download the v2 PDF linked from the page, and did not open each stream.
- **URL.** <https://owaspsamm.org/model/>
- **Why primary.** The map of a software-security program, as distinct from the Top 10’s list of product failures and from ASVS’s pass/fail requirements. OpenCRE is how SAMM streams point at SSDF, ASVS, and others; the announcement fetched in search (<https://owaspsamm.org/blog/owasp-samm-now-connects-to-opencre/>) was not re-read as a full page, so the mappings in that post are not claims here.
- **The fifteen practices.** Governance: strategy and metrics, policy and compliance, education and guidance. Design: threat assessment, security requirements, secure architecture. Implementation: secure build, secure deployment, defect management. Verification: architecture assessment, requirements-driven testing, security testing. Operations: incident management, environment management, operational management. The verification row is the bridge to the companion note: security testing is one practice inside verification, next to testing that is driven by the requirements, and next to an assessment of the architecture.

### 7. SLSA source track, version 1.2

- **Org.** OpenSSF. The digest already cites this URL in §22.
- **Date.** Fetched 26 November 2026. The page does not print a publication day. Version 1.0 of the older bundled spec, fetched the same day at <https://slsa.dev/spec/v1.0/>, is marked “Status: Retired,” so a level number taken from that retired page is not used here.
- **URL.** <https://slsa.dev/spec/v1.2/source-requirements>
- **Why it is in this note.** Supply-chain integrity is A03 and A08. This track is about how a source revision came to exist, which is the producer’s half. The build track was not re-read today.
- **What the source track says.** The purpose is increasing trust in the revision a producer offers and a consumer takes. The organization that owns the repository decides the process and the intent. Consumers check attestations. Level 1: the source is in a version-control system. Level 2: history stays, and the source-control system issues provenance for each revision. Level 3: technical controls are enforced and evidenced. Level 4: two trusted persons review every change to a protected branch, so one actor cannot change the protected line alone. A trusted robot may act in contexts the organization defined; its identity and codebase cannot be changed by that robot alone. An untrusted person may propose and may review, and may not approve. No claim is made about revisions from before the branch was onboarded. Git is an example, not a requirement.

Level 4 is the supply-chain reading of “someone other than the author accepts the change.” The digest’s rule that the implementer does not merge its own work is the same shape, decided for agent-written code in §5 and §12. This note does not copy SLSA’s two-person wording into that rule. A robot the organization has trusted is a role SLSA allows and the digest’s AISVS departure already argues about.

### 8. Tanya Janca, “What secure coding really means”

- **Org.** Tanya Janca, in a recorded conversation. The fetched page is an auto-transcript and prints no event name and no date.
- **Date.** Unknown on the page. Transcript fetched 26 November 2026.
- **URL.** <https://www.youtube.com/watch?v=HpD_7JvK_-A>
- **Why it is here.** A practitioner stating the same split as SSDF and the Developer Guide, in speech: teach the action that keeps the defect out, then verify. The auto-transcript is good enough for that split and too noisy for a quotation.
- **What the transcript supports.** She describes starting from the controls, input validation and parameterized queries, rather than from a course whose only content is how to exploit the Top 10. Around that, a lifecycle: threat modeling, automated tools, or an expert review, chosen by the team, used to check that the coding practice held. Her AppSec EU 2017 talk “Pushing Left Like a Boss” (<https://youtu.be/mPTmuaC2lOI>) was fetched the same day. The auto-transcript of the opening was not clean enough to extract a rule. The title is the usual citation for moving those activities earlier. This note does not rest a requirement on it.

## What you build, one row per 2025 category

The left column is the awareness name. The middle column is the control the pages above actually name. The right column is where §10 already fails a slice, so this note does not invent a second bar.

| 2025 category | What the pages say to build | Already a fail in §10 |
| --- | --- | --- |
| A01 Broken access control | One allow decision in a trusted service layer, for the function, the object, and the field. The 2025 list also includes tricking the application into calling a destination the actor could not reach. | Allow and deny cases when the diff touches a critical path. ASVS `v5.0.0-8.2.1`, `v5.0.0-8.2.2`, and field-level `v5.0.0-8.2.3` at L2, in note 08. |
| A02 Security misconfiguration | The safe configuration is the default. Hardening is a repeated process. Configuration that is code is reviewed as code. | Critical paths include pipeline and deployment policy. |
| A03 Software supply chain | Know the components, prefer ones that are already secured, re-check them when the world changes, and be able to say how your own revision was produced. | A new dependency is named in the spec or the slice stops. SLSA source levels are not a gate in the digest. |
| A04 Cryptographic failures | Use the platform’s crypto and TLS. Audit it. The Developer Guide points at the cryptographic storage and TLS cheat sheets. | Cryptography is a critical path. The constitution does not get a homemade cipher. |
| A05 Injection | Validate untrusted input. Keep data separate from the command. | New input is validated at the trusted service layer. Note 08 cites ASVS `v5.0.0-2.2.1` and `v5.0.0-2.2.2`. |
| A06 Insecure design | Write the security requirements. Ask the four questions on the change, early enough that the answer can delete a feature. | `security.md` is a frame artifact. A prose threat note does not satisfy an ASVS requirement. The four questions are the shape of that note. |
| A07 Authentication failures | Use a maintained authentication mechanism. Resist automated guessing. Add MFA where the requirement says the single factor is not enough. | Authentication is a critical path. Anti-automation is L2 (`v5.0.0-2.4.1`), already in note 08. |
| A08 Software or data integrity | Updates, plugins, and CI inputs come from a source the build can tie to a revision. Untrusted serialized data is not executed as a matter of course. | Pipeline policy is a critical path. Provenance is SLSA’s subject, not yet a slice gate. |
| A09 Security logging and alerting | Log the security-relevant events in a form a processor can correlate, and attach an action to the alert. A log that only exists is the failure the 2025 rename is about. | Note 08 already has the ASVS logging rows. An alert destination is an operations choice the constitution fills. |
| A10 Mishandling of exceptional conditions | An unexpected failure fails closed, the caller sees a generic error, and a partial failure does not leave a second holder or an open gate. | The reliability bar in §10. Note 08 ties the fail-closed sentence to `v5.0.0-16.5.3` and the single holder to `v5.0.0-2.3.4`. |

Two CISA tactics cut across the rows. A memory-safe language removes a class that a web Top 10 list only partly sees; it does not remove A01 or A06. An SBOM is the inventory A03’s ongoing check runs against. Neither tactic is a new numeric gate.

## How the four questions sit on a slice

Shostack’s constraint is that the questions join the delivery process instead of replacing it. On this digest, the process is the slice.

1. What are we working on: the accepted spec, the entry points it adds or changes, and the data those entries touch.
2. What can go wrong: the rows of the table above that the diff can make false. A copy change still has a secret and a dependency. An allow-function change has A01.
3. What we will do about it: a control in the product, a test with an expected value from the spec, or an explicit acceptance of the residual. Shostack’s response list is the one the OWASP Threat Modeling Cheat Sheet indexed text attributes to him: mitigate, eliminate, transfer, accept. That cheat sheet was not fetched in full (<https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html>). Transfer without a named owner is a gap, not a response. Accept is a sentence in the spec, not a silent skip.
4. Did we do a good enough job: the checks in the companion note, plus the release pass at the ASVS level the constitution chose. The manifesto’s anti-pattern is to stop at the analysis.

The manifesto wants this scoped to a manageable portion and repeated. A fresh threat essay on every slice, including a label change, is the heavy process Shostack says teams abandon. The digest’s three triggers are the scope: every change gets the cheap controls, a critical-path diff gets the four questions in the spec, a release gets the whole level.

## Conflicts

**Awareness list versus verification standard.** The Top 10 ranks prevalent failures and says testing under-counts supply chain. ASVS is a requirement that ends in pass or fail at a level the organization chooses. SAMM is a program of fifteen practices with no product requirement on the model page. Using the Top 10 as the release gate drops every requirement that is not in the ten, and it has no pass/fail sentence. Using SAMM as the release gate scores the program and says nothing about this build.

**CVE count versus residual risk.** CISA says a rising CVE count can mean the testing program started working, and asks for root-cause analysis of the class. A dashboard that treats “fewer CVEs this quarter” as the security goal will punish disclosure. EPSS and the KEV catalog, in the companion note, are how a count becomes an order of work.

**Two trusted persons versus one verifier session.** SLSA source level 4 wants two trusted persons on a protected branch. SSDF leaves the review decision to risk. AISVS Appendix C, already recorded in §10, wants a different human on every AI-generated change at Level 1. This digest departs from that Level 1 control under Read and under Metrics. This note does not close the departure. It records that a supply-chain level and an application-security level are two different documents, and a project that claims both has to satisfy both.

**Memory safety versus the stack already chosen.** CISA’s language list is a tactic for removing memory-corruption classes. A constitution that has already chosen a memory-safe platform meets that tactic by staying on the platform’s safe interfaces, not by rewriting into whichever language is first on their list. Injection and access control remain after the language is safe. The Developer Guide’s parameterized query is the control that remains.

**Secure by default versus a configurable product.** CISA’s “no extra charge, safe out of the box” is aimed at a manufacturer shipping to a customer. An internal application still has defaults: the debug flag, the admin account, the open storage, the verbose error. Those are A02. A setup wizard that offers an insecure option as the first button fails the same principle inside one organization.

## What this note does not install

No new ASVS identifier, no CVSS number, no SLSA level as a merge gate, and no mandatory threat-model diagram. The four questions are the shape of `security.md` and of the spec note on a critical-path slice. A diagram tool is optional. OWASP Threat Dragon and pytm are named by the testing framework in the companion note; this dossier did not read their manuals.

The cheat-sheet series is the Developer Guide’s pointer for the control text (authorization, injection, cryptographic storage, TLS, authentication, password storage, logging, error handling, supply chain, CI/CD, deserialization, infrastructure as code). Those sheets were not re-read today. Note 08 remains the source for the requirement ids that fail a build.

## Also read, not ranked

- OWASP Threat Modeling Cheat Sheet, indexed extract only, not a full-page read. <https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html>
- OWASP Developer Guide, foundations, fetched for the Top 10 summaries above. The rest of the guide was not read. <https://devguide.owasp.org/en/02-foundations/05-top-ten/>
- CISA, Known Exploited Vulnerabilities catalog, fetched for the companion note. It is a response-phase input (SSDF RV), not a design method. <https://www.cisa.gov/known-exploited-vulnerabilities>

## Rejected

- A scanner, a pentest report, or an agent’s SHIP verdict as the definition of a secured application. Those are checks. They are ranked in `19-security-testing.md`.
- Vendor pages that sell “secure by design” as a product feature without a requirement that can fail. CISA’s phrase is a manufacturer’s obligation. It is not a badge.
- The retired SLSA 1.0 page as a source of level numbers. The current citation is the v1.2 source track.
