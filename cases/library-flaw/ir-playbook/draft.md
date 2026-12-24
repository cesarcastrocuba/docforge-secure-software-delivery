---
title: "Incident Response Playbook: A Critical Vulnerability in a Shared Component"
subtitle: "From the advisory to a fix verified in every deployed image, for the components checkout builds"
doc_type: "ir-playbook"
playbook_id: "PB-07"
scenario: "A critical or actively exploited vulnerability is published in a third-party component that many checkout services use"
version: "2.0.0"
status: "Approved"
owner: "Product security"
review_date: "2027-02-19"
language: "en"
date: "2026-08-21"
data:
  steps: "data/steps.csv"
document_control:
  version: "2.0.0"
  status: "Approved"
  owner: "Product security"
  reviewers:
    - "Head of platform engineering"
    - "Security operations centre"
    - "PSIRT lead"
  approvers:
    - "Chief information security officer"
  history:
    - version: "1.0.0"
      date: "2026-01-16"
      author: "Product security"
      changes: "First version: trigger, severity and the rehearsed are-we-affected query; no response strategy beyond the inventory"
    - version: "2.0.0"
      date: "2026-08-21"
      author: "Product security"
      changes: "After INC-2026-031: closure only on the SBOM of the deployed image; overrides of platform-managed libraries rejected; interim mitigation or risk acceptance for components with no gateway; a status count of Act components past 48 hours; a 24-hour due time for tier 1 approvals; the SSVC outcome table printed in full; credible exploitation reports count as active without waiting for the catalogue; hand-over to the security incident process"
---

# Scope and Trigger {#sec-scope_and_trigger}

This playbook handles a critical vulnerability in a third-party component, such as a library, a runtime or a base image package, that the retailer's own services include. Its purpose is to answer "are we affected, where and who owns it" within an hour, protect what is exposed within 48 hours, and fix every affected component within the remediation target of its decision class [@lib-handbook-14-6] [@lib-handbook-20-3].

It starts when one of these arrives:

- an advisory rated critical for a component in the inventory, from the vulnerability feed, a supplier or the PSIRT's intake channels [@lib-handbook-21-1];
- a public report of exploitation for any component in the inventory, whatever its score, such as a catalogue of known exploited vulnerabilities, a statement from a national CSIRT, or a credible report with evidence from a partner [@lib-handbook-21-4];
- a request from the chief information security officer after a public event.

<!-- standards -->

It does not cover vulnerabilities in the retailer's own code, which follow the normal findings process, nor flaws in the products the retailer distributes, the loyalty app, its SDK and the kitchen scales firmware with its companion app, which the PSIRT handles under its disclosure policy (step S-14 hands those over). When evidence shows the vulnerability was exploited against the retailer's systems, the case becomes a security incident and the security incident process takes the lead (step S-17), because a vulnerability case is set up for fixing and coordination, not for forensic investigation [@lib-handbook-21-5].

# Severity and Escalation {#sec-severity_and_escalation}

Severity follows the most urgent SSVC decision among the affected components, not the score of the advisory [@lib-handbook-20-2]. Until step S-03 is complete, an advisory with exploit code or reported exploitation is run as severity 1, so nobody waits two hours for a classification before calling for help.

| Severity | When | Who is told |
| :--- | :--- | :--- |
| 1 | Any affected component is Act | Chief information security officer and head of platform engineering within one hour; engineering managers of every affected component |
| 2 | Affected components are Attend only | Engineering managers of the affected components; head of platform engineering |
| 3 | Only Track* or Track | Owners, through the findings store, with the next scheduled update as target |

: Severity of the response {#tbl-severity}

## The SSVC outcomes {#sec-ssvc-outcomes}

The tree is adapted from CISA's [@lib-ssvc]. It keeps the four outcomes, adds exposure as a decision point and uses the service tier for mission impact [@lib-handbook-20-2]. @tbl-ssvc is the whole tree: the incident lead finds the row from the advisory, which is the same for every component, and the column from the service catalogue. The outcomes are the retailer's own; when exploitation is active, none is more lenient than CISA's [@lib-assumptions].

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

: SSVC outcome by exploitation, automatable, technical impact, exposure and tier {#tbl-ssvc}

| Input | How it is read |
| :--- | :--- |
| Exploitation | *None*: no public exploit. *Proof of concept*: working code or a detailed method is public. *Active*: a catalogue of exploited vulnerabilities, a CSIRT statement or a credible report with evidence |
| Automatable | *Yes* when an attacker can find and exploit targets at scale without a person working on each one |
| Technical impact | *Total* when the attacker controls the component or reads everything it can read; otherwise *partial* |
| Exposure | *Open* when requests from the internet reach the component, directly or through the gateway; otherwise *controlled* |
| Tier | From the service catalogue. An internal library counts as controlled, with the highest tier of the services that use it; S-08 releases it before them |

: How each input is read {#tbl-ssvc-inputs}

Act means mitigated within 48 hours and fixed within 7 days, and Attend fixed within 30 days. Track and Track* are fixed with the next scheduled update; for Track* the incident lead also checks the inputs again every week, because one change would raise it [@lib-handbook-20-3] [@lib-assumptions]. The targets do not pause at weekends or during the sale freeze, which lets security fixes through on a lighter path [@lib-handbook-20-3].

## When a decision changes {#sec-severity-changes}

A component moves up as soon as its decision points change: when exploitation is reported publicly, when it turns out to be reachable from the internet, or when a VEX statement is withdrawn. Since version 2.0 a credible public report of exploitation counts as *active*; the response does not wait for the catalogue listing, which in INC-2026-031 came a day after the first reports [@lib-handbook-21-4] [@lib-handbook-20-6]. A component with a VEX "not affected" statement leaves the response; that is a finding closed with a reason, not a Track decision.

# Roles and Contacts {#sec-roles_and_contacts}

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

: Roles and contacts {#tbl-roles}

The incident lead coordinates and keeps the status; owners fix their own components. Nobody searches repositories by hand: the inventory is the only list of affected components, and a component that is not in it is reported to the platform team as an inventory gap, not fixed in silence [@lib-handbook-14-6].

# Response Steps {#sec-response_steps}

Target times run from the moment the incident lead declares the incident (awareness), except S-10, whose target is the fix target of the component's decision class. Steps in the same phase may run in parallel.

<!-- playbook-steps -->

<!-- playbook-owners -->

@fig-update-path shows the order of the eradication steps. The platform file and the internal libraries come first, because a service updated against a library that still bundles the vulnerable version needs a second round of updates [@lib-handbook-20-4].

```diagram
type: swimlane
orientation: landscape
id: fig-update-path
title: "From the advisory to a verified fix"
alt: "Product security runs the inventory query and classifies each affected component with SSVC. For internet-facing Act components the platform team deploys a gateway rule. The platform team then updates the central platform file, internal library owners release their libraries in dependency order, and product teams merge and deploy the update pull requests. The platform team verifies each component against the SBOM of its deployed image, and product security closes the finding only when that SBOM shows the fixed version."
lanes:
  - {id: security, label: Product security}
  - {id: platform, label: Platform team}
  - {id: libs, label: Library owners}
  - {id: teams, label: Product teams}
steps:
  - {id: query, lane: security, kind: task, label: "Inventory query", at: 0}
  - {id: classify, lane: security, kind: task, label: "SSVC per component", at: 1}
  - {id: gateway, lane: platform, kind: task, label: "Gateway rule", at: 1}
  - {id: platformfile, lane: platform, kind: task, label: "Update platform file", at: 2}
  - {id: release, lane: libs, kind: task, label: "Release libraries in graph order", at: 2}
  - {id: merge, lane: teams, kind: task, label: "Merge and deploy", at: 2}
  - {id: verify, lane: platform, kind: task, label: "Verify deployed SBOM", at: 3}
  - {id: close, lane: security, kind: task, label: "Close finding", at: 3}
flows:
  - {from: query, to: classify}
  - {from: classify, to: gateway, label: "Act, internet-facing"}
  - {from: classify, to: platformfile}
  - {from: platformfile, to: release}
  - {from: release, to: merge}
  - {from: merge, to: verify}
  - {from: verify, to: close, label: "fixed version"}
```

# Decision Points {#sec-decision_points}

Five decisions shape the response.

1. **Does this playbook apply (S-01)?** A critical advisory or any report of exploitation starts it. A high-severity advisory with no exploitation goes to the normal findings queue with its 30-day target [@lib-handbook-20-3].
2. **Which decision class does each component get (S-03)?** @tbl-ssvc gives the outcome. In INC-2026-031 the row was *proof of concept, automatable, total*: Act for the 14 services open to the internet, Attend for the 46 controlled components. Active exploitation on day two moved the event to the last row, Act for all 60 [@lib-handbook-20-6]. The two hours are for the exposure and tier of each component, not for a debate about the advisory. A component whose vulnerable code is present but not reachable gets a VEX "not affected" statement with its reason instead of a decision.
3. **Mitigation or acceptance (S-06)?** An Act component with no gateway in front needs another interim mitigation, such as a feature switch that turns off the affected endpoint or a network policy that limits its callers, named in advance in the component's runbook. When none exists and the fix will take more than 48 hours, the product security lead and the head of engineering decide together on a risk acceptance with an expiry of at most 90 days and progress reports, and the chief information security officer is informed; the response does not wait silently [@lib-handbook-20-3]. This decision was missing in version 1.0.
4. **Is it fixed (S-10)?** Only the SBOM of the deployed image counts. A dependency file that names the fixed version is not evidence, because an override in a shared library can take precedence over the platform file, as seven services showed in INC-2026-031 [@lib-handbook-20-6]. Since version 2.0, the build also rejects version overrides for libraries the platform file manages. A response that must force the version of a transitive dependency therefore does so in the platform file (S-07), and S-16 removes the pin when it is no longer needed [@lib-handbook-20-4].
5. **Is it an incident (S-04, S-17)?** Exploitation found in the retailer's logs, exposure of personal or payment data, or any sign of compromise of build or update infrastructure hands the case to the security incident process [@lib-handbook-21-5].

# Communication {#sec-communication}

**Inside.** The incident lead posts a status in the incident channel with six counts: affected, Act, mitigated, fixed and verified, accepted, and overdue. Mitigated components are never counted as fixed [@lib-handbook-20-3]. Overdue means Act for more than 48 hours with no mitigation, fix or acceptance; each overdue component is named, with its owner. In INC-2026-031 seven components passed the target for some hours and no post showed it [@lib-assumptions]. Engineering managers receive the list of their components and the pull requests to approve. The chief information security officer receives the same counts twice a day for severity 1.

**Suppliers.** Supplier management asks every critical delivery supplier that ships the component for a statement or a VEX document, under the contractual notification terms; a supplier that does not answer within two days is escalated through its contract [@lib-handbook-20-3] [@lib-handbook-20-6].

**Customers and partners.** Customers are not told about a vulnerability in a service the retailer runs and fixes centrally, unless their data was exposed; that would be a security incident with its own notifications. When the retailer's own distributed products are concerned, the PSIRT decides on advisories and statements under the disclosure policy, and, from 11 September 2026, on reporting under the Cyber Resilience Act [@lib-handbook-21-2] [@lib-handbook-21-4].

# Evidence Handling {#sec-evidence_handling}

The case record keeps the advisory, the inventory query and its results, each SSVC decision with its inputs, the gateway rule, every risk acceptance, the pull request list, the SBOM of each deployed image at verification, and the runtime scan report. The log searches of S-04 are run before any mitigation changes what the services log, and their queries and results are stored with a hash. This record is what an auditor of the vulnerability management process, or a later regulatory report, will ask for [@lib-handbook-20-6] [@lib-sp800-61].

# Recovery and Closure {#sec-recovery_and_closure}

The case closes when every affected component is fixed and verified by the SBOM of its deployed image, or has an approved risk acceptance with an expiry, and when every interim mitigation has been removed or turned into a tracked change with its own owner [@lib-handbook-20-3]. The incident lead closes it; the head of platform engineering confirms the verification.

# Post-Incident Review {#sec-post_incident_review}

Every severity 1 and 2 response has a review within ten working days, with the platform team, the library owners of the affected libraries, product security and the security operations centre. The review compares each target with what happened, and changes this playbook when a step was missing, late or wrong. Version 2.0 came from the review of INC-2026-031 on 31 July 2026. The are-we-affected query is rehearsed every quarter with a recent real vulnerability, and this playbook is exercised once a year as a tabletop [@lib-handbook-14-6] [@lib-assumptions].
