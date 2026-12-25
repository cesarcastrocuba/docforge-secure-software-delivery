---
title: "19 of 19, and what was running"
subtitle: "What the PHP flaws of October taught us about the word fixed"
author: "Product security"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2026-12-04"
topic: "An emergency update of a language runtime, and an old kernel flaw"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: Engineering managers, heads of marketing and stores
# 19 of 19, and what was running
What the PHP flaws of October taught us about the word fixed

Note:
On the evening of 21 October we reported that all our PHP sites were fixed. That was wrong, and that night we lost a server. Today is about why the number was wrong, what we have changed, and what we need from you before the holidays.

---

<!-- layout: cards -->
Kicker: Wednesday, 21 October, 19:00
# We said 19 of 19. The truth was 10 of 24

## Reported
- 19 of 19 fixed
- Five hours after the release

## Running
- 10 sites had the correction
- 9 had it only on the disk

## Unknown
- 5 sites on no list
- All on one server

Source: [@patch-assumptions]

Note:
Nobody lied and nobody was careless. The report asked the package manager, and the package manager was right: the update was installed. Nine sites went on running the old program because nobody had restarted it. Five sites were not in the count at all.

---

<!-- layout: content -->
<!-- condensed: keep -->
Kicker: The night
# The attacker needed nine minutes from the website to full control

```diagram
type: incident-timeline
id: fig-deck-night
title: "From the release to the isolated server"
alt: "Timeline. 21 October 14:00: the PHP project publishes the correction. 19:00: report of 19 of 19 and end of the search. 22 October 02:14: first request of the attacker. 02:23: full control through the kernel flaw. 03:05: 11,800 addresses copied. 13:55: discovery. 14:05: server isolated."
phases: [{id: update, label: Update}, {id: attack, label: Attack}, {id: respond, label: Response}]
events: [{id: rel, time: "21 Oct 14:00", label: Correction published, phase: update}, {id: rep, time: "21 Oct 19:00", label: Report and end of search, phase: update}, {id: inn, time: "22 Oct 02:14", label: First request, phase: attack}, {id: root, time: "22 Oct 02:23", label: Full control, phase: attack}, {id: copy, time: "22 Oct 03:05", label: "11,800 addresses copied", phase: attack}, {id: found, time: "22 Oct 13:55", label: Discovered, kind: milestone, phase: respond}, {id: cut, time: "22 Oct 14:05", label: Isolated, kind: action, phase: respond}]
```

Source: [@patch-assumptions]

Note:
Times are in UTC. Two people were checking all our public names by hand. When the report said that everything was fixed, they stopped with 17 names open. A little over an hour later they would have reached the server that was attacked in the night.

---

<!-- layout: comparison -->
Kicker: Two flaws
# The kernel update was installed on that server too, and never started

| | PHP, October 2026 | Linux kernel, July 2026 |
| :--- | :--- | :--- |
| What it gives | A way in, without an account | Full control, once inside |
| Age | Several versions, also old ones | In the kernel since 2011 |
| Correction works after | Restart of the service | Restart of the server |
| On our server | Only as source code, no package | Installed 69 days earlier {.highlight} |

Source: PHP news, case assumptions [@patch-kernel-distributor]

Note:
In July we rated the kernel flaw low, because an attacker must already be on the server. On a server with a public site, that is one flaw away. 38 of our 143 servers were still running the old kernel in October. The kernel flaw did not cause the loss of the addresses; the way in through PHP was enough for that. It cost us the logs, and a key.

---

<!-- layout: cards -->
Kicker: What it cost
# A competition from 2022 was still there to be stolen

## People
- 11,800 names and addresses
- All of them informed

## A key
- To the shop's pictures
- Twelve hours in other hands

## Work
- About 34 person-days
- Five sites offline for a day

Source: [@patch-assumptions]

Note:
The competition ended in January 2023. Nobody was asked to delete its data or its site. The key could have changed the pictures on our home page. It was used only to read two lists of files. That was luck and not protection.

---

<!-- layout: section -->
# What is different now
We ask what runs, and we say what we do not know

---

<!-- layout: content -->
Kicker: The report
# Six numbers replace the percentage, and the unknown comes first

- Names not yet checked
- Open: correction not installed
- Open: waiting for a supplier
- Installed but not running
- Running
- Offline or static

Source: [@patch-assumptions]

Note:
Open has two numbers: the correction exists and is not installed, or the supplier has not delivered it yet. A site whose server does not answer counts as open. While the first number is not zero, nobody writes done. If you get a report from us that looks unpleasant in the first hours, it is probably right.

---

<!-- layout: comparison -->
Kicker: The rule for public sites
# Every site is supported, static or offline

| State | What it means | On the day of a flaw |
| :--- | :--- | :--- |
| Supported | A supplier corrects the runtime, and the end date is known | Updated within 24 hours |
| Static | Plain files without a program | Nothing to do {.highlight} |
| Offline | Everything else | Already closed |

Source: [@patch-assumptions]

Note:
The engineer on call may take a site offline without asking you first. You hear about it within an hour. We know that this will hit a site one day that somebody needs. The head of marketing and the head of engineering have accepted that. If a supplier is late, two people may allow up to 72 hours: the product security lead and the head of engineering. They may do so only if the flaw does not apply to the site, or if only our own network reaches it. Otherwise it goes offline after 24 hours, and after 4 hours if no rule at the edge protects it.

---

<!-- layout: content -->
Kicker: 19 November
# In November the number was true in the evening and old by the morning

- After four hours: 10 of 19 running
- The other nine waited for the distributor
- Its package came at 02:07, and nobody was watching
- All 19 running after 25 hours and 40 minutes

Source: [@patch-assumptions]

Note:
Our rule allows 24 hours, and we missed it. We could have kept it if somebody had been watching the distributor that night. An alarm does that now. We had checked each of the nine sites and found no way to use the critical flaws against them. That is a judgement and not a proof. The package did not install itself, because we hold automatic updates until the memory of a server is saved. The check asked every process this time. It also found a background worker that had been running since 3 October, through the whole response, with the old version. Nothing from outside reaches it, but it was on no list either.

---

<!-- layout: section -->
# What is still open
Five tasks on our side, three requests to you

---

<!-- layout: content -->
Kicker: Our tasks
# Five things are not finished, and one has a date we cannot move

- PHP 8.2 loses support on 31 December: two sites left
- Nine sites on PHP 8.1 must move by the end of April
- Three servers without sensor and central logs
- One shared key to the picture store
- Three makers of appliances have not answered

Source: Canonical release cycle, case assumptions [@patch-php-versions]

Note:
PHP 8.2 gets no corrections from the project after 31 December. Two of the four sites have moved, the last two follow by 18 December. For the nine sites on 8.1, the distributor's support ends in May; the plan for their move was accepted on 27 November. The other three items are due on 11 December. Until then, the shared key is accepted only from our own addresses.

---

<!-- layout: cards -->
Kicker: What we need from you
# Three requests before the holidays

## Marketing
- Confirm the owner and end date we entered
- By 11 December

## Stores
- Tell us about sites a partner runs for you
- By 11 December

## Engineering
- List background workers beside services
- By 18 December

Source: [@patch-assumptions]

Note:
Every name has an entry since the middle of November; you will get the list of yours today. A name that nobody confirms shows a notice page from January. That is not a punishment; it is the only state in which we can answer for it. If you are not sure whether a site is yours, tell us, and we will find out together.

---

<!-- layout: closing -->
# Installed is not running, and a list is not the estate
The next exercise is due in May, unless a real release comes first
