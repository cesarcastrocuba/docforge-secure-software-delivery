# Security Incident Report: A Critical Flaw in the JSON Library Across 60 Checkout Components

*Remote code execution in a shared JVM library, 20 to 25 July 2026*

2026-08-07
<a id="sec-summary"></a>

# Summary

On Monday 20 July 2026 a critical remote code execution vulnerability was published in a widely used JSON processing library for the JVM, with proof-of-concept code available and exploitation reported elsewhere within hours [1]. The library was present, directly or through internal libraries, in 60 deployable services and libraries of checkout. Playbook PB-07 version 1.0 covered detection and the inventory query; the strategy was chosen in the first hour: an SBOM query, an SSVC decision per component, a gateway rule as interim mitigation, and updates ordered from the central platform file through four internal libraries to every dependant [1]. All 14 internet-facing services were fixed within 30 hours and the last of the 60 components within six days, inside the 7-day fix target [1]. The 48-hour mitigation target was missed for nine internal components, which had no protection but the fix [2]. Log searches of all 56 affected services, internet-facing and internal, found no evidence of exploitation [2]. The incident is closed.

This document follows [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final), [NIS2 Directive (EU) 2022/2555 (Article 23)](https://eur-lex.europa.eu/eli/dir/2022/2555/oj), [GDPR (EU) 2016/679 (Articles 33–34)](https://eur-lex.europa.eu/eli/reg/2016/679/oj) and [Commission Implementing Regulation (EU) 2024/2690](https://eur-lex.europa.eu/eli/reg_impl/2024/2690/oj). It is aligned with their structure and vocabulary; it is not a certification of conformance.

The report is written for the chief information security officer, the engineering managers whose services were updated, and the auditors of the vulnerability management process. It records what happened and what changes. Its sections follow the incident handling activities of NIST SP 800-61 Rev. 3, which sit in the Respond and Recover functions of the Cybersecurity Framework 2.0; the response steps for the next event go into version 2.0 of playbook PB-07, in preparation [3].

<a id="sec-impact"></a>

# Impact

**Exposure.** Fourteen internet-facing services accepted the request bodies the exploit targets. From publication to the gateway rule they were exposed for three and a half hours; from the gateway rule to the fix, they were protected only against the known payload, which a variant could bypass [4]. The other 46 components, among them the four internal libraries, are reachable only from inside the cluster, from services that are themselves affected or from internal tools [2].

**Compromise.** None found. On day one the security operations centre began to search the gateway and application logs of the 14 internet-facing services from publication to their fix for the published payload and for requests that matched its structure, and found only the retailer's own verification requests and blocked scanner traffic after 11:00 [2]. When the internal components became Act, it ran the same search over the application logs of the 42 internal services, from publication until each was fixed, and completed it on 25 July before the incident was closed; nothing matched [2]. The four internal libraries have no logs of their own, because they run inside those services. Absence of evidence is not proof: the services log request bodies only in part, a variant that left no error would not appear, and calls between internal services pass no gateway, so for them the application logs are the only source.

**Service.** No customer-facing outage was caused by the response. Tier 2 and 3 services merged and deployed the update automatically; tier 1 services were approved by their owners [1]. Two components needed a framework upgrade, which product teams worked on over the weekend [2].

**Cost.** About 12 person-days across platform, product teams and product security, against an estimated 60 person-days for the Log4Shell response of December 2021, which took nine days to find and fix affected systems [1].

**Suppliers.** Advisories and VEX statements from the 14 critical delivery suppliers were collected within two days. Two suppliers needed patches, which arrived within their contractual window [1].

<a id="tbl-response-targets"></a>**Table 1.** Response against targets

| Measure | Target | Result | Source |
| :--- | :--- | :--- | :--- |
| Answer to "are we affected, where, who owns it" | One hour | 20 minutes, 60 components | [1] |
| Mitigation of Act findings, internet-facing | 48 hours | Gateway rule within three hours for all 14 | [1] |
| Mitigation of Act findings, internal | 48 hours from the listing on day two | Missed: no mitigation existed; 37 of 46 were fixed in time and nine were not | [2] |
| Fix of Act findings | 7 days | 14 internet-facing in 30 hours; 58 of 60 in four days; 60 of 60 in six days | [1] |
| Supplier statements | Two days for critical suppliers | 14 of 14 within two days | [1] |

Targets count from confirmation, when severity 1 was declared at 08:05 on day one, as the retailer's targets define their start [4]. The seven services found on day two were internal components, so the 30-hour result for the internet-facing services stands [2].

<a id="sec-timeline"></a>

# Timeline

Times are in UTC. The report counts days from the morning of publication, so day two is Tuesday 21 July; in the figure, times without a date are on Monday 20 July. The figure shows the turning points; the steps between them are below.

<a id="tbl-steps"></a>**Table 2.** Steps between the turning points

| Time (UTC) | Step | Source |
| :--- | :--- | :--- |
| 20 Jul 07:52 | Vulnerability feed matches the advisory against the inventory and pages product security | [2] |
| 20 Jul 08:05 | Severity 1 declared by the on-call engineer; the clock of every target starts | [2] |
| 20 Jul 09:30 | SSVC: 14 internet-facing services Act, 46 internal components Attend | [1] |
| 20 Jul 15:00 onward | Update pull requests opened on every dependant in graph order | [1] |
| 21 Jul 21:00 | Override removed from the shared library; the 7 services rebuilt and verified by SBOM | [1] |
| 22 Jul | Statements from all 14 critical delivery suppliers collected | [1] |
| 23 Jul 13:00 | 48 hours after the listing: 51 of 60 fixed; nine internal components with neither fix nor mitigation | [2] |
| 23 Jul 18:00 | 58 of 60 components fixed and verified | [1] |

Times come from the incident record: the pager log, the deployment records and the findings store [2].

<a id="fig-incident-timeline"></a>

![Timeline of the incident in 8 entries.](draft_files/diagram-1.svg)

Figure 1. Incident timeline

<a id="tbl-incident-timeline"></a>**Table 3.** Incident timeline

| Time (UTC) | Event | Kind | Phase |
| :--- | :--- | :--- | :--- |
| 2026-07-20 07:30 | Advisory with exploit code published | Event | Detect |
| 2026-07-20 08:25 | SBOM query: 60 components | Milestone | Respond |
| 2026-07-20 11:00 | Gateway rule deployed | Response action | Respond |
| 2026-07-20 15:00 | Platform file and four libraries released | Response action | Respond |
| 2026-07-21 13:00 | KEV listing: all 60 now Act | Event | Respond |
| 2026-07-21 13:50 | 14 internet-facing services fixed | Milestone | Recover |
| 2026-07-21 16:30 | 7 services found still vulnerable | Event | Recover |
| 2026-07-25 18:00 | Last 2 fixed; incident closed | Milestone | Recover |

<a id="sec-detection_and_response"></a>

# Detection and Response

**Detection.** The vulnerability feed that product security subscribes to matched the advisory's package URL and version range against the component inventory at 07:52 and paged the on-call engineer, who declared severity 1 at 08:05 [2]. The saved query of the "are we affected" runbook, rehearsed every quarter since the runbook was written and used for real in the XML library event, returned 60 components in production images with their environments and owners 20 minutes later [5] [1].

**Choice of response.** Playbook PB-07 version 1.0 stopped at the inventory query. Three ways forward were compared in the first hour: a war room in which teams search and patch by hand, a gateway rule alone, and a graph-driven update with an interim mitigation [1]. The first had cost nine days in 2021; the second leaves the library in place and is bypassable. The third depended on current SBOMs, the dependency graph and the update tooling, all of which were in place, so it was chosen.

**Classification.** The retailer uses an SSVC tree adapted from CISA's: exposure is an added decision point, and the service tier stands for mission impact [6] [7]. At 09:30 the inputs were: exploitation *proof of concept*, with reports of attacks elsewhere not yet confirmed; automatable *yes*; technical impact *total*; exposure *open* for 14 services and *controlled* for 46 components reachable only from inside the cluster. The adapted tree gives Act for proof of concept, automatable, total impact and open exposure, and Attend for the same inputs with controlled exposure. When the vulnerability was added to the KEV catalogue on day two, exploitation became *active*, which with total impact gives Act whatever the exposure, and the 46 were raised to Act [1] [8].

**Containment.** A gateway rule blocking the known exploit payload was deployed at 11:00, within three hours [1]. It counted as the mitigation for the 14 internet-facing services only. The internal components had no comparable control: there is no gateway between internal callers, and disabling the affected endpoints would have stopped checkout. This gap is recorded under corrective actions.

**Eradication.** The platform team updated the JSON library's version in the central JVM platform file, then released the four internal libraries that bundled it. The update tooling then opened pull requests on every dependant, in the order of the dependency graph, so that no service was updated to an internal library that still carried the flaw [1] [9].

**Verification.** On day two the dashboard showed seven services as fixed because their dependency files referenced the new platform file version. A runtime scan of production images still found the vulnerable library in all seven [1]. They used a shared internal library that declared its own version override, which took precedence over the platform file. The library owner removed the override and the seven services were rebuilt the same evening; this time the SBOMs of the deployed images showed the fixed version [1]. From then on, a component counted as fixed only when the SBOM of its deployed image showed the fixed version.

**The internal components after 48 hours.** At 13:00 on 23 July, 48 hours after the internal components were raised to Act, 37 of the 46 were fixed and nine were not. Seven of the nine were tier 1 updates waiting for approval and were deployed by 18:00. Nobody saw the target pass: the status posts counted components as affected, mitigated or fixed, and did not show Act items past 48 hours. The review of 31 July recorded the seven as a missed target [2].

**The last two components.** The other two ran on a framework version that could not take the fixed library without an upgrade. They were fixed on day six, inside the 7-day target, after four days as Act with no mitigation in place. The product security lead and the head of engineering accepted that window in writing on day two, the approval level the retailer requires for Act findings, with an expiry at the 7-day target and the upgrade's progress reported twice a day; the chief information security officer was informed [4] [2]. That acceptance named only these two components.

<a id="sec-root_cause"></a>

# Root Cause

The vulnerability itself is in third-party code and outside the retailer's control. This section explains why the response had the two weaknesses it had.

**Why seven services looked fixed and were not.** The closure rule accepted the declared dependency version as evidence. A version override in a shared internal library silently undid the platform file's fix in every service that used it [9]. Only the resolved version in the built artefact, as recorded in its SBOM, shows that a fix has landed [9]. The runtime scan that caught it was a second line, not part of the closure rule.

**Why the internal components had no mitigation.** The remediation targets assume that every Act finding can be mitigated within 48 hours. For internet-facing services the gateway makes that true. For internal components the only mitigations were disabling features or isolating services, and the playbook named neither, so the response relied on the fix alone [4]. For 37 components the fix came inside 48 hours. For the two on an old framework it took four days. For seven it came a few hours late: their tier 1 owners had received the pull requests while the components were still Attend, with 30 days to fix, and nothing gave the approval a due time when they became Act [2].

**What worked, and why.** The inventory answered in 20 minutes because build-time SBOMs covered every production image and were linked to running workloads, and the runbook had been rehearsed [5]. The fix reached 58 components in four days because one platform file and four internal libraries carried it, and update tooling did the rest [1].

<a id="sec-notifications"></a>

# Notifications

No notification was owed. The chief information security officer recorded the decision at 12:00 on day one and confirmed it at closure, after legal review [2]:

- **NIS2 (Directive (EU) 2022/2555, Article 23).** Whatever the group's status under the directive, the event was not a significant incident: no service was disrupted, no financial loss arose and no compromise was found. A voluntary notification under Article 30 was considered and not made, because the vulnerability was public and listed and nothing in the estate showed attack.
- **GDPR (Regulation (EU) 2016/679, Articles 33 and 34).** No personal data breach: the log searches of the internet-facing and the internal services found no exploitation, and nothing else pointed to access to personal data.

The decision and the evidence considered are recorded in the incident record; it is reopened if exploitation is found later.

The Cyber Resilience Act did not apply: the affected components are services the retailer runs, not products with digital elements it places on the market, and none is part of the remote data processing of the loyalty app or the kitchen scales. In any case its reporting obligations for actively exploited vulnerabilities apply only from 11 September 2026 [10] [11]. The product security incident response team checked the retailer's own distributed products, the loyalty app, its SDK, and the kitchen scales firmware with its companion app, against the same query; none contained the library, and the team published a "not affected" statement for each on the advisories page on day two [2].

_No notifications recorded._

<a id="sec-corrective_actions"></a>

# Corrective Actions

<a id="tbl-corrective-actions"></a>**Table 4.** Corrective actions

| Id | Action | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| CA-01 | Close a finding only when the SBOM of the deployed image shows the fixed version | Head of platform engineering | 31 July 2026 | Done |
| CA-02 | Reject, in the build, version overrides of libraries managed by the platform file | Platform team | 21 August 2026 | In progress |
| CA-03 | Internal libraries publish their own SBOMs so dependants inherit accurate component data | Internal library owners | 30 September 2026 | In progress |
| CA-04 | Name interim mitigations for internal components (feature switch, network policy) in each tier 1 service's runbook | Engineering managers | 30 October 2026 | Planned |
| CA-05 | Upgrade the remaining services on the old framework version | Engineering managers | 18 December 2026 | Planned |
| CA-06 | Playbook PB-07 version 2.0 with the closure rule, the override check, the internal mitigation decision, a status count of Act items past 48 hours, a 24-hour due time for tier 1 approvals and the trigger on public reports of exploitation | Product security | 21 August 2026 | In progress |

CA-01 to CA-03 answer the seven services that looked fixed: the closure rule, the override itself and the component data of the library that carried it [1] [9]. CA-04 and CA-05 answer the nine internal components that passed 48 hours, and CA-06 puts both lessons into the playbook. Statuses are those of 7 August; product security reports them monthly to the chief information security officer until the last one closes [2].

<a id="sec-lessons_learned"></a>

# Lessons Learned

**Keep.** The rehearsed inventory query and the graph-driven update did what they were built for: twelve person-days instead of sixty, and six days instead of nine [1]. The SSVC decision was quick and nobody argued about scores.

**Change.** A dashboard is only as honest as its closure rule. "Fixed" now means fixed in the deployed artefact, and mitigated findings are reported apart from fixed ones [4].

**Watch.** The KEV addition on day two moved 46 components to Act at once, a day after the first reports of attacks. Playbook version 2.0 will treat credible public reports of exploitation as *active*, without waiting for the catalogue, so the clock starts with the evidence rather than with the listing [10].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 20.6: A critical library flaw across 60 services*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch20-vulnerability-management-for-software.qmd
2. DocForge secure software delivery examples (2026). *Library flaw case: assumptions*. https://github.com/cesarcastrocuba/docforge-secure-software-delivery/blob/main/cases/library-flaw/assumptions.yaml
3. National Institute of Standards and Technology (2025). *NIST SP 800-61 Rev. 3: Incident Response Recommendations and Considerations for Cybersecurity Risk Management*. https://csrc.nist.gov/pubs/sp/800/61/r3/final
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 20.3: Remediation targets and risk acceptance*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch20-vulnerability-management-for-software.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 14.6: Answering are we affected in one hour*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch14-sbom-vex-and-transparency.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 20.2: Scoring and prioritization*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch20-vulnerability-management-for-software.qmd
7. Cybersecurity and Infrastructure Security Agency (2022). *Stakeholder-Specific Vulnerability Categorization (SSVC) guide*. https://www.cisa.gov/stakeholder-specific-vulnerability-categorization-ssvc
8. Cybersecurity and Infrastructure Security Agency (2026). *Known Exploited Vulnerabilities Catalog*. https://www.cisa.gov/known-exploited-vulnerabilities-catalog
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 20.4: Patching dependencies and base images at scale*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch20-vulnerability-management-for-software.qmd
10. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 21.4: Reporting exploited vulnerabilities under the CRA*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch21-product-security-incident-response-and-disclosure.qmd
11. European Parliament and Council of the European Union (2024). *Regulation (EU) 2024/2847 (Cyber Resilience Act)*. https://eur-lex.europa.eu/eli/reg/2024/2847/oj
