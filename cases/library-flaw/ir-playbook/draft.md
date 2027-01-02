# Incident Response Playbook: A Critical Vulnerability in a Shared Component

*From the advisory to a fix verified in every deployed image, for the components checkout builds*

2026-08-21
<a id="sec-scope_and_trigger"></a>

# Scope and Trigger

This playbook handles a critical vulnerability in a third-party component, such as a library, a runtime or a base image package, that the retailer's own services include. Its purpose is to answer "are we affected, where and who owns it" within an hour, protect what is exposed within 48 hours, and fix every affected component within the remediation target of its decision class [1] [2].

It starts when one of these arrives:

- an advisory rated critical for a component in the inventory, from the vulnerability feed, a supplier or the PSIRT's intake channels [3];
- a public report of exploitation for any component in the inventory, whatever its score, such as a catalogue of known exploited vulnerabilities, a statement from a national CSIRT, or a credible report with evidence from a partner [4];
- a request from the chief information security officer after a public event.

This document follows [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) and ISO/IEC 27035-2:2023. It is aligned with their structure and vocabulary; it is not a certification of conformance.

It does not cover vulnerabilities in the retailer's own code, which follow the normal findings process, nor flaws in the products the retailer distributes, the loyalty app, its SDK and the kitchen scales firmware with its companion app, which the PSIRT handles under its disclosure policy (step S-14 hands those over). When evidence shows the vulnerability was exploited against the retailer's systems, the case becomes a security incident and the security incident process takes the lead (step S-17), because a vulnerability case is set up for fixing and coordination, not for forensic investigation [5].

<a id="sec-severity_and_escalation"></a>

# Severity and Escalation

Severity follows the most urgent SSVC decision among the affected components, not the score of the advisory [6]. Until step S-03 is complete, an advisory with exploit code or reported exploitation is run as severity 1, so nobody waits two hours for a classification before calling for help.

<a id="tbl-severity"></a>**Table 1.** Severity of the response

| Severity | When | Who is told |
| :--- | :--- | :--- |
| 1 | Any affected component is Act | Chief information security officer and head of platform engineering within one hour; engineering managers of every affected component |
| 2 | Affected components are Attend only | Engineering managers of the affected components; head of platform engineering |
| 3 | Only Track* or Track | Owners, through the findings store, with the next scheduled update as target |

<a id="sec-ssvc-outcomes"></a>

## The SSVC outcomes

The tree is adapted from CISA's [7]. It keeps the four outcomes, adds exposure as a decision point and uses the service tier for mission impact [6]. [Table 2](#tbl-ssvc) is the whole tree: the incident lead finds the row from the advisory, which is the same for every component, and the column from the service catalogue. The outcomes are the retailer's own; when exploitation is active, none is more lenient than CISA's [8].

<a id="tbl-ssvc"></a>**Table 2.** SSVC outcome by exploitation, automatable, technical impact, exposure and tier

| Exploitation | Automatable | Technical impact | Open, tier 1 | Open, tier 2 or 3 | Controlled, tier 1 | Controlled, tier 2 or 3 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| None | No | Partial | Track | Track | Track | Track |
| None | No | Total | Track* | Track | Track | Track |
| None | Yes | Partial | Track* | Track | Track | Track |
| None | Yes | Total | Attend | Track* | Track* | Track |
| Proof of concept | No | Partial | Track* | Track | Track | Track |
| Proof of concept | No | Total | Attend | Track* | Track* | Track |
| Proof of concept | Yes | Partial | Attend | Track* | Track* | Track |
| Proof of concept | Yes | Total | Act | Act | Attend | Attend |
| Active | No | Partial | Act | Attend | Attend | Attend |
| Active | Yes | Partial | Act | Act | Act | Attend |
| Active | Yes or no | Total | Act | Act | Act | Act |

<a id="tbl-ssvc-inputs"></a>**Table 3.** How each input is read

| Input | How it is read |
| :--- | :--- |
| Exploitation | *None*: no public exploit. *Proof of concept*: working code or a detailed method is public. *Active*: a catalogue of exploited vulnerabilities, a CSIRT statement or a credible report with evidence |
| Automatable | *Yes* when an attacker can find and exploit targets at scale without a person working on each one |
| Technical impact | *Total* when the attacker controls the component or reads everything it can read; otherwise *partial* |
| Exposure | *Open* when requests from the internet reach the component, directly or through the gateway; otherwise *controlled* |
| Tier | From the service catalogue. An internal library counts as controlled, with the highest tier of the services that use it; S-08 releases it before them |

Act means mitigated within 48 hours and fixed within 7 days, and Attend fixed within 30 days. Track and Track* are fixed with the next scheduled update; for Track* the incident lead also checks the inputs again every week, because one change would raise it [2] [8]. The targets do not pause at weekends or during the sale freeze, which lets security fixes through on a lighter path [2].

<a id="sec-severity-changes"></a>

## When a decision changes

A component moves up as soon as its decision points change: when exploitation is reported publicly, when it turns out to be reachable from the internet, or when a VEX statement is withdrawn. Since version 2.0 a credible public report of exploitation counts as *active*; the response does not wait for the catalogue listing, which in INC-2026-031 came a day after the first reports [4] [9]. A component with a VEX "not affected" statement leaves the response; that is a finding closed with a reason, not a Track decision.

<a id="sec-roles_and_contacts"></a>

# Roles and Contacts

<a id="tbl-roles"></a>**Table 4.** Roles and contacts

| Role | Who | How to reach them |
| :--- | :--- | :--- |
| Incident lead | Product security engineer on call; the second on the rota after 15 minutes without an answer, then the head of product security | Paging rota "product-security" |
| Platform team | Platform engineer on call; the head of platform engineering after 15 minutes without an answer | Paging rota "platform" |
| Internal library owners | Named owner of each internal library in the service catalogue | Library channel; page for severity 1 |
| Engineering managers | Manager of each affected component | Service catalogue |
| SOC analyst | Analyst on shift | Security operations queue |
| Supplier management | Supplier manager for each critical delivery supplier | Supplier register |
| PSIRT lead | Lead of the product security incident response team | PSIRT rota |
| Approvers of risk acceptance for Act | Product security lead and head of engineering together; the CISO is informed | Phone for severity 1 |

The incident lead coordinates and keeps the status; owners fix their own components. Nobody searches repositories by hand: the inventory is the only list of affected components, and a component that is not in it is reported to the platform team as an inventory gap, not fixed in silence [1].

<a id="sec-response_steps"></a>

# Response Steps

Target times run from the moment the incident lead declares the incident (awareness), except S-10, whose target is the fix target of the component's decision class. Steps in the same phase may run in parallel.

<a id="tbl-playbook-steps"></a>**Table 5.** Response steps by phase

| Phase | ID | Action | Owner | Decision | Evidence | Target time |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Detect | S-01 | Confirm the advisory: affected package and version range; exploit code public or not; exploitation reported or not | Product security on call | Critical severity or exploitation reported anywhere starts this playbook; otherwise the finding goes to the normal queue | Advisory and feed record in the case | 15 min |
| Analyse | S-02 | Run the saved inventory query by package URL and version range over production images and supplied software | Product security on call | — | Query and its results with environments and owners | 1 hour |
| Analyse | S-03 | Classify each affected component with the retailer's adapted SSVC tree (exploitation; automatable; technical impact; exposure from the service catalogue; tier as mission impact) | Product security on call | The outcome is read from the SSVC outcome table in section Severity and Escalation; an input that is not known yet takes its worse value. A VEX not-affected statement with its reason removes the component from the response; it is not Track | SSVC inputs and decision per component | 2 hours |
| Analyse | S-04 | Search gateway and application logs of the Act components for the published payload since publication; the gateway rule of S-05 blocks requests but does not change these logs | SOC analyst | Any match from outside the retailer's own tests hands the case to the security incident process (step S-17) | Search queries and results | 4 hours |
| Analyse | S-17 | Hand over to the security incident process when exploitation in the estate is found; product security stays as the fix owner | Incident lead | — | Hand-over note in both cases | Immediately on evidence |
| Contain | S-05 | Deploy a gateway rule for the known payload in front of every internet-facing Act component | Platform team | — | Rule id and deployment record | 3 hours |
| Contain | S-06 | For each Act component with no gateway in front: apply the interim mitigation named in its runbook or record that none exists | Engineering manager of the component | No mitigation possible and fix not expected within 48 hours: ask the product security lead and the head of engineering for a risk acceptance with an expiry of at most 90 days; the CISO is informed | Mitigation or acceptance record | 24 hours |
| Eradicate | S-07 | Update the version in the central platform file and in base images | Platform team | — | Merged change and release | 4 hours |
| Eradicate | S-08 | Release the internal libraries that bundle the component in dependency-graph order | Internal library owners | — | Library releases with their SBOMs | 8 hours |
| Eradicate | S-09 | Open update pull requests on every dependant; tier 2 and 3 merge and deploy automatically; tier 1 owners approve | Platform team | Tier 1 owners approve an Act update within 24 hours of the pull request or of the component becoming Act if that is later; after that the head of engineering decides. A dependant that cannot take the fix without an upgrade or whose deployment is rolled back goes to S-06 if not already there | Pull request list from the update tooling | 12 hours |
| Recover | S-10 | Close each finding only when the SBOM of the deployed image shows the fixed version; run a runtime scan of production images as a second line | Platform team | A dependency file that names the fixed version is not evidence | SBOM of each deployed image; scan report | 7 days for Act; 30 days for Attend |
| Recover | S-11 | Remove the gateway rule and any interim mitigation once every component behind it is verified fixed | Platform team | — | Change record | At verification |
| Communicate | S-12 | Post status to the incident channel: affected; Act; mitigated; fixed and verified; accepted; overdue (Act for more than 48 hours and neither mitigated nor fixed nor accepted) | Incident lead | Any overdue component goes back to S-06 at once | Status posts | Every 4 hours on day one; then twice a day |
| Communicate | S-13 | Request statements or VEX from critical delivery suppliers that ship the component | Supplier management | A supplier without an answer after two days is escalated under its contract | Supplier answers | 2 days |
| Communicate | S-14 | Check the retailer's own distributed products (loyalty app; SDK; kitchen scales firmware and companion app); if affected the PSIRT opens a product case; if not it publishes a not-affected statement | PSIRT lead | From 11 September 2026: affected and actively exploited means a CRA early warning within 24 hours of awareness | Product case or published statement | 1 day |
| Learn | S-15 | Hold the post-incident review and update this playbook | Product security | — | Review record and playbook change | 10 working days |
| Learn | S-16 | Remove from the platform file any version pin added only for this response on a transitive dependency once the libraries that bring it in have caught up | Platform team | — | Merged platform file change | 30 days |

<a id="tbl-playbook-owners"></a>**Table 6.** Steps by owner

| Owner | Steps | IDs | Phases |
| :--- | ---: | :--- | :--- |
| Product security on call | 3 | S-01, S-02, S-03 | Detect, Analyse |
| SOC analyst | 1 | S-04 | Analyse |
| Platform team | 6 | S-05, S-07, S-09, S-10, S-11, S-16 | Contain, Eradicate, Recover, Learn |
| Engineering manager of the component | 1 | S-06 | Contain |
| Internal library owners | 1 | S-08 | Eradicate |
| Incident lead | 2 | S-12, S-17 | Communicate, Analyse |
| Supplier management | 1 | S-13 | Communicate |
| PSIRT lead | 1 | S-14 | Communicate |
| Product security | 1 | S-15 | Learn |

[Figure 1](#fig-update-path) shows the order of the eradication steps. The platform file and the internal libraries come first, because a service updated against a library that still bundles the vulnerable version needs a second round of updates [10].

<a id="fig-update-path"></a>

![Product security runs the inventory query and classifies each affected component with SSVC. For internet-facing Act components the platform team deploys a gateway rule. The platform team then updates the central platform file, internal library owners release their libraries in dependency order, and product teams merge and deploy the update pull requests. The platform team verifies each component against the SBOM of its deployed image, and product security closes the finding only when that SBOM shows the fixed version.](draft_files/diagram-1.svg)

Figure 1. Swimlane diagram: From the advisory to a verified fix

<a id="sec-decision_points"></a>

# Decision Points

Five decisions shape the response.

1. **Does this playbook apply (S-01)?** A critical advisory or any report of exploitation starts it. A high-severity advisory with no exploitation goes to the normal findings queue with its 30-day target [2].
2. **Which decision class does each component get (S-03)?** [Table 2](#tbl-ssvc) gives the outcome. In INC-2026-031 the row was *proof of concept, automatable, total*: Act for the 14 services open to the internet, Attend for the 46 controlled components. Active exploitation on day two moved the event to the last row, Act for all 60 [9]. The two hours are for the exposure and tier of each component, not for a debate about the advisory. A component whose vulnerable code is present but not reachable gets a VEX "not affected" statement with its reason instead of a decision.
3. **Mitigation or acceptance (S-06)?** An Act component with no gateway in front needs another interim mitigation, such as a feature switch that turns off the affected endpoint or a network policy that limits its callers, named in advance in the component's runbook. When none exists and the fix will take more than 48 hours, the product security lead and the head of engineering decide together on a risk acceptance with an expiry of at most 90 days and progress reports, and the chief information security officer is informed; the response does not wait silently [2]. This decision was missing in version 1.0.
4. **Is it fixed (S-10)?** Only the SBOM of the deployed image counts. A dependency file that names the fixed version is not evidence, because an override in a shared library can take precedence over the platform file, as seven services showed in INC-2026-031 [9]. Since version 2.0, the build also rejects version overrides for libraries the platform file manages. A response that must force the version of a transitive dependency therefore does so in the platform file (S-07), and S-16 removes the pin when it is no longer needed [10].
5. **Is it an incident (S-04, S-17)?** Exploitation found in the retailer's logs, exposure of personal or payment data, or any sign of compromise of build or update infrastructure hands the case to the security incident process [5].

<a id="sec-communication"></a>

# Communication

**Inside.** The incident lead posts a status in the incident channel with six counts: affected, Act, mitigated, fixed and verified, accepted, and overdue. Mitigated components are never counted as fixed [2]. Overdue means Act for more than 48 hours with no mitigation, fix or acceptance; each overdue component is named, with its owner. In INC-2026-031 seven components passed the target for some hours and no post showed it [8]. Engineering managers receive the list of their components and the pull requests to approve. The chief information security officer receives the same counts twice a day for severity 1.

**Suppliers.** Supplier management asks every critical delivery supplier that ships the component for a statement or a VEX document, under the contractual notification terms; a supplier that does not answer within two days is escalated through its contract [2] [9].

**Customers and partners.** Customers are not told about a vulnerability in a service the retailer runs and fixes centrally, unless their data was exposed; that would be a security incident with its own notifications. When the retailer's own distributed products are concerned, the PSIRT decides on advisories and statements under the disclosure policy, and, from 11 September 2026, on reporting under the Cyber Resilience Act [11] [4].

<a id="sec-evidence_handling"></a>

# Evidence Handling

The case record keeps the advisory, the inventory query and its results, each SSVC decision with its inputs, the gateway rule, every risk acceptance, the pull request list, the SBOM of each deployed image at verification, and the runtime scan report. The log searches of S-04 are run before any mitigation changes what the services log, and their queries and results are stored with a hash. This record is what an auditor of the vulnerability management process, or a later regulatory report, will ask for [9] [12].

<a id="sec-recovery_and_closure"></a>

# Recovery and Closure

The case closes when every affected component is fixed and verified by the SBOM of its deployed image, or has an approved risk acceptance with an expiry, and when every interim mitigation has been removed or turned into a tracked change with its own owner [2]. The incident lead closes it; the head of platform engineering confirms the verification.

<a id="sec-post_incident_review"></a>

# Post-Incident Review

Every severity 1 and 2 response has a review within ten working days, with the platform team, the library owners of the affected libraries, product security and the security operations centre. The review compares each target with what happened, and changes this playbook when a step was missing, late or wrong. Version 2.0 came from the review of INC-2026-031 on 31 July 2026. The are-we-affected query is rehearsed every quarter with a recent real vulnerability, and this playbook is exercised once a year as a tabletop [1] [8].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 14.6: Answering are we affected in one hour*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch14-sbom-vex-and-transparency.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 20.3: Remediation targets and risk acceptance*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch20-vulnerability-management-for-software.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 21.1: PSIRT services*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch21-product-security-incident-response-and-disclosure.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 21.4: Reporting exploited vulnerabilities under the CRA*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch21-product-security-incident-response-and-disclosure.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 21.5: Hand-off to incident response*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch21-product-security-incident-response-and-disclosure.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 20.2: Scoring and prioritization*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch20-vulnerability-management-for-software.qmd
7. Cybersecurity and Infrastructure Security Agency (2022). *Stakeholder-Specific Vulnerability Categorization (SSVC) guide*. https://www.cisa.gov/stakeholder-specific-vulnerability-categorization-ssvc
8. DocForge secure software delivery examples (2026). *Library flaw case: assumptions*. https://github.com/cesarcastrocuba/docforge-secure-software-delivery/blob/main/cases/library-flaw/assumptions.yaml
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 20.6: A critical library flaw across 60 services*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch20-vulnerability-management-for-software.qmd
10. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 20.4: Patching dependencies and base images at scale*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch20-vulnerability-management-for-software.qmd
11. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 21.2: Coordinated vulnerability disclosure*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch21-product-security-incident-response-and-disclosure.qmd
12. National Institute of Standards and Technology (2025). *NIST SP 800-61 Rev. 3: Incident Response Recommendations and Considerations for Cybersecurity Risk Management*. https://csrc.nist.gov/pubs/sp/800/61/r3/final
