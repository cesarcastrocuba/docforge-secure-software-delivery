---
title: "19 of 19: an emergency patch that was not running"
summary: A flaw in PHP that needs no sign-in is attacked on the day of its fix. After five hours the retailer reports all 19 sites as fixed. In truth 10 of 24 are, and an old campaign server with a kernel update installed in August and never started is taken over that night.
source:
  title: Secure Software Delivery Handbook (release v1.11.0)
  url: https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.11.0/manuscript/chapters/ch20-vulnerability-management-for-software.qmd
  section: "20.2, 20.3, 20.4"
---
# 19 of 19: an emergency patch that was not running

This is the brief product security works from. Facts marked *(handbook 20.4)* or similar
come from the *Secure Software Delivery Handbook*; figures marked *(assumed)* are
illustrative and listed in `assumptions.yaml`. The two flaws are real and public. The
retailer, its servers and the attack on it are invented.

## 1. Enterprise and background

Quillmere Retail Group builds its checkout on the JVM. PHP is what is left at the edges:
the content platform, the careers site, the help centre, and the sites that marketing
orders for a season *(assumed)*. In July the retailer handled a flaw in a shared library,
and in August it rewrote playbook PB-07, which now trusts only the bill of materials of the
deployed image.
That works for software the platform team builds. A runtime that comes from a distributor,
or from an agency, is not in any image.

## 2. Two real flaws

- **PHP, October 2026.** The project announced a critical release less than a day ahead
  and published it on 21 October at 14:00 UTC. An attacker needs no account, and with one
  common setup no application code runs before the attack. A security firm saw attacks on
  the same day. The project named no complete protection but the update.
- **The Linux kernel, July 2026.** GhostLock, CVE-2026-43499, had been in the kernel since
  2011. Any local user becomes root. The correction works only after a restart.

Alone, the second flaw needs somebody who is already on the server. The first one provides
that somebody.

## 3. The problem

*How does the retailer close a flaw in a runtime within hours, know that it is closed on
every site, and treat the sites that were open in the meantime?*

## 4. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Know where | Public names with a known runtime and owner | All |
| Close | Sites whose running process has the fix, or that are offline | All within 24 hours *(assumed)* |
| Prove | Fixed counted from the process, not from the package | Every site |
| Look back | Sites that were open after the attacks began, examined | All within 5 days *(assumed)* |

## 5. Scope

In scope: every site of the retailer that runs PHP, the servers under them and their
kernels. Out of scope: checkout, which has no PHP, and point-of-sale systems in stores.

## 6. Stakeholders

| Stakeholder | Interest |
| --- | --- |
| Product security | Leads the response; owns both playbooks |
| Platform team | Containers, edge rules, servers and the report on updates |
| Security operations | Search for attacks, isolation, evidence |
| Marketing | Owner of the campaign sites; their agency built five of them |
| Data protection officer | Data of the people who entered a competition |
| Head of engineering | Approves exceptions together with the product security lead |
| Chief information security officer | Receives the count; approves the playbook |

## 7. What is asked of the team

1. An **incident postmortem** that explains why "19 of 19" was reported and what the kernel flaw added.
2. An **architecture decision record** on sites whose runtime nobody corrects any more.
3. A **playbook** for the next flaw in a runtime or a kernel.
4. A **presentation** for engineering managers and the heads of marketing and stores.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Incident postmortem | Request 1 |
| Architecture decision record | Request 2 |
| Incident response playbook | Request 3 |
| Presentation | Request 4 |

## Trade-offs accepted

A site can now go offline by decision of the engineer on call, without a call to its owner
first. That will hit a campaign one day. The alternative is what happened in October: a
server that nobody dared or remembered to switch off.

## Epilogue: what happened

This section is written after the fact, as of 4 December 2026; the brief above is what the
team started from.
The next critical PHP release came four weeks later, on 19 November. The retailer had 19
sites with PHP, one list, and a count that asked the processes. After four hours the report
said "10 of 19 running, 9 waiting for the distributor", which was less pleasant than in
October and true. It did not stay true: the distributor's package arrived at 02:07, and nobody
was watching. The nine sites ran it at 15:40, later than the rule in force allowed. Somebody
now watches the supplier as well. The check also found a
background worker, on a server without a site, that had been running the old version since
early October *(assumed)*.

## Provenance

The seven steps of an emergency update come from Section 20.4 of the *Secure Software
Delivery Handbook* v1.11.0, the order of patching from Section 13.1 of the *Security
Architecture Handbook*, and the check of exposed systems from Section 15.2 of the
*Detection and Incident Response Handbook*. The facts about the two flaws come from the
PHP project, Linux distributors and security researchers, cited in the documents. The rest
is listed in `assumptions.yaml`.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Security architecture cases*: [AI agents on employee laptops](https://cesarcastrocuba.github.io/docforge-security-architecture/site/agents-on-laptops/index.html)
- *Detection and incident response cases*: [Seventy-two hours of a ransomware crisis](https://cesarcastrocuba.github.io/docforge-detection-response/site/ransomware-72-hours/index.html)
- *AI software engineering cases*: [Very likely dead](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/old-pricing-module/index.html)
- *Infrastructure engineering cases*: [Ten images instead of fifty-eight, SSH keys replaced by sessions, and servers that booted without a name](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/images-and-access/index.html)
