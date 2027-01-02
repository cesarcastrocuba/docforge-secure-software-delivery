# The delivery platform is tier 0: what hardening it took

*Five waves, 120 deployments a week, and the repository that came in through the side door*

Head of platform engineering · 2025-07-11
# The delivery platform is tier 0: what hardening it took

<sub>ENGINEERING MANAGERS AND SECURITY OPERATIONS</sub>

Five waves, 120 deployments a week, and the repository that came in through the side door

<details>
<summary>Speaker notes</summary>

The platform that builds and deploys checkout now has the controls of a tier 0 system. This is the order we did it in, what it cost the teams, and the gap we found after we thought we were done.

</details>

## Why the platform

It held the keys to deploy every service

<sub>THE PLATFORM AT THE START</sub>

## At the start, the pipeline was the shortest path to production

### Credentials

- 14 long-lived cloud keys
- Visible to pull request builds

### Runners

- Hosted plus three shared
- Shared ones keep state

### Control

- 13 of 40 repositories unprotected
- Administrators on everyday accounts

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.14.0 Sections 1.6 and 15.1

<details>
<summary>Speaker notes</summary>

The keys, the runners and the 13 unprotected repositories come from the delivery baseline; the administrators on everyday accounts and the pull request builds with deployment secrets come from the platform team's threat model with the OWASP CI/CD risks. Nobody had tested the full path from one stolen account to production; the title is our conclusion from the two reviews.

</details>

<sub>THREE WAYS TO FIX IT</sub>

## Hardening the platform in place beat a new platform and team-by-team fixes

| Option | Covers shared runners and settings | Keeps delivery moving |
|:--- |:--- |:--- |
| Fix findings repository by repository | No | Yes, slowly |
| Migrate to a new CI/CD platform | Yes | No: months of disruption |
| Harden the existing platform as tier 0 | Yes | Yes |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.14.0 Section 15.6

<details>
<summary>Speaker notes</summary>

The cost of the chosen option is coordination across teams, staged over two quarters.

</details>

## What we did

Five waves, ordered by what one account could undo

<sub>THE ORDER</sub>

## Administrators first, keys last: later waves relied on earlier ones

- Privileged administrators; audit log; read-only job token
- Organization rulesets on branches and workflow files
- Pull request builds without secrets; ephemeral runner groups
- Federated roles replace stored cloud keys
- Remaining secrets to an external manager

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.14.0 Section 15.6

<details>
<summary>Speaker notes</summary>

Federated roles name the repository, the protected branch, the workflow and the environment, so they could only come after branches were protected. Eleven of the 14 keys were replaced this way in August and September.

</details>

<sub>RESULTS</sub>

## Four of five criteria held at acceptance, the fifth a month later

### Cost

- About 110 platform days
- About 2 days per team

### Delivery

- About 120 deploys a week
- No outage from the changes

### Controls

- Rulesets on all 40 repositories
- Last cloud keys gone in November

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.14.0 Section 15.6

<details>
<summary>Speaker notes</summary>

All runners are ephemeral, pull request builds have no secrets, and security operations receives the platform's audit log. The late criterion was the cloud keys: in October three of the 14 were still needed by a legacy image registry that accepts only static keys. They were accepted as an exception for five weeks and revoked on 14 November.

</details>

<sub>TESTED FROM THE OUTSIDE</sub>

## A purple team from a stolen laptop stopped at the trust policy

- Started from a compromised developer laptop
- Ran the year after the hardening
- Could not reach production through the pipeline
- Stopped at the deployment trust policy

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.14.0 Section 15.6

<details>
<summary>Speaker notes</summary>

The trust policy refuses a token unless it names the protected branch and the deployment environment; a pull request build never has one.

</details>

## What we missed

Protection that depends on a name

<sub>THREE MONTHS AFTER COMPLETION</sub>

## An imported repository sat outside the ruleset for four days

<a id="fig-deck-import"></a>

![Timeline. On day 0 a team imports an older repository from an acquired company's source control instance for a gift card service. It lands outside the naming pattern the ruleset targeted, so no branch protection applies, and its workflow uses a long-lived token copied from the old platform. On day 4 the weekly policy check finds it. The token is revoked, the ruleset is changed to target all repositories by default, and imports join the platform change process.](draft_files/diagram-1.svg)

Figure 1. Incident timeline diagram: The gift card repository

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.14.0 Section 15.6

<details>
<summary>Speaker notes</summary>

Day 0 is 13 January 2025. A detection on the audit log now alerts within minutes of an import or of a change that drops a repository from a ruleset.

</details>

<sub>WHAT CHANGED</sub>

## Protection is now the default, and losing it raises an alert

### Rulesets

- All repositories by default
- Exclusions named one by one

### Imports

- Through the change process
- Like any platform change

### Detection

- Coverage losses alert
- Imports get a history scan

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.14.0 Section 15.6

<details>
<summary>Speaker notes</summary>

The analyst who gets the alert for an import starts two checks: a full secret scan of the imported history and a review of its workflows. The weekly policy check stays as a second line. It found the gap; it found it four days late.

</details>

## Protect by default, then watch the exceptions

Next: the same default-on rule for runner groups and federated roles
