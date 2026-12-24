---
title: "The delivery platform is tier 0: what hardening it took"
subtitle: "Five waves, 120 deployments a week, and the repository that came in through the side door"
author: "Head of platform engineering"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2025-07-11"
topic: "Hardening a shared CI/CD platform"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: Engineering managers and security operations
# The delivery platform is tier 0: what hardening it took
Five waves, 120 deployments a week, and the repository that came in through the side door

Note:
The platform that builds and deploys checkout now has the controls of a tier 0 system. This is the order we did it in, what it cost the teams, and the gap we found after we thought we were done [@plat-handbook, Section 15.6].

---

<!-- layout: section -->
# Why the platform
It held the keys to deploy every service

---

<!-- layout: cards -->
Kicker: The platform at the start
# At the start, the pipeline was the shortest path to production

## Credentials
- 14 long-lived cloud keys
- Visible to pull request builds

## Runners
- Hosted plus three shared
- Shared ones keep state

## Control
- 13 of 40 repositories unprotected
- Administrators on everyday accounts

Source: [@plat-handbook, Sections 1.6 and 15.1]

Note:
The keys, the runners and the 13 unprotected repositories come from the delivery baseline; the administrators on everyday accounts and the pull request builds with deployment secrets come from the platform team's threat model with the OWASP CI/CD risks. That one stolen account was enough is the case's own reading of those findings, not a tested attack.

---

<!-- layout: comparison -->
Kicker: Three ways to fix it
# Hardening the platform in place beat a new platform and team-by-team fixes

| Option | Covers shared runners and settings | Keeps delivery moving |
| :--- | :--- | :--- |
| Fix findings repository by repository | No | Yes, slowly |
| Migrate to a new CI/CD platform | Yes | No: months of disruption |
| Harden the existing platform as tier 0 {.highlight} | Yes | Yes |

Source: [@plat-handbook, Section 15.6]

Note:
The cost of the chosen option is coordination across teams, staged over two quarters.

---

<!-- layout: section -->
# What we did
Five waves, ordered by what one account could undo

---

<!-- layout: content -->
<!-- condensed: keep -->
Kicker: The order
# Administrators first, keys last: later waves relied on earlier ones

- Privileged administrators; audit log; read-only job token
- Organization rulesets on branches and workflow files
- Pull request builds without secrets; ephemeral runner groups
- Federated roles replace stored cloud keys
- Remaining secrets to an external manager

Source: [@plat-handbook, Section 15.6]

Note:
Federated roles name the repository, the protected branch, the workflow and the environment, so they could only come after branches were protected. Eleven of the 14 keys were replaced this way in August and September.

---

<!-- layout: cards -->
Kicker: Results
# Four of five criteria held at acceptance, the fifth a month later

## Cost
- About 110 platform days
- About 2 days per team

## Delivery
- About 120 deploys a week
- No outage from the changes

## Controls
- Rulesets on all 40 repositories
- Last cloud keys gone in November

Source: [@plat-handbook, Section 15.6]

Note:
All runners are ephemeral, pull request builds have no secrets, and security operations receives the platform's audit log. The late criterion was the cloud keys: in October three of the 14 were still needed by a legacy image registry that accepts only static keys. They were accepted as an exception for five weeks and revoked on 14 November.

---

<!-- layout: content -->
Kicker: Tested from the outside
# A purple team from a stolen laptop stopped at the trust policy

- Started from a compromised developer laptop
- Ran the year after the hardening
- Could not reach production through the pipeline
- Stopped at the deployment trust policy

Source: [@plat-handbook, Section 15.6]

Note:
The trust policy refuses a token unless it names the protected branch and the deployment environment; a pull request build never has one.

---

<!-- layout: section -->
# What we missed
Protection that depends on a name

---

<!-- layout: content -->
<!-- condensed: keep -->
Kicker: Three months after completion
# An imported repository sat outside the ruleset for four days

```diagram
type: incident-timeline
id: fig-deck-import
title: "The gift card repository"
alt: "Timeline. On day 0 a team imports an older repository from an acquired company's source control instance for a gift card service. It lands outside the naming pattern the ruleset targeted, so no branch protection applies, and its workflow uses a long-lived token copied from the old platform. On day 4 the weekly policy check finds it. The token is revoked, the ruleset is changed to target all repositories by default, and imports join the platform change process."
phases:
  - {id: change, label: Change}
  - {id: detect, label: Detect}
  - {id: respond, label: Respond}
  - {id: recover, label: Recover}
events:
  - {id: import, time: "Day 0", label: Repository imported, phase: change}
  - {id: outside, time: "Day 0", label: No ruleset; copied token, phase: change}
  - {id: found, time: "Day 4", label: Weekly check finds it, kind: milestone, phase: detect}
  - {id: revoke, time: "Day 4", label: Token revoked, kind: action, phase: respond}
  - {id: target, time: "Day 5", label: Ruleset targets all repositories, kind: action, phase: recover}
  - {id: process, time: "Day 5", label: Imports in change process, kind: action, phase: recover}
```

Source: [@plat-handbook, Section 15.6]

Note:
The handbook gives day 0 and day 4. The exact days of the revocation and the ruleset change are the case's own reading. A detection on the audit log now alerts within minutes of an import or of a change that drops a repository from a ruleset.

---

<!-- layout: cards -->
Kicker: What changed
# Protection is now the default, and losing it raises an alert

## Rulesets
- All repositories by default
- Exclusions named one by one

## Imports
- Through the change process
- Like any platform change

## Detection
- Coverage losses alert
- Imports get a history scan

Source: [@plat-handbook, Section 15.6]

Note:
The ruleset default and the change process for imports are the handbook's fixes. The detection and its response, a full secret scan of the imported history and a workflow review, are the case's own. The weekly policy check stays as a second line. It found the gap; it found it four days late.

---

<!-- layout: closing -->
# Protect by default, then watch the exceptions
Next: the same default-on rule for runner groups and federated roles
