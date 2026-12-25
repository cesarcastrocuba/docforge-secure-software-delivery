---
title: "Incident Postmortem: 19 of 19"
subtitle: "An update that was installed and not running, twice"
doc_type: "postmortem"
incident_id: "INC-2026-058"
service: "Campaign sites and all other sites on PHP"
severity: "sev2"
status: "final"
authors:
  - "Product security engineer who led the response"
  - "Platform engineer for the web servers"
  - "Analyst of security operations"
date: "2026-11-06"
started: "2026-10-22T02:14:00+00:00"
detected: "2026-10-22T13:55:00+00:00"
mitigated: "2026-10-22T15:15:00+00:00"
resolved: "2026-10-23T17:00:00+00:00"
language: "en"
diagram_style: classic
data:
  timeline: "data/timeline.csv"
  actions: "data/actions.csv"
document_control:
  version: "1.1.0"
  status: "Final"
  owner: "Product security"
  reviewers:
    - "Platform team"
    - "Security operations"
    - "Head of marketing"
    - "Data protection officer"
  approvers:
    - "Chief information security officer"
  history:
    - version: "1.0.0"
      date: "2026-11-06"
      author: "Product security"
      changes: "Final version after the review of 4 November"
    - version: "1.1.0"
      date: "2026-11-27"
      author: "Product security"
      changes: "State of the actions and the result of the next critical PHP release"
---

# Summary {#sec-summary}

On Wednesday, 21 October 2026, at 19:00 UTC, product security told the chief information security officer that all 19 sites on PHP were fixed, five hours after the release of the update. **At this moment, 10 of 24 were.** Nine sites had the corrected package on their disks and the old program in memory. Five more were on no list.

Seven hours later, an attacker took over the server with these five, `web-07`. They came in through the PHP flaw that everybody was working on. They then became administrator of the server through an older flaw in the Linux kernel. The corrected kernel had lain on the disk of this server since 14 August. Nobody had restarted it [@patch-assumptions].

**It is the same mistake twice: we counted what was installed and not what was running.** The attacker copied the names and addresses of 11,800 people who had entered a competition in 2022. They also held a key with which they could have changed the pictures on the home page of the shop. They did not use it for that.

All times in this report are in UTC.

<!-- postmortem-metrics -->

The time to detect counts from the first request of the attacker. The server was cut off after 10 minutes, at 14:05. We count the incident as mitigated only at 15:15, when the stolen key to the image store stopped working. We rated the incident SEV-2: personal data was lost, and the shop itself was not affected. SEV-1 is kept for incidents that stop sales or concern customer accounts. Resolved means that every name has a page again, now without PHP. The server itself was deleted a week later.

<!-- standards -->

# Impact {#sec-impact}

| Measure | Value |
| :--- | :--- |
| Personal data copied | Name, e-mail address and postcode of 11,800 entrants |
| Sites on the server | Five, all offline for 27 hours |
| Key to the shared image store | In the attacker's hands for 12 hours; two lists of files read, nothing written |
| Other sites open after the release | Ten for up to 4 hours and 40 minutes, nine for almost 19 hours; no trace of an attack found |
| Side effect of our own rule at the edge | No customer could send a photo with a review for 90 minutes |
| Work | About 34 person-days until 6 November |

: Impact [@patch-assumptions] {#tbl-impact}

No payment data, passwords or orders were on the server. The data protection officer notified the authority 40 hours after we knew of the copy, within the 72 hours of the regulation [@patch-gdpr]. They judged the risk for the people as not high, so the law did not demand a message to each of them. We wrote to all 11,800 anyway, because such lists are used for false prize letters.

# Contributing Factors {#sec-contributing_factors}

| Factor | What was there | Why it did not help |
| :--- | :--- | :--- |
| Notice of the PHP project | Less than a day of warning [@patch-php-news] | We used it well: 19 sites listed, people called in |
| List of sites | Bills of materials of our images and the package list of our servers | The agency had built its PHP by hand into a folder. Neither source looks there |
| Comparison of public names | 61 names, each to be matched with a runtime | It was stopped at 19:00 with 17 names open, because the status said "done" |
| Rule at the edge | Blocks the known form of the attack | The names of `web-07` led straight to the server and not through the edge |
| Packages of the distributor | Installed on three servers by 16:05 | A setting forbids packages to restart services during the day. It was made in 2023, after a restart in the pre-Christmas sale |
| Kernel update in summer | Installed on 143 of 143 servers by the end of August | 38 servers were still running the old kernel in October |
| Outbound traffic | Free for every server in the zone of the campaign sites | The data left without an obstacle |
| Sensor and central logs | Part of the standard image | `web-07` was older than the standard image |
| End of the competition | January 2023 | Nobody was asked to delete the data or the site |

: Factors and why they did not help [@patch-assumptions] {#tbl-factors}

# Root Causes {#sec-root_causes}

**"Fixed" was a statement about a disk.** Our report asks the package manager, and the package manager answers truthfully: the corrected version is installed. A process that started the day before goes on with the old version until somebody restarts it. The kernel is no different; it is only restarted less often.

After the library flaw in July we had learned a similar lesson and written it into playbook PB-07: only the bill of materials of the deployed image counts. **We had made the rule for images, where installed and running are the same, and did not ask what it means for a server, where they are not.**

The figure shows the three numbers behind "19 of 19".

```diagram
type: stats
id: fig-count
title: "21 October, 19:00: what we said and what was true"
alt: "Three numbers. 19 of 19 sites reported as fixed. 10 of 24 sites were running the fixed version. 5 sites were on no list."
items:
  - {value: "19 of 19", label: "Reported as fixed"}
  - {value: "10 of 24", label: "Running the fixed version"}
  - {value: "5", label: "On no list"}
```

## What the kernel flaw added {#sec-kernel}

GhostLock, CVE-2026-43499, had been in the kernel since 2011. It needs a user on the server and gives this user full control [@patch-kernel-distributor]. In July, working code for it was public [@patch-kernel-news]. We rated it "Track", the lowest class, because an attacker must already be on the server: we read every server as "controlled", also those that answer the internet. That holds only while the kernel flaw is looked at alone. **On a server that answers the internet, the condition "already on the server" is one flaw away.**

| With the PHP flaw alone | With both |
| :--- | :--- |
| Files and database access of all five sites, which shared one user | The same |
| The competition's data | The same |
| – | The key to the shared image store, in the administrator's folder |
| – | The private keys of the certificates for the five names |
| – | The logs of the server, which were emptied |

: What the attacker reached, and through which flaw [@patch-assumptions] {#tbl-chain}

So the kernel update would not have saved the 11,800 addresses. It would have kept the keys and the logs out of reach. We are not alone with this pattern. Researchers documented an attacker who, from 23 October, took over 24 firewalls and one management server. This attacker used the same PHP flaws first and then a different flaw in the kernel, CVE-2026-46300 [@patch-chain-report].

# Trigger {#sec-trigger}

The publication of two critical flaws in PHP, CVE-2026-109618 and CVE-2026-109619, on 21 October at 14:00. An attacker needs no account, and in one common setup the attack takes effect before any code of the site runs [@patch-php-news]. A security firm saw attacks on the same day [@patch-php-attacks].

# Resolution {#sec-resolution}

| Option for the server | For | Against | Decision |
| :--- | :--- | :--- | :--- |
| Restart it at once | Ends the attacker's processes and starts the new kernel | Deletes the memory, the best record left after the logs were emptied | Rejected |
| Update PHP and clean up | The sites stay online | For this version there is only a correction in source code, which we would have to build ourselves [@patch-php-news]; no proof that nothing is left behind | Rejected |
| **Isolate, copy memory and disk, then delete** | Evidence kept; nothing of the attacker survives | Five sites offline | Chosen |

: Options on 22 October at 14:00 [@patch-assumptions] {#tbl-options}

The server was cut off from the network ten minutes after the discovery and kept running until its memory and disk had been copied. The key was replaced 25 minutes after that, and the new one is accepted only from our own addresses. The certificates were revoked and issued again by 16:10. The databases of the five sites ran on the server itself and went with it. The server had three local accounts, whose passwords were used nowhere else, and no private login keys of administrators. The image store keeps every version of every file, and a comparison showed no change. **Did the attacker go further into our network?** We searched the firewall records of the 11 hours and 42 minutes between full control and isolation. Inside our network, `web-07` could reach only the name service and the update server, and there was no attempt to reach anything else. Connections to the internet were not restricted, and that is how the data left.

Four campaign sites now show one page: the campaign has ended. The fifth, the calendar of store events, is still needed. It came back on 23 October as a static copy without PHP.

**Interim settings were not used.** The project had also published settings that close single paths of the attack, and said that they do not make an installation safe [@patch-php-news]. For the nineteen sites, the corrected versions were there within about two hours, and we went for them. The settings would not have shown us our mistake: the important one works only after every worker has been restarted, and these were the processes that nobody restarted. For `web-07` they would have helped only if we had known the server. PB-15 now uses them for sites that must wait.

**The nineteen other sites were treated as open.** The three servers were restarted on the morning of 22 October, after memory and logs had been saved. None of the three was among the 38 with an old kernel. We searched the copies and the records of the firewall for new files, jobs, accounts and connections, as the handbook describes [@patch-response-15-2], and found none. For the ten sites in containers, we could examine only the central logs and the records at the edge: the old containers had been deleted with the update, and their memory with them. This search ended on 26 October without a finding. We replaced the passwords and keys of all nineteen sites, 54 in total, because an open process can be read without a trace.

# Detection {#sec-detection}

| Who could have known | When | What became of it |
| :--- | :--- | :--- |
| The list of names | 21 October, 19:00 | The name of the competition was among the 17 still open |
| The firewall | 22 October, 02:31 | Recorded a connection from `web-07` to an unknown address. Nobody is alerted by a server that is on no watch list |
| The image store | 22 October, 03:22 | Recorded the key from an unknown address. The key may be used from anywhere |
| The platform engineer | 22 October, 08:10 | Compared the start time of the processes with the time of the installation, out of doubt and not by order. Found the nine sites |
| The two people with the list | 22 October, 13:20 | Found the five names, then the server, then the connection |

: Five chances [@patch-assumptions] {#tbl-chances}

At 19:00, two people had needed about three hours for 44 names. The remaining 17 took 70 minutes when they were taken up again. That was not until 12:10 the next day, because in the morning both were busy with the nine sites. **The status report did not only describe the work wrongly; it ended the work.** No one made a mistake by going home. They had been told that it was done.

# Action Items {#sec-action_items}

<!-- postmortem-actions -->

# Lessons Learned {#sec-lessons_learned}

## What went well {#sec-went_well}

- The notice of the evening before was used: people, list and rule at the edge were ready when the release came.
- Ten sites in containers were rebuilt and running in under five hours. Their hosts are replaced every two weeks, so none still ran the old kernel.
- Nobody restarted `web-07` in the first shock. Without its memory we might never have learned of the second flaw.

## What went wrong {#sec-went_wrong}

- We reported a percentage of a list and did not say that the list itself was being checked.
- The rule at the edge was too tight and stopped photos of customers. It was released without a test, which was right, and without anybody watching it, which was not.
- The key was replaced only after the copy of the memory, 70 minutes after the isolation. It could have been done at once and by somebody else.
- A competition that ended in January 2023 still had its data in October 2026.

## Where we got lucky {#sec-got_lucky}

- The key could write. A changed picture on the home page would have reached every customer.
- The attacker needed the server for a list of addresses. With the same access, another would have stayed quietly.

# Timeline {#sec-timeline}

<!-- postmortem-timeline -->

# Supporting Information {#sec-supporting_information}

- Copies of the memory and disk of `web-07` with their checksums, kept until the end of 2027.
- The list of 61 names with the time of each check.
- Assessment of the data protection officer. The incident was also assessed under the national law that implements the NIS2 directive, which asks for an early warning within 24 hours if an incident is significant [@patch-nis2]. It was judged not significant; the reasons are on file [@patch-assumptions].

*Added on 27 November 2026.* The next critical PHP release came on 19 November [@patch-php-news]. The count now comes from the processes. After four hours it read "10 of 19 running, 9 waiting for the distributor", and that was true. The distributor published its package at 02:07 in the night [@patch-package-dates]. PB-15 holds automatic updates of PHP on exposed servers until their memory is saved, so nothing was installed by itself, and nobody was watching. At 08:30 our report still said "waiting for the distributor", and it was wrong again. An engineer noticed at 09:00, and the last site ran the package at 15:40, 25 hours and 40 minutes after the release. **Our own rule allowed 24 hours, and 13 and a half of the hours were ours and not the distributor's.** An alarm now watches the supplier (EP-16). For the first time, the check asked all processes and not only those of the 19 sites. It found a worker that sends invitations to write reviews. It had been running since 3 October on the old version, on a fourth server that we had struck off the list in October because it has no site. No request from outside reaches it. It was restarted, and its three secrets were replaced [@patch-assumptions].
