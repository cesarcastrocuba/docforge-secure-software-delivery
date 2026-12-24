---
title: "Sixty components in six days: the JSON library flaw"
subtitle: "What the inventory and the update graph bought us, and the two gaps they did not close"
author: "Product security"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2026-09-25"
topic: "Responding to a critical vulnerability in a shared library"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: Engineering managers and the chief information security officer
# Sixty components in six days: the JSON library flaw
What the inventory and the update graph bought us, and the two gaps they did not close

Note:
On 20 July 2026 a critical remote code execution flaw was published in the JSON library almost every checkout service uses. This is how the response went, where it was faster than in 2021, and what we changed after it.

---

<!-- layout: section -->
# What happened
A critical flaw, exploit code public, in almost every JVM component

---

<!-- layout: cards -->
Kicker: Against Log4Shell in 2021
# We fixed 60 components in six days; in 2021 it took nine

## Find
- 20 minutes to 60 components
- With owners and environments

## Effort
- About 12 person-days
- Against about 60 in 2021

## Fix
- Six days, inside the 7-day target
- Nine days in 2021

Source: [@lib-handbook, Section 20.6]

Note:
In December 2021 it took nine days to find and fix the affected systems. The difference is the build-time SBOM inventory linked to running workloads and a query we rehearse every quarter.

---

<!-- layout: comparison -->
Kicker: The first hour
# The update graph beat a war room and a gateway rule alone

| Option | Fast | Removes the library |
| :--- | :--- | :--- |
| War room: teams search and patch by hand | No: nine days last time | Yes, unevenly |
| Gateway rule only | Yes | No, and bypassable |
| SBOM query, SSVC, gateway rule, then updates in graph order {.highlight} | Yes | Yes |

Source: [@lib-handbook, Section 20.6]

Note:
The chosen option needed current SBOMs, the dependency graph and update tooling. All three were in place, which is the real result of the last two years of platform work.

---

<!-- layout: content -->
<!-- condensed: keep -->
Kicker: Day by day
# Exposed services fixed in 30 hours, all sixty in six days

```diagram
type: incident-timeline
id: fig-deck-response
title: "From advisory to the last verified fix"
alt: "Timeline. Day 1 morning: the advisory is published with exploit code; 20 minutes after the incident is declared the SBOM query finds 60 affected components; within three hours a gateway rule protects the 14 internet-facing services. Day 2: the 14 internet-facing services are fixed within 30 hours, and a runtime scan finds 7 services wrongly shown as fixed. Day 4: 58 of 60 components are fixed and verified. Day 6: the last 2 are fixed after a framework upgrade."
phases: [{id: detect, label: Detect}, {id: respond, label: Respond}, {id: recover, label: Recover}]
events: [{id: adv, time: "Day 1", label: Advisory and exploit code, phase: detect}, {id: query, time: "Day 1", label: 60 components found, kind: milestone, phase: respond}, {id: rule, time: "Day 1", label: Gateway rule, kind: action, phase: respond}, {id: exposed, time: "Day 2", label: 14 exposed services fixed, kind: milestone, phase: recover}, {id: scan, time: "Day 2", label: 7 found still vulnerable, phase: recover}, {id: most, time: "Day 4", label: 58 of 60 fixed, kind: milestone, phase: recover}, {id: last, time: "Day 6", label: Last 2 fixed, kind: milestone, phase: recover}]
```

Source: [@lib-handbook, Section 20.6]

Note:
The 14 internet-facing services were fixed within 30 hours, 58 of 60 components within four days, and the last two, which needed a framework upgrade, within six days. A gateway rule protected the internet-facing services from hour three.

---

<!-- layout: section -->
# What we got wrong
Two gaps the speed hid

---

<!-- layout: content -->
Kicker: Day two
# Seven services looked fixed for a day: the dashboard trusted the declared version

- Dependency files named the new platform file
- A shared library overrode it with the old version
- A runtime scan of production images caught it
- Fixed and rebuilt the same evening

Source: [@lib-handbook, Section 20.6]

Note:
The override sat in an internal library that all seven services used. The resolved version in the built image is the only evidence that a fix has landed.

---

<!-- layout: content -->
Kicker: No gateway inside
# Internal components had no mitigation, and nine missed the 48-hour target

- Gateway protected only the 14 exposed services
- 46 internal components relied on the fix alone
- 37 were fixed within 48 hours and seven a few hours late
- Two waited four days for a framework upgrade
- Written acceptance covered only those two

Source: [@lib-assumptions]

Note:
The target is 48 hours to mitigate an Act finding, or a recorded risk acceptance when that cannot be met. No status post showed that the seven had passed it. The playbook now counts overdue components, names their owners and gives a tier 1 approval 24 hours before the head of engineering decides.

---

<!-- layout: cards -->
Kicker: What changed
# Fixed now means fixed in the image that runs

## Closure
- Deployed image SBOM only
- Mitigated shown apart

## Overrides
- Rejected in the build
- For platform-managed libraries

## Mitigation
- In tier 1 runbooks by 30 October
- Until then, a dated acceptance

Source: [@lib-assumptions]

Note:
The closure rule has applied since 31 July and the override check since 21 August, with playbook version 2.0. Naming the interim mitigations is still work for the engineering managers in this room: a feature switch or a network policy per tier 1 service, due on 30 October. Until a runbook names one, an Act component without a gateway needs a dated acceptance before the 48 hours end.

---

<!-- layout: content -->
Kicker: Our own products
# Partners asked whether our products were affected; we answered on day two

- The query covered our apps, SDK and scales too
- None included the library
- A not-affected statement went on the advisories page
- The disclosure policy now promises it for every such event

Source: [@lib-assumptions]

Note:
The statements go out as VEX documents in CSAF, so partners' tools can read them. The policy now promises one working day; in July there was no promise, and the statement was out on the second day.

---

<!-- layout: closing -->
# Know in minutes, protect in hours, close on evidence
Next: the playbook rehearsed as a tabletop exercise in the spring
