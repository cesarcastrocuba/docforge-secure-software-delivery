---
title: "Detection Specification: A Checkout Repository Leaves the Protection Baseline"
subtitle: "Ruleset changes, exclusions, bypass actors and repositories imported into the organization"
doc_type: "detection-spec"
detection_id: "DET-0107"
status: "stable"
level: "high"
attack:
  - "T1562.001"
  - "T1098"
data_sources:
  - "Source control platform audit log, streamed to the security operations platform"
  - "Platform API: ruleset targets and exclusions"
owner: "Detection engineering"
version: "1.1.0"
language: "en"
date: "2025-03-14"
data:
  cases: "data/cases.csv"
document_control:
  version: "1.1.0"
  status: "Stable"
  owner: "Detection engineering"
  reviewers:
    - "Platform team"
    - "Security operations centre"
  history:
    - version: "1.0.0"
      date: "2025-01-24"
      author: "Detection engineering"
      changes: "First version after the gift card repository import; status test"
    - version: "1.1.0"
      date: "2025-03-14"
      author: "Detection engineering"
      changes: "Fifteen validation cases passed; coverage difference added for repository events and bypass team membership; changes to a ruleset's rules added; tightening changes filtered; status stable"
---

# Goal {#sec-goal}

Detect, within minutes, any change that leaves a checkout repository outside the organization's protection baseline: a ruleset that is deleted, loses one of its rules, is switched to evaluate mode or is given an exclusion or a bypass actor, and a repository imported or transferred into the organization. The baseline requires pull requests, one independent approval, the baseline workflow checks and no force pushes on default and release branches, and platform approval for workflow and ownership files [@plat-handbook-15-4].

<!-- standards -->

# Categorization {#sec-categorization}

Weakening a ruleset is MITRE ATT&CK technique T1562.001, Impair Defenses: Disable or Modify Tools, in the Defense Evasion tactic: the ruleset is the control that stops an unreviewed change from reaching a protected branch [@plat-attack]. Adding a bypass actor, or adding an account to a team that is a bypass actor, is also T1098, Account Manipulation, which ATT&CK lists under both Persistence and Privilege Escalation, because it gives an account lasting rights to skip review [@plat-attack]. A repository imported into the organization is not an attack technique in itself; it is in scope because the one gap found after the platform hardening came that way [@plat-handbook-15-6].

<!-- detection-summary -->

# Strategy Abstract {#sec-strategy_abstract}

The platform's audit log streams to the security operations platform [@plat-handbook-15-6]. The detection selects three kinds of event:

1. **Ruleset events**: a ruleset deleted, its enforcement, its rules, its target or its exclusions changed, or a bypass actor added. Changes that only tighten protection (enforcement from evaluate to active, an exclusion removed) are filtered out.
2. **Repository arrivals**: a repository imported from another source control instance, or transferred into the organization from outside it. These always alert, whatever the coverage, because the history they bring was never reviewed here.
3. **Repository and membership changes that can move coverage**: a repository renamed, its custom properties or its visibility changed, and an account added to a team that is a bypass actor of a ruleset.

For every selected event, an enrichment step calls the platform API and compares the set of repositories each ruleset covers, and the accounts that can bypass it, with the set before the event. Groups 1 and 2 alert on every event. Group 3 alerts only when that comparison shows a repository leaving a ruleset or a new account able to bypass one; a rename that leaves coverage as it was stays silent. There is no count threshold: in the checkout organization these alerts are rare, a few a month, and each one changes what protects production [@plat-assumptions].

This rule replaces the wave 1 alert of the hardening plan on ruleset changes, which fired on every ruleset event and had no coverage comparison [@plat-handbook-15-4]; the wave 1 alert on administrator role changes stays as it was.

# Technical Context {#sec-technical_context}

Since version 1.2 of the platform hardening plan, the rulesets target all repositories by default with explicit exclusions, so a new repository created inside the organization is covered from its first commit. Before that, the ruleset targeted a naming pattern, and a repository imported from an acquired company's instance landed outside it. The weekly policy check that compares every repository with the ruleset baseline found it four days later [@plat-handbook-15-6]. This detection closes those four days.

The rule is written as a Sigma rule and converted for the security operations platform [@plat-sigma]. The action names are the platform's audit actions as mapped by the log pipeline:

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

# Blind Spots and Assumptions {#sec-blind_spots_and_assumptions}

- The detection assumes the audit stream is complete. A gap in the stream is a blind spot; a companion rule on the security operations platform alerts on an hour without platform audit events during working hours (case C-14) [@plat-assumptions]. At night and at weekends the platform can be quiet for longer than an hour, so a stream that stops on Friday evening is noticed on Monday morning. The weekly policy check is the second line for that case.
- The coverage comparison depends on the platform API. If the call fails, the event alerts anyway, marked as not enriched.
- It does not see protection that never existed outside the organization: a repository on an acquired company's own instance is invisible until it is imported. The acquired systems are inventoried separately.
- It does not see a long-lived token copied into a workflow, the second half of the gift card gap. Secret scanning on push and the cloud's credential report cover that.
- An attacker with an administrator account could stop the audit stream before changing a ruleset. Administrator accounts are separate privileged accounts with hardware keys [@plat-handbook-15-6], and a change to the audit stream is itself an alert of the platform's own rules.

# False Positives {#sec-false_positives}

The common benign event is a planned change by the platform team: a ruleset updated through the platform change process, or an import approved as part of an acquisition. These still alert, because the analyst cannot tell an approved change from an unapproved one without the change record. The alert shows the ticket reference when the event's comment carries one, and the analyst closes it against the change record. Renaming a repository or changing its properties usually leaves coverage as it was; those events are selected but stay silent unless the comparison shows a loss (cases C-07 and C-12). Archiving a repository is not selected (case C-08). Switching a ruleset to active mode is filtered out (case C-11). Every change to a ruleset's rules alerts, also one that adds a rule, because the event does not say in which direction the change goes.

# Validation {#sec-validation}

Each case was run in the platform's test organization, whose audit log streams to the test instance of the security operations platform. Case C-01 replays the actions of the gift card import.

<!-- validation-cases -->

# Priority {#sec-priority}

High. A repository outside the baseline accepts unreviewed changes to its workflows, and its pipeline can deploy to production; the tier 0 classification of the platform means its control changes are treated like changes to the identity provider [@plat-handbook-15-1]. The volume, a few alerts a month, allows a same-hour response [@plat-assumptions].

# Response {#sec-response}

The analyst first finds the change record. If there is one and the change matches it, the alert is closed with the reference. If there is none, the analyst asks the platform team on call to restore the ruleset or remove the exclusion or bypass actor, which takes minutes, and checks the repository's history since the event for pushes that skipped review and workflow changes. Any such push, or a change made by an account the platform team does not recognise, is handed to the playbook for a compromised delivery platform account.

An imported or transferred repository gets two more steps even when the change record exists, because its history was written elsewhere: a full secret scan of the whole imported history, not only of new pushes, with every credential found revoked at its issuer; and a review of every workflow file by the platform team before the repository may use the trusted or deployment runner groups. The gift card import carried a long-lived token in its workflow [@plat-handbook-15-6]; these two steps would have found it on the day of the import.
