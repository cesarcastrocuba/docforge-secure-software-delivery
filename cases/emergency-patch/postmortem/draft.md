# Incident Postmortem: 19 of 19

*An update that was installed and not running, twice*

2026-11-06
<a id="sec-summary"></a>

# Summary

On Wednesday, 21 October 2026, at 19:00 UTC, product security told the chief information security officer that all 19 sites on PHP were fixed, five hours after the release of the update. **At this moment, 10 of 24 were.** Nine sites had the corrected package on their disks and the old program in memory. Five more were on no list.

Seven hours later, an attacker took over the server with these five, `web-07`. They came in through the PHP flaw that everybody was working on. They then became administrator of the server through an older flaw in the Linux kernel. The corrected kernel had lain on the disk of this server since 14 August. Nobody had restarted it [1].

**It is the same mistake twice: we counted what was installed and not what was running.** The attacker copied the names and addresses of 11,800 people who had entered a competition in 2022. They also held a key with which they could have changed the pictures on the home page of the shop. They did not use it for that.

All times in this report are in UTC.

<a id="tbl-postmortem-metrics"></a>**Table 1.** Incident metrics

| Metric | Interval | Duration |
| :--- | :--- | ---: |
| Time to detect | Started → Detected | 11h 41m |
| Time to mitigate | Detected → Mitigated | 1h 20m |
| Time to resolve | Mitigated → Resolved | 1d 1h 45m |
| Total duration | Started → Resolved | 1d 14h 46m |
| Impact duration | Started → Mitigated | 13h 1m |

The time to detect counts from the first request of the attacker. The server was cut off after 10 minutes, at 14:05. We count the incident as mitigated only at 15:15, when the stolen key to the image store stopped working. We rated the incident SEV-2: personal data was lost, and the shop itself was not affected. SEV-1 is kept for incidents that stop sales or concern customer accounts. Resolved means that every name has a page again, now without PHP. The server itself was deleted a week later.

This document follows [Google SRE book, chapter 15 and appendix D](https://sre.google/sre-book/postmortem-culture/) and [The Site Reliability Workbook, chapter 10](https://sre.google/workbook/postmortem-culture/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-impact"></a>

# Impact

<a id="tbl-impact"></a>**Table 2.** Impact [1]

| Measure | Value |
| :--- | :--- |
| Personal data copied | Name, e-mail address and postcode of 11,800 entrants |
| Sites on the server | Five, all offline for 27 hours |
| Key to the shared image store | In the attacker's hands for 12 hours; two lists of files read, nothing written |
| Other sites open after the release | Ten for up to 4 hours and 40 minutes, nine for almost 19 hours; no trace of an attack found |
| Side effect of our own rule at the edge | No customer could send a photo with a review for 90 minutes |
| Work | About 34 person-days until 6 November |

No payment data, passwords or orders were on the server. The data protection officer notified the authority 40 hours after we knew of the copy, within the 72 hours of the regulation [2]. They judged the risk for the people as not high, so the law did not demand a message to each of them. We wrote to all 11,800 anyway, because such lists are used for false prize letters.

<a id="sec-contributing_factors"></a>

# Contributing Factors

<a id="tbl-factors"></a>**Table 3.** Factors and why they did not help [1]

| Factor | What was there | Why it did not help |
| :--- | :--- | :--- |
| Notice of the PHP project | Less than a day of warning [3] | We used it well: 19 sites listed, people called in |
| List of sites | Bills of materials of our images and the package list of our servers | The agency had built its PHP by hand into a folder. Neither source looks there |
| Comparison of public names | 61 names, each to be matched with a runtime | It was stopped at 19:00 with 17 names open, because the status said "done" |
| Rule at the edge | Blocks the known form of the attack | The names of `web-07` led straight to the server and not through the edge |
| Packages of the distributor | Installed on three servers by 16:05 | A setting forbids packages to restart services during the day. It was made in 2023, after a restart in the pre-Christmas sale |
| Kernel update in summer | Installed on 143 of 143 servers by the end of August | 38 servers were still running the old kernel in October |
| Outbound traffic | Free for every server in the zone of the campaign sites | The data left without an obstacle |
| Sensor and central logs | Part of the standard image | `web-07` was older than the standard image |
| End of the competition | January 2023 | Nobody was asked to delete the data or the site |

<a id="sec-root_causes"></a>

# Root Causes

**"Fixed" was a statement about a disk.** Our report asks the package manager, and the package manager answers truthfully: the corrected version is installed. A process that started the day before goes on with the old version until somebody restarts it. The kernel is no different; it is only restarted less often.

After the library flaw in July we had learned a similar lesson and written it into playbook PB-07: only the bill of materials of the deployed image counts. **We had made the rule for images, where installed and running are the same, and did not ask what it means for a server, where they are not.**

The figure shows the three numbers behind "19 of 19".

<a id="fig-count"></a>

![Three numbers. 19 of 19 sites reported as fixed. 10 of 24 sites were running the fixed version. 5 sites were on no list.](draft_files/diagram-1.svg)

Figure 1. Key figures diagram: 21 October, 19:00: what we said and what was true

<a id="sec-kernel"></a>

## What the kernel flaw added

GhostLock, CVE-2026-43499, had been in the kernel since 2011. It needs a user on the server and gives this user full control [4]. In July, working code for it was public [5]. We rated it "Track", the lowest class, because an attacker must already be on the server: we read every server as "controlled", also those that answer the internet. That holds only while the kernel flaw is looked at alone. **On a server that answers the internet, the condition "already on the server" is one flaw away.**

<a id="tbl-chain"></a>**Table 4.** What the attacker reached, and through which flaw [1]

| With the PHP flaw alone | With both |
| :--- | :--- |
| Files and database access of all five sites, which shared one user | The same |
| The competition's data | The same |
| – | The key to the shared image store, in the administrator's folder |
| – | The private keys of the certificates for the five names |
| – | The logs of the server, which were emptied |

So the kernel update would not have saved the 11,800 addresses. It would have kept the keys and the logs out of reach. We are not alone with this pattern. Researchers documented an attacker who, from 23 October, took over 24 firewalls and one management server. This attacker used the same PHP flaws first and then a different flaw in the kernel, CVE-2026-46300 [6].

<a id="sec-trigger"></a>

# Trigger

The publication of two critical flaws in PHP, CVE-2026-109618 and CVE-2026-109619, on 21 October at 14:00. An attacker needs no account, and in one common setup the attack takes effect before any code of the site runs [3]. A security firm saw attacks on the same day [7].

<a id="sec-resolution"></a>

# Resolution

<a id="tbl-options"></a>**Table 5.** Options on 22 October at 14:00 [1]

| Option for the server | For | Against | Decision |
| :--- | :--- | :--- | :--- |
| Restart it at once | Ends the attacker's processes and starts the new kernel | Deletes the memory, the best record left after the logs were emptied | Rejected |
| Update PHP and clean up | The sites stay online | For this version there is only a correction in source code, which we would have to build ourselves [3]; no proof that nothing is left behind | Rejected |
| **Isolate, copy memory and disk, then delete** | Evidence kept; nothing of the attacker survives | Five sites offline | Chosen |

The server was cut off from the network ten minutes after the discovery and kept running until its memory and disk had been copied. The key was replaced 25 minutes after that, and the new one is accepted only from our own addresses. The certificates were revoked and issued again by 16:10. The databases of the five sites ran on the server itself and went with it. The server had three local accounts, whose passwords were used nowhere else, and no private login keys of administrators. The image store keeps every version of every file, and a comparison showed no change. **Did the attacker go further into our network?** We searched the firewall records of the 11 hours and 42 minutes between full control and isolation. Inside our network, `web-07` could reach only the name service and the update server, and there was no attempt to reach anything else. Connections to the internet were not restricted, and that is how the data left.

Four campaign sites now show one page: the campaign has ended. The fifth, the calendar of store events, is still needed. It came back on 23 October as a static copy without PHP.

**Interim settings were not used.** The project had also published settings that close single paths of the attack, and said that they do not make an installation safe [3]. For the nineteen sites, the corrected versions were there within about two hours, and we went for them. The settings would not have shown us our mistake: the important one works only after every worker has been restarted, and these were the processes that nobody restarted. For `web-07` they would have helped only if we had known the server. PB-15 now uses them for sites that must wait.

**The nineteen other sites were treated as open.** The three servers were restarted on the morning of 22 October, after memory and logs had been saved. None of the three was among the 38 with an old kernel. We searched the copies and the records of the firewall for new files, jobs, accounts and connections, as the handbook describes [8], and found none. For the ten sites in containers, we could examine only the central logs and the records at the edge: the old containers had been deleted with the update, and their memory with them. This search ended on 26 October without a finding. We replaced the passwords and keys of all nineteen sites, 54 in total, because an open process can be read without a trace.

<a id="sec-detection"></a>

# Detection

<a id="tbl-chances"></a>**Table 6.** Five chances [1]

| Who could have known | When | What became of it |
| :--- | :--- | :--- |
| The list of names | 21 October, 19:00 | The name of the competition was among the 17 still open |
| The firewall | 22 October, 02:31 | Recorded a connection from `web-07` to an unknown address. Nobody is alerted by a server that is on no watch list |
| The image store | 22 October, 03:22 | Recorded the key from an unknown address. The key may be used from anywhere |
| The platform engineer | 22 October, 08:10 | Compared the start time of the processes with the time of the installation, out of doubt and not by order. Found the nine sites |
| The two people with the list | 22 October, 13:20 | Found the five names, then the server, then the connection |

At 19:00, two people had needed about three hours for 44 names. The remaining 17 took 70 minutes when they were taken up again. That was not until 12:10 the next day, because in the morning both were busy with the nine sites. **The status report did not only describe the work wrongly; it ended the work.** No one made a mistake by going home. They had been told that it was done.

<a id="sec-action_items"></a>

# Action Items

<a id="tbl-postmortem-actions"></a>**Table 7.** Action items

| ID and action | Priority and type |
| :--- | :--- |
| EP-01 · Restart the 37 other servers that run an older kernel than the installed one, those with traffic from the internet first. Verified by the running version | P0 · Prevent |
| EP-02 · Count a runtime or kernel as fixed only when the running process or kernel reports it. A server that does not answer counts as open. Verified with one server left unrestarted on purpose | P0 · Detect |
| EP-03 · Remove the setting that forbids packages to restart services. The only exception is the hold of PB-15 until the memory of an exposed server is saved. Verified by a security update at noon on one server | P0 · Prevent |
| EP-04 · Give every public name an owner and a runtime and an end date. Compare names and certificates with this register each day and report every name without an entry. Verified by the first comparison: all 61 names have an entry | P0 · Detect |
| EP-05 · Write a playbook for runtimes and kernels in which the report names what is not known. Verified by the next release | P0 · Process |
| EP-15 · Block connections to the internet from servers with public sites, except to listed addresses. Verified by a refused connection from each server and by the alarm it raises | P0 · Prevent |
| EP-16 · Raise an alarm for the platform engineer on call when a supplier publishes a package that one of our sites is waiting for. Verified with a package of the distributor on 25 November | P0 · Detect |
| EP-06 · Accept web traffic on servers only from the edge. Verified by a request to each server from outside | P1 · Prevent |
| EP-07 · Bring the 12 servers outside the standard image into it or delete them: sensor and central logs and alarm for unknown connections. Verified by a test alarm on each. 9 of 12 on 27 November | P1 · Detect |
| EP-08 · Replace the shared key to the image store with one key for each site that can write only to its own folder and only from its own server. Verified by an attempt from outside | P1 · Prevent |
| EP-09 · Delete the entries of competitions 90 days after the prizes. Verified by a search in all databases of marketing: seven more tables found and deleted | P1 · Prevent |
| EP-10 · Rate a kernel flaw on servers with traffic from the internet as if the attacker were already there. Verified by rating GhostLock again | P1 · Process |
| EP-11 · Move the four container sites from PHP 8.2 to 8.4 before the support of 8.2 ends on 31 December. Verified by the running version. Two of four on 27 November | P1 · Prevent |
| EP-12 · Ask the makers of our firewalls and other appliances which runtime and kernel they contain and how fast they correct them. Verified by 14 answers. 11 of 14 on 27 November | P1 · Prevent |
| EP-13 · Take runtimes and web servers and kernels out of playbook PB-07 and refer to PB-15. Verified by a reading with both teams: PB-07 version 2.1.0 | P1 · Process |
| EP-14 · Move the nine sites on PHP 8.1 to a supported version by the end of April 2027 because their distributor support ends in May. Verified by the running version. The plan was accepted on 27 November | P1 · Prevent |

<a id="tbl-postmortem-action-owners"></a>**Table 8.** Action ownership

| ID | Owner | Due | Status | Ticket |
| :--- | :--- | :--- | :--- | :--- |
| EP-01 | Platform team | 2026-10-30 | Done | SEC-811 |
| EP-02 | Platform team | 2026-11-06 | Done | SEC-812 |
| EP-03 | Platform team | 2026-10-30 | Done | SEC-813 |
| EP-04 | Product security | 2026-11-13 | Done | SEC-814 |
| EP-05 | Product security | 2026-11-06 | Done | SEC-815 |
| EP-15 | Platform team | 2026-11-27 | Done | SEC-824 |
| EP-16 | Platform team | 2026-11-27 | Done | SEC-825 |
| EP-06 | Platform team | 2026-11-20 | Done | SEC-816 |
| EP-07 | Platform team | 2026-12-11 | Open | SEC-817 |
| EP-08 | Platform team | 2026-12-11 | Open | SEC-818 |
| EP-09 | Data protection officer | 2026-11-27 | Done | DPO-91 |
| EP-10 | Product security | 2026-11-06 | Done | SEC-819 |
| EP-11 | Platform team | 2026-12-18 | Open | SEC-820 |
| EP-12 | Supplier management | 2026-12-11 | Open | SEC-821 |
| EP-13 | Product security | 2026-11-27 | Done | SEC-822 |
| EP-14 | Platform team | 2027-04-30 | Open | SEC-823 |

<a id="sec-lessons_learned"></a>

# Lessons Learned

<a id="sec-went_well"></a>

## What went well

- The notice of the evening before was used: people, list and rule at the edge were ready when the release came.
- Ten sites in containers were rebuilt and running in under five hours. Their hosts are replaced every two weeks, so none still ran the old kernel.
- Nobody restarted `web-07` in the first shock. Without its memory we might never have learned of the second flaw.

<a id="sec-went_wrong"></a>

## What went wrong

- We reported a percentage of a list and did not say that the list itself was being checked.
- The rule at the edge was too tight and stopped photos of customers. It was released without a test, which was right, and without anybody watching it, which was not.
- The key was replaced only after the copy of the memory, 70 minutes after the isolation. It could have been done at once and by somebody else.
- A competition that ended in January 2023 still had its data in October 2026.

<a id="sec-got_lucky"></a>

## Where we got lucky

- The key could write. A changed picture on the home page would have reached every customer.
- The attacker needed the server for a list of addresses. With the same access, another would have stayed quietly.

<a id="sec-timeline"></a>

# Timeline

<a id="tbl-postmortem-timeline"></a>**Table 9.** Incident timeline

| Offset and time | Event | Source |
| :--- | :--- | :--- |
| -1652:14 2026-08-14 06:00Z | The corrected kernel is installed on web-07 by the automatic update. The server is not restarted | Package log |
| -29:52 2026-10-20 20:22Z | The PHP project announces a critical release for the next day at 14:00 | PHP project, first dated copy on oss-security |
| -29:14 2026-10-20 21:00Z | Product security calls in the platform team and security operations | Incident channel |
| -16:14 2026-10-21 10:00Z | The list has 19 sites: 10 in containers and 9 on three servers | Incident channel |
| -12:14 2026-10-21 14:00Z | The corrected versions of PHP are published | PHP project |
| -10:54 2026-10-21 15:20Z | A rule at the edge blocks the known form of the attack | Edge log |
| -10:14 2026-10-21 16:00Z | Two people begin to check all 61 public names by hand | List of names |
| -10:09 2026-10-21 16:05Z | The distributor's package is installed on the three servers. No process is restarted | Package log |
| -9:24 2026-10-21 16:50Z | The rule is tightened after reports of a second form of the attack | Edge log |
| -7:54 2026-10-21 18:20Z | The rule is loosened. For 90 minutes customers could not send photos | Edge log |
| -7:34 2026-10-21 18:40Z | The last of the ten sites in containers runs the new image | Deployment record |
| -7:14 2026-10-21 19:00Z | Report: 19 of 19 fixed. The check of names stops with 17 of 61 open | Incident channel |
| +0:00 02:14Z | The first request of the attacker reaches the competition site on web-07 | Memory copy |
| +0:09 02:23Z | The attacker has full control of the server through the kernel flaw | Memory copy |
| +0:17 02:31Z | First connection from web-07 to an unknown address | Firewall |
| +0:36 02:50Z | The logs of the server are emptied | Disk copy |
| +0:51 03:05Z | 4 MB leave the server: the table of the competition | Firewall |
| +1:08 03:22Z | The key to the image store is used from outside for two lists of files | Image store |
| +5:56 08:10Z | An engineer finds that the nine sites on servers still run the old version | Process list |
| +6:36 08:50Z | The three servers are restarted after memory and logs have been saved | Incident channel |
| +9:56 12:10Z | The two people take up the 17 open names again | List of names |
| +11:06 13:20Z | Five open names lead to web-07 | List of names |
| +11:41 13:55Z | The firewall record shows the connection of the night. The incident is declared | Firewall |
| +11:51 14:05Z | web-07 is cut off from the network and kept running | Firewall |
| +12:36 14:50Z | Memory and disk are copied | Case record |
| +13:01 15:15Z | The key to the image store is replaced | Image store |
| +13:56 16:10Z | The certificates of the five names are revoked and issued again | Certificate log |
| +15:16 17:30Z | The copy of the 11800 addresses is confirmed. The 72 hours for the notification begin | Case record |
| +38:46 2026-10-23 17:00Z | All five names have a page again and none needs PHP | Edge log |
| +55:16 2026-10-24 09:30Z | The data protection authority is notified | Case record |
| +108:46 2026-10-26 15:00Z | The search in the logs of the 19 other sites ends without a finding | Case record |
| +127:46 2026-10-27 10:00Z | All 11800 people have a message | Mail record |
| +201:46 2026-10-30 12:00Z | web-07 is deleted. The 37 other servers with an old kernel have been restarted | Server list |

<a id="sec-supporting_information"></a>

# Supporting Information

- Copies of the memory and disk of `web-07` with their checksums, kept until the end of 2027.
- The list of 61 names with the time of each check.
- Assessment of the data protection officer. The incident was also assessed under the national law that implements the NIS2 directive, which asks for an early warning within 24 hours if an incident is significant [9]. It was judged not significant; the reasons are on file [1].

*Added on 27 November 2026.* The next critical PHP release came on 19 November [3]. The count now comes from the processes. After four hours it read "10 of 19 running, 9 waiting for the distributor", and that was true. The distributor published its package at 02:07 in the night [10]. PB-15 holds automatic updates of PHP on exposed servers until their memory is saved, so nothing was installed by itself, and nobody was watching. At 08:30 our report still said "waiting for the distributor", and it was wrong again. An engineer noticed at 09:00, and the last site ran the package at 15:40, 25 hours and 40 minutes after the release. **Our own rule allowed 24 hours, and 13 and a half of the hours were ours and not the distributor's.** An alarm now watches the supplier (EP-16). For the first time, the check asked all processes and not only those of the 19 sites. It found a worker that sends invitations to write reviews. It had been running since 3 October on the old version, on a fourth server that we had struck off the list in October because it has no site. No request from outside reaches it. It was restarted, and its three secrets were replaced [1].

# References

1. DocForge secure software delivery examples (2026). *Emergency patch case: assumptions*. https://github.com/cesarcastrocuba/docforge-secure-software-delivery/blob/main/cases/emergency-patch/assumptions.yaml
2. European Union (2016). *Regulation (EU) 2016/679 (General Data Protection Regulation), Articles 33 and 34*. https://eur-lex.europa.eu/eli/reg/2016/679/oj
3. The PHP Group (2026). *PHP news archive 2026: security announcements of 20 and 21 October and 18 November*. https://www.php.net/archive/2026.php
4. AlmaLinux OS Foundation (2026). *GhostLock (CVE-2026-43499): patched kernels and the restart they need*. https://almalinux.org/blog/2026-07-09-ghostlock/
5. The Hacker News (2026). *15-year-old GhostLock flaw enables root*. https://thehackernews.com/2026/07/15-year-old-ghostlock-flaw-enables-root.html
6. Dream Research (2026). *Chained PHP2Shell exploit roots 25 servers*. https://dreamgroup.com/blog/chained-php2shell-exploit-roots-25-servers
7. watchTowr (2026). *PHP remote code execution: exploitation seen on 21 October 2026*. https://watchtowr.com/intelligence/php-remote-code-execution-php2s
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Detection and Incident Response Handbook, Section 15.2: Eradication and Rebuild*. https://github.com/cesarcastrocuba/handbook-detection-response/blob/v1.11.0/manuscript/chapters/ch15-containment-eradication-recovery.qmd
9. European Union (2022). *Directive (EU) 2022/2555 (NIS2), Article 23: Reporting obligations*. https://eur-lex.europa.eu/eli/dir/2022/2555/oj
10. UbuntuUpdates.org (2026). *Package php8.1 for 22.04 LTS (jammy security): publication dates*. https://www.ubuntuupdates.org/package/core/jammy/main/security/php8.1
