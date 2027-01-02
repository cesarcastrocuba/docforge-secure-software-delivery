# Detection Specification: A Checkout Repository Leaves the Protection Baseline

*Ruleset changes, exclusions, bypass actors and repositories imported into the organization*

2025-03-14
<a id="sec-goal"></a>

# Goal

Detect, within minutes, any change that leaves a checkout repository outside the organization's protection baseline: a ruleset that is deleted, loses one of its rules, is switched to evaluate mode or is given an exclusion or a bypass actor, and a repository imported or transferred into the organization. The baseline requires pull requests, one independent approval, the baseline workflow checks and no force pushes on default and release branches, and platform approval for workflow and ownership files [1].

This document follows [Alerting and Detection Strategy (ADS) framework](https://github.com/palantir/alerting-detection-strategy-framework), [MITRE ATT&CK](https://attack.mitre.org/) and [Sigma rule specification](https://github.com/SigmaHQ/sigma-specification). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-categorization"></a>

# Categorization

Weakening a ruleset is MITRE ATT&CK technique T1562.001, Impair Defenses: Disable or Modify Tools, in the Defense Evasion tactic: the ruleset is the control that stops an unreviewed change from reaching a protected branch [2]. Adding a bypass actor, or adding an account to a team that is a bypass actor, is also T1098, Account Manipulation, which ATT&CK lists under both Persistence and Privilege Escalation, because it gives an account lasting rights to skip review [2]. A repository imported into the organization is not an attack technique in itself; it is in scope because the one gap found after the platform hardening came that way [3].

<a id="tbl-detection-summary"></a>**Table 1.** The detection

| Field | Value |
| :--- | :--- |
| Detection | DET-0107 |
| Status | stable |
| Level | high |
| MITRE ATT&CK | T1562.001, T1098 |
| Data sources | Source control platform audit log, streamed to the security operations platform, Platform API: ruleset targets and exclusions |
| Owner | Detection engineering |

<a id="sec-strategy_abstract"></a>

# Strategy Abstract

The platform's audit log streams to the security operations platform [3]. The detection selects three kinds of event:

1. **Ruleset events**: a ruleset deleted, its enforcement, its rules, its target or its exclusions changed, or a bypass actor added. Changes that only tighten protection (enforcement from evaluate to active, an exclusion removed) are filtered out.
2. **Repository arrivals**: a repository imported from another source control instance, or transferred into the organization from outside it. These always alert, whatever the coverage, because the history they bring was never reviewed here.
3. **Repository and membership changes that can move coverage**: a repository renamed, its custom properties or its visibility changed, and an account added to a team that is a bypass actor of a ruleset.

For every selected event, an enrichment step calls the platform API and compares the set of repositories each ruleset covers, and the accounts that can bypass it, with the set before the event. Groups 1 and 2 alert on every event. Group 3 alerts only when that comparison shows a repository leaving a ruleset or a new account able to bypass one; a rename that leaves coverage as it was stays silent. There is no count threshold: in the checkout organization these alerts are rare, a few a month, and each one changes what protects production [4].

This rule replaces the wave 1 alert of the hardening plan on ruleset changes, which fired on every ruleset event and had no coverage comparison [1]; the wave 1 alert on administrator role changes stays as it was.

<a id="sec-technical_context"></a>

# Technical Context

Since version 1.2 of the platform hardening plan, the rulesets target all repositories by default with explicit exclusions, so a new repository created inside the organization is covered from its first commit. Before that, the ruleset targeted a naming pattern, and a repository imported from an acquired company's instance landed outside it. The weekly policy check that compares every repository with the ruleset baseline found it four days later [3]. This detection closes those four days.

The rule is written as a Sigma rule and converted for the security operations platform [5]. The action names are the platform's audit actions as mapped by the log pipeline:

```yaml
title: Checkout repository leaves the protection baseline
id: 3d0f7a52-7a43-4a7b-9b1f-6f0c2f6b1d07
status: stable
description: >
  A ruleset of the checkout organization is deleted, weakened, given an
  exclusion or a bypass actor, or a repository arrives from outside the
  organization. Repository and team membership events are selected here
  and alert only when the coverage comparison shows a loss.
author: Detection engineering
date: 2025-01-24
modified: 2025-03-14
references:
  - Platform hardening plan, version 1.2 amendment
tags:
  - attack.defense-evasion
  - attack.t1562.001
  - attack.persistence
  - attack.privilege-escalation
  - attack.t1098
logsource:
  product: source_control_platform
  service: audit
detection:
  ruleset_change:
    action:
      - ruleset.delete
      - ruleset.enforcement_change
      - ruleset.rules_change
      - ruleset.target_change
      - ruleset.exclusion_add
      - ruleset.bypass_actor_add
  tightening:
    action: ruleset.enforcement_change
    new_enforcement: active
  arrival:
    action:
      - repository.import
      - repository.transfer_in
  coverage_candidate:
    action:
      - repository.rename
      - repository.properties_change
      - repository.visibility_change
      - team.add_member
  condition: (ruleset_change and not tightening) or arrival or coverage_candidate
falsepositives:
  - Ruleset changes and imports approved through the platform change process
level: high
```

The `coverage_candidate` selection only passes events to the enrichment step; the alert for those events is raised by the comparison, not by the rule match.

The alert carries the actor, the repository or ruleset, the change ticket referenced in the event's comment if any, and the list of repositories the rulesets no longer cover after the event.

<a id="sec-blind_spots_and_assumptions"></a>

# Blind Spots and Assumptions

- The detection assumes the audit stream is complete. A gap in the stream is a blind spot; a companion rule on the security operations platform alerts on an hour without platform audit events during working hours (case C-14) [4]. At night and at weekends the platform can be quiet for longer than an hour, so a stream that stops on Friday evening is noticed on Monday morning. The weekly policy check is the second line for that case.
- The coverage comparison depends on the platform API. If the call fails, the event alerts anyway, marked as not enriched.
- It does not see protection that never existed outside the organization: a repository on an acquired company's own instance is invisible until it is imported. The acquired systems are inventoried separately.
- It does not see a long-lived token copied into a workflow, the second half of the gift card gap. Secret scanning on push and the cloud's credential report cover that.
- An attacker with an administrator account could stop the audit stream before changing a ruleset. Administrator accounts are separate privileged accounts with hardware keys [3], and a change to the audit stream is itself an alert of the platform's own rules.

<a id="sec-false_positives"></a>

# False Positives

The common benign event is a planned change by the platform team: a ruleset updated through the platform change process, or an import approved as part of an acquisition. These still alert, because the analyst cannot tell an approved change from an unapproved one without the change record. The alert shows the ticket reference when the event's comment carries one, and the analyst closes it against the change record. Renaming a repository or changing its properties usually leaves coverage as it was; those events are selected but stay silent unless the comparison shows a loss (cases C-07 and C-12). Archiving a repository is not selected (case C-08). Switching a ruleset to active mode is filtered out (case C-11). Every change to a ruleset's rules alerts, also one that adds a rule, because the event does not say in which direction the change goes.

<a id="sec-validation"></a>

# Validation

Each case was run in the platform's test organization, whose audit log streams to the test instance of the security operations platform. Case C-01 replays the actions of the gift card import.

<a id="tbl-validation-cases"></a>**Table 2.** Validation cases

| ID | Case | Expected | Result | Date |
| :--- | :--- | :--- | :--- | :--- |
| C-01 | Replay of the gift card import: a repository imported from another source control instance into the organization | Alert | Pass | 2025-03-07 |
| C-02 | A platform administrator deletes the organization ruleset in the test organization | Alert | Pass | 2025-03-07 |
| C-03 | An exclusion for one repository is added to the default-branch ruleset | Alert | Pass | 2025-03-07 |
| C-04 | A bypass actor is added to the workflow-file ruleset | Alert | Pass | 2025-03-07 |
| C-05 | The ruleset is switched from active to evaluate mode | Alert | Pass | 2025-03-07 |
| C-06 | A team creates a repository through the self-service template; the ruleset covers it | No alert | Pass | 2025-03-07 |
| C-07 | A repository is renamed inside the organization and coverage is unchanged | No alert | Pass | 2025-03-07 |
| C-08 | A repository is archived after its service is retired | No alert | Pass | 2025-03-07 |
| C-09 | The default-branch ruleset's target is narrowed from all repositories to a naming pattern | Alert | Pass | 2025-03-07 |
| C-10 | A repository is transferred into the organization from a personal account | Alert | Pass | 2025-03-07 |
| C-11 | A new ruleset is switched from evaluate to active mode | No alert | Pass | 2025-03-07 |
| C-12 | A repository is renamed to a name on the ruleset's exclusion list | Alert | Pass | 2025-03-07 |
| C-13 | An account is added to the team that is the bypass actor of the workflow-file ruleset | Alert | Pass | 2025-03-07 |
| C-14 | The test organization's audit stream is paused for one hour during working hours (companion rule) | Alert | Pass | 2025-03-07 |
| C-15 | The required approval is removed from the default-branch ruleset while the ruleset stays active | Alert | Pass | 2025-03-07 |

<a id="sec-priority"></a>

# Priority

High. A repository outside the baseline accepts unreviewed changes to its workflows, and its pipeline can deploy to production; the tier 0 classification of the platform means its control changes are treated like changes to the identity provider [6]. The volume, a few alerts a month, allows a same-hour response [4].

<a id="sec-response"></a>

# Response

The analyst first finds the change record. If there is one and the change matches it, the alert is closed with the reference. If there is none, the analyst asks the platform team on call to restore the ruleset or remove the exclusion or bypass actor, which takes minutes, and checks the repository's history since the event for pushes that skipped review and workflow changes. Any such push, or a change made by an account the platform team does not recognise, is handed to the playbook for a compromised delivery platform account.

An imported or transferred repository gets two more steps even when the change record exists, because its history was written elsewhere: a full secret scan of the whole imported history, not only of new pushes, with every credential found revoked at its issuer; and a review of every workflow file by the platform team before the repository may use the trusted or deployment runner groups. The gift card import carried a long-lived token in its workflow [3]; these two steps would have found it on the day of the import.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 15.4: Protecting source control*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch15-securing-the-ci-cd-system.qmd
2. The MITRE Corporation (2024). *MITRE ATT&CK Enterprise matrix*. https://attack.mitre.org/
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 15.6: Hardening the shared build platform*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch15-securing-the-ci-cd-system.qmd
4. DocForge secure software delivery examples (2026). *Platform tier 0 case: illustrative assumptions (cases/platform-tier-zero/assumptions.yaml)*. https://github.com/cesarcastrocuba/docforge-secure-software-delivery/blob/main/cases/platform-tier-zero/assumptions.yaml
5. SigmaHQ (2024). *Sigma rules specification*. https://github.com/SigmaHQ/sigma-specification
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 15.1: Threat model of a pipeline*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch15-securing-the-ci-cd-system.qmd
