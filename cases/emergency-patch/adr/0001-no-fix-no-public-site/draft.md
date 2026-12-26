# Take a site offline or make it static when nobody corrects its runtime

2026-11-13
<a id="sec-context"></a>

# Context and Problem Statement

On 21 October 2026, PHP published corrections for two flaws that let an attacker run code without an account. They covered versions 8.2 to 8.5 [1]. Five sites of the retailer ran version 7.4, which an agency had built by hand in 2021. No supplier owed them an update, and nobody knew it. One was taken over the following night (INC-2026-058) [2].

None of the five runs PHP any more. The question remains, because it will come again with a date:

- Four of ten sites in containers run PHP 8.2, whose support by the project ends on **31 December 2026** [3].
- Nine sites on three servers run PHP 8.1.2. The project no longer corrects this version. The distributor does, without changing the number, and so these sites are in order [4]. Standard support for their release ends in **May 2027** [5].
- Marketing plans six new campaign sites for 2027 [2].

What happens to a public site when nobody corrects its runtime any more, and who decides it in the hour in which it matters?

This document follows [MADR 4.0.0](https://adr.github.io/madr/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-decision_drivers"></a>

# Decision Drivers

In order of weight:

- On the day of a critical flaw, each site has a correction on the way or is not reachable. There is nothing in between.
- The rule works at night, without a meeting and without knowing whose site it is.
- The version number alone decides nothing. It would have condemned the nine sites that were corrected.
- The effort fits the value. Four of the five old sites had had no purpose since their campaigns ended.
- The platform team can carry it next to its other work.

<a id="sec-considered_options"></a>

# Considered Options

1. Build the project's emergency corrections ourselves
2. Buy extended support for old versions
3. Upgrade every old site to a supported version
4. Supported, static or offline

<a id="sec-decision_outcome"></a>

# Decision Outcome

Chosen option: "Supported, static or offline", because it is the only one that gives an answer for each site on the day of the flaw, including the sites that nobody remembers.

**Every public site is in one of three states.**

<a id="tbl-states"></a>**Table 1.** The three states

| State | Condition | On the day of a critical flaw |
| :--- | :--- | :--- |
| Supported | A named supplier corrects the runtime, and the end of this support is in the register | Update within 24 hours, otherwise offline (see the amendment on slower suppliers) |
| Static | Plain files, without a runtime of its own | Nothing to do |
| Offline | Everything else, and every name without an entry in the register | Already closed |

- **Supplier.** The PHP project, a distributor, or a company with a contract for extended support. An agency is a supplier only if its contract says how fast it corrects the runtime. "It has always worked" is no supplier.
- **Dates.** A site has a plan six months before its support ends, and has moved one month before. While the support still runs, both decision makers can accept a late plan. They do so today for the four sites on 8.2, which move by 18 December, two weeks before their support ends. For the nine sites on 8.1, the plan is due by the end of November and the move by the end of April 2027.
- **After the end date.** The platform switches the site to a notice page on that day. The register sends reminders 90, 30 and 7 days before to the owner and to their manager.
- **In an emergency.** The engineer on call takes a site offline if it has no correction, or if it has one that will not run within 24 hours. They do not need the owner's consent. They inform them within an hour.
- **Exceptions after the end of support.** At most 90 days, only with a barrier in front of the site, such as access from the company network alone. The product security lead and the head of engineering sign together. A public site without a correction gets no exception while a flaw is being attacked.
- **New campaign sites** start as static pages. A form sends its entries to the shared service for competitions, which deletes them after 90 days. An end date is part of the order.

<a id="sec-consequences"></a>

## Consequences

- Good, because "we have no update for this one" becomes a question of minutes. In October, it took until the next afternoon to learn that such sites existed.
- Good, because a static copy has no process that can be taken over. The calendar of store events was copied in a day [2].
- Good, because nobody can win time by not answering. Silence leads to the notice page.
- Bad, because a site will be switched off one day although somebody needed it. The head of marketing has accepted this in writing and wants the reminders by telephone in the last week.
- Bad, because static pages can do less. Two of the six ideas for 2027, a game with accounts and a photo contest, need a supported runtime and therefore a budget for upkeep.
- Bad, because the register is one more list that can be wrong. The daily comparison with all public names and certificates limits this. It does not see a site under a name that belongs to an agency; the contracts now forbid that.
- Neutral, because the nine sites on 8.1 may stay on their version until spring. Their distributor supplied the correction in October on the day of the release [4].

<a id="sec-confirmation"></a>

## Confirmation

- On 20 November, the platform team registers a test name without an entry. It must be reported the next morning and show the notice page by the evening.
- Once a quarter, product security picks five sites and asks the supplier named in the register when it last corrected the runtime. A supplier who cannot say is none.
- The decision is reviewed after a year, or earlier if more than three sites have an exception at the same time.

<a id="sec-pros_and_cons"></a>

# Pros and Cons of the Options

## Build the project's emergency corrections ourselves

For versions 7.4, 8.0 and 8.1, the PHP project published minimal corrections as source code, without a release [1].

- Good, because it would have closed the two flaws of October in about two days for each version [2].
- Bad, because it covers these two flaws and none of the others found since the end of support.
- Bad, because we would become the supplier of a language runtime, with one person who knows how it is built.

## Buy extended support for old versions

Distributors and specialized companies correct old versions for a fee.

- Good, because it buys time for a site that is still needed and cannot be upgraded quickly. It stays allowed as a kind of supplier.
- Bad, because it would not have helped in October. The support covers the distributor's packages, and the agency had built its own PHP.
- Bad, because as a rule for everything it pays for keeping sites that nobody needs.

## Upgrade every old site to a supported version

- Good, because it is the right answer for a site with a purpose. The four sites on 8.2 take this way.
- Bad, because the agency estimated 5 to 10 days for each of the five old sites, and four had no owner who could have tested the result [2].
- Bad, because it cannot be done in the night in which it is needed.

## Supported, static or offline

- Good, because it asks first whether a site is needed and only then how it is run.
- Good, because the state is known before the flaw is.
- Bad, because it needs a register, reminders and the courage to switch something off.

<a id="sec-more_information"></a>

# More Information

The postmortem of INC-2026-058 describes the five sites and how they were found. Playbook PB-15 uses the three states in its first steps. The *Security Architecture Handbook* recommends supported versions only, and a prepared way to take a service off the internet [6]. The decision covers PHP and every other language runtime behind a public name. It does not cover appliances: there the runtime belongs to the maker, and supplier management asks them (EP-12).

*Amended on 27 November 2026 by both decision makers.* On 19 November, nine supported sites waited for their distributor, whose package arrived 12 hours after the release of the project [7]. Our rule had one answer, offline after 24 hours, and we did not apply it, because the flaws did not apply to these sites. That was sensible and nobody had been given the right to decide it. From now on:

- A supported site may wait for its supplier up to 72 hours after the release of the project, if the product security lead and the head of engineering, or their deputies on call, agree in writing. They need one of two reasons: the flaw does not apply to this site, or only the company network can reach it. Without their consent, 24 hours remain the limit.
- The 24 hours assume a working rule at the edge. A public site that runs no correction and has no such rule goes offline after 4 hours. In October, `web-07` was attacked 12 hours and 14 minutes after the release [2].
- Once the package is there, the site runs it within 8 hours, and never later than the 24 or 72 hours. In November this took 13 and a half, because nobody was watching at night. That was our delay and no reason for a longer limit.

The test name of 20 November was reported after seven hours and showed the notice page the same evening.

# References

1. The PHP Group (2026). *PHP news archive 2026: security announcements of 20 and 21 October and 18 November*. https://www.php.net/archive/2026.php
2. DocForge secure software delivery examples (2026). *Emergency patch case: assumptions*. https://github.com/cesarcastrocuba/docforge-secure-software-delivery/blob/main/cases/emergency-patch/assumptions.yaml
3. The PHP Group (2026). *PHP supported versions*. https://www.php.net/supported-versions.php
4. Canonical (2026). *php2shell: fixes available*. https://ubuntu.com/blog/php2shell-vulnerability-fixes-available
5. Canonical (2026). *Release cycle and end of standard security maintenance*. https://ubuntu.com/about/release-cycle
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Security Architecture Handbook, Section 17.1: Application Security Reference Architecture*. https://github.com/cesarcastrocuba/handbook-security-architecture/blob/v1.11.0/manuscript/chapters/ch17-application-and-api-security.qmd
7. UbuntuUpdates.org (2026). *Package php8.1 for 22.04 LTS (jammy security): publication dates*. https://www.ubuntuupdates.org/package/core/jammy/main/security/php8.1
