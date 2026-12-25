---
title: "Incident Response Playbook: A Flaw in a Runtime or a Kernel"
subtitle: "From the announcement to the last process that runs the correction"
doc_type: "ir-playbook"
playbook_id: "PB-15"
scenario: "A critical flaw becomes known in software that lies below our applications: a language runtime, a web server or an operating system kernel"
version: "1.1.0"
status: "Approved"
owner: "Product security"
review_date: "2027-05-27"
language: "en"
date: "2026-11-27"
data:
  steps: "data/steps.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Product security"
  reviewers:
    - "Platform team"
    - "Security operations"
    - "Head of marketing"
  approvers:
    - "Chief information security officer"
  history:
    - version: "1.0.0"
      date: "2026-11-06"
      author: "Product security"
      changes: "First version, after INC-2026-058"
    - version: "1.1.0"
      date: "2026-11-27"
      author: "Product security"
      changes: "After the PHP release of 19 November: background processes are part of the count; a site may wait up to 72 hours for its supplier with the consent of two named people; an alarm reports the supplier's package, which then runs within 8 hours; the hold of automatic updates ends for each server when its memory is saved; a crew for class 1; a person watches each rule at the edge; class 2 no longer waits for public code; interim settings; a first look before the update; 4 hours for a site that nothing protects"
---

# Scope and Trigger {#sec-scope_and_trigger}

This playbook applies when the flaw lies **below** the application: in a language runtime, a web server or the kernel. **For these three, it takes precedence over playbook PB-07,** which since version 2.1.0 covers libraries only. The difference is where the truth lies. A library is part of the image that we build. A runtime or a kernel is a process that somebody started some time ago, and it goes on running whatever is installed beside it [@patch-handbook-20-4].

It starts with the first of these events:

- **an announcement.** Some projects give notice of a critical release. For PHP it was less than a day in October and about a day in November [@patch-php-news]. The steps of the phase "detect" belong to this time;
- the publication of a correction, even if no CVE number exists yet, because the correction shows attackers where the flaw is [@patch-handbook-20-3];
- a credible report of attacks, with or without a correction. The list of known exploited vulnerabilities is no trigger: it named the PHP flaws on 26 October [@patch-php-kev], four days after we had lost a server.

It ends when each process runs the corrected version or is not reachable, and when each system that was open in the meantime has been examined.

<!-- standards -->

# Severity and Escalation {#sec-severity_and_escalation}

| Class | Condition | Every process runs the correction, or is offline | Who is told |
| :--- | :--- | :--- | :--- |
| 1 | The internet reaches the process, and without an account an attacker can run code or read secrets or data | 24 hours; up to 72 under decision 2 | Chief information security officer and head of engineering, at once |
| 2 | A local user becomes administrator, and the server answers the internet or hosts containers. Or: the condition of class 1, but only our own network reaches the process | 72 hours | Head of platform engineering |
| 3 | A local user becomes administrator, in all other cases. Or: code runs, but only with an account | 14 days | Platform team |
| 4 | Everything else | 30 days; only steps S-08 to S-10 | Owners, with the monthly report |

: The four classes and their time limits {#tbl-classes}

**The clock starts** with the publication of the correction or with the first credible report of attacks, whichever comes first. If the class of a flaw rises later, it starts again at this moment. Without a correction, steps S-03 to S-06 apply at once, and S-08 follows when one appears. **A flaw that is attacked on systems like ours rises by at least one class.** An account that anybody can open for themself on a site counts as no account.

**Class 1 is stricter than PB-07.** There, an exploited flaw is mitigated in 48 hours and fixed in 7 days. For the PHP flaws of October, attacks were seen on the day of the release, and the project named no complete protection but the update [@patch-php-attacks] [@patch-php-news].

**Class 2 did not exist.** In July, the kernel flaw GhostLock was rated "Track" [@patch-assumptions], because an attacker must already be on the server [@patch-kernel-news]. On a server with a public site, a flaw like the one in PHP puts them there. In INC-2026-058 it took nine minutes from the one to the other [@patch-assumptions]. The class therefore treats the attacker as already present, and does not wait until code for the attack is public. Hosts of containers belong to it as well, since they share one kernel among many services [@patch-security-13-1].

**A local flaw that rises to class 1 keeps a limit of its own.** No rule at the edge stops a user who is already on the server, so the 4 hours for unprotected sites would switch off everything at once. Such a flaw has 24 hours for the live patch or the restart, first on servers that answer the internet and on hosts of containers. A server that misses them goes offline.

If two flaws of different classes are open on the same server, the server gets the time of the stricter one for both.

# Roles and Contacts {#sec-roles_and_contacts}

| Role | Who | Decides |
| :--- | :--- | :--- |
| Lead | Product security engineer on call; after 15 minutes the second on the rota | Class, and the end of the response |
| Platform engineer | On call, platform rota; leads the crew below | **Takes a site offline without asking its owner**, if it has no correction in time |
| Reporter | A second product security engineer, not the lead | What the report says. They have one task: to doubt the number |
| Analyst | Security operations, on shift | What the first look means; isolation of a server; handover to the incident process |
| Product security lead and head of engineering | Both, or their deputies on call | Whether a site may wait for its supplier for more than 24 hours |
| Owner of the site | Register of public names | Whether a site is still needed, and what replaces it |
| Supplier management | Supplier register | Questions to makers of appliances |

: Roles {#tbl-roles}

**Class 1 needs a crew.** Two people work on the inventory, one at the edge and two on the servers. The platform engineer calls them in with S-01 and does none of these tasks themself. After eight hours, a second crew takes over with a spoken handover; the lead, the platform engineer and the reporter are relieved at the same time. In October, two people needed more than four hours for the public names alone. If fewer than five people come, the edge and the servers go first. Whatever the size of the crew, every name still unchecked after 4 hours is switched to the notice page. The shop and other names whose register entry shows a runtime without the flaw count as checked.

If a site has no entry in the register, it has no owner to be asked. The platform engineer takes it offline [@patch-assumptions].

# Response Steps {#sec-response_steps}

Times run from the start of the clock. A minus sign means before it, in the time after an announcement. Without an announcement, the hold of S-02 comes first, because an automatic update could delete the memory within minutes. The other early steps then run in parallel with the first hours.

The time limits depend on the class. They stand here in one place, and the step table refers to them.

| Step | Class 1 | Class 2 | Class 3 |
| :--- | :--- | :--- | :--- |
| S-06: offline, if no correction runs and no working rule at the edge protects the site | 4 hours; a local flaw 24 | 72 hours | 14 days |
| S-06: offline, if no correction runs and a rule protects it | 24 hours; up to 72 only under decision 2 | 72 hours | 14 days |
| S-08: correction runs | Aim 12 hours, limit 24; up to 72 only under decision 2 | 72 hours | 14 days |
| S-08: package that comes late from a supplier | 8 hours after it arrives, never beyond the limit | The same | The same |
| S-10: report | Every 4 hours | Daily | Daily |
| S-12: secrets after a sign of entry | At once | At once | At once |
| S-12: secrets that can write or open other systems | 24 hours | 24 hours | 5 days |
| S-12: all others that an open process could read | 5 days | 5 days | 5 days |

: Time limits by class {#tbl-limits}

**A secret is replaced after the correction runs.** A new one, loaded into a process that is still open, can be read again. If a site must wait for its correction, a secret that can write or open other systems is withdrawn or replaced at once, and replaced again after S-09.

<!-- playbook-steps -->

<!-- playbook-owners -->

The diagram below shows the order on one server. **Save first, then update.** Many packages restart their service by themselves, so that the installation already deletes the memory of the old process. If an attacker was there, it deletes most of what we could have learned about them. S-02 therefore holds the automatic update of this one component on exposed servers. It applies in class 1, and in every class once attacks are known. The hold ends for each server when its memory is saved, or for all when the lead records that no attack is known. If neither has happened 8 hours after the package became available, the server is taken off the network. The hold never simply runs out.

```diagram
type: steps
id: fig-one-server
title: "One server that answered the internet while attacks were known"
alt: "Three steps in order. Save: copy memory and logs. Update: install the correction and restart what has not restarted by itself. Check: ask the running process for its version, then search the saved data."
items:
  - {label: "Save", text: "Memory and logs"}
  - {label: "Update", text: "Install, then restart"}
  - {label: "Check", text: "Ask the process, search the copy"}
```

**The first look comes between saving and updating.** It takes 15 minutes for each server and asks four questions: did the server open a connection that the firewall does not know, does a process run as administrator that nobody can explain, are there new jobs or accounts, and are there new files in the folders of the sites? In October the addresses had left 51 minutes after the first request [@patch-assumptions], so a search that ends after five days is too late as the only one. A clean first look allows the update; it does not close the case, and the full search of S-11 follows.

Saving must not delay a restart by more than 30 minutes for each server. If it does, the server is taken off the network instead, and there is time again. For a container, the order is different, because the new one does not disturb the old one. The platform starts the new one, takes the old one out of the traffic and pauses it. It exports its file system and, where the platform can do it, its memory to the case store, and then deletes it. This happens before the host is restarted or replaced. If only the file system can be saved, the case record says so.

# Decision Points {#sec-decision_points}

1. **Does the version number prove anything (S-09)?** No. Distributors correct a flaw and keep the number: PHP 8.1.2 with package `8.1.2-1ubuntu2.28` was corrected in October, and the same 8.1.2 with an older package was not [@patch-php-distributor]. The check compares the package release with the distributor's notice or, if this comes later, with the changelog of the package. Then it compares the start of each process with the time of the installation. For a kernel, it compares the running version with the installed one and counts a live patch only if the kernel reports it as active for this flaw. The table after this list gives read-only examples for a server with Debian or Ubuntu. The first two belong together, and the first asks the master process: a young worker of an old master still runs the old code.
2. **May a site wait for its supplier (S-06)?** Up to 72 hours, with the consent of the product security lead and the head of engineering, and only in two cases. Either the flaw does not apply to it, with the reason in writing, or only the company network can reach it. Otherwise it goes offline after 24 hours. An alarm reports the supplier's package at any hour, and the site runs it within 8 hours. These 8 hours never extend the 24 or the 72. On 19 November, nine sites waited for the distributor. The project had called the conditions of the critical flaws non-default or uncommon [@patch-php-news]. That is no proof for a given site: one of these flaws concerns the way in which PHP stores sessions by default [@patch-php-november]. The platform team therefore went through settings, session handling and code of each site for every critical flaw, and wrote down why it did not apply. For the flaw in the sessions the reason was: these nine sites keep no sessions, the session functions are switched off in their settings, and the running process confirmed it [@patch-assumptions].
3. **Is a rule at the edge or an interim setting enough?** Never as an end. A rule buys hours for sites whose traffic passes the edge, and only for the form of the attack that is known. Interim settings of the project close single paths: in October these were, among others, a session function switched off and a low limit for the size of a request. The project said itself that they do not make an installation safe [@patch-php-news]. They are worth setting on a site that must wait. **They have the same trap as the update:** some work only after every worker has been restarted, so the memory is saved first and the process is asked afterwards. The report counts such a site as open and names the rule or the setting.
4. **Was somebody faster (S-11)?** Every system that was reachable since two days before the correction was published, or since the first known attack if that is earlier, is examined, even if nothing looks wrong. The margin is needed because the first known attack is seldom the first one [@patch-response-15-2]. If the examination is not possible, for example because the logs are missing, the system is rebuilt and its secrets are replaced.
5. **When does this become a security incident?** With the first sign that somebody came in. The analyst cuts the server off at once **and leaves it running**, and the incident process takes the lead. In parallel, the platform engineer names a second person who replaces its secrets, without waiting for the copies. If the attacker may have had full control, whatever the server itself reports is no longer evidence. Records from outside count: firewall, edge, storage [@patch-response-7-4].

| Question | Example | What counts as open |
| :--- | :--- | :--- |
| Since when does the process run? | `ps -o lstart= -p PID`, with the PID of the master process | A start before the installation |
| Does it still use a deleted file? | `sudo grep '(deleted)' /proc/PID/maps` | The runtime or one of its libraries in the list |
| Which kernel runs, and which are installed? | `uname -r` and `dpkg -l 'linux-image*'` | The corrected one is installed and not running |

: Asking the process and not the package: examples {#tbl-ask}

# Communication {#sec-communication}

**The report has six numbers, and what we do not know comes first.** The first line counts public names, the others count sites.

| Number | On 21 October at 19:00, it would have read |
| :--- | :--- |
| **Names not yet checked** | 17 of 61 |
| Open: correction exists, not installed (of these, behind a rule at the edge) | 0 (0) |
| Installed, not running | 9 |
| Open: waiting for a supplier | 0 |
| Running the correction | 10 |
| Offline or static | 0 |

: The report, with the numbers of INC-2026-058 [@patch-assumptions] {#tbl-report}

Nobody writes "done" or a percentage while the first number is not zero. A site whose server does not answer counts as open. The report goes out every four hours in class 1, day and night, and once a day in classes 2 and 3. At the end of each shift it names the person who carries on. A line "waiting for a supplier" gives the time of the last look at the supplier's packages.

**Owners** hear within an hour if their site has gone offline, with the reason and the way back. **Customers** see a notice page. They are informed about an attack only if their data is affected; then the data protection officer decides, and a notification to the authority is due within 72 hours of our knowing [@patch-gdpr]. **A second clock may run beside it.** For each security incident, the chief information security officer decides on the first day, with the legal department, whether it is significant under the national law that implements the NIS2 directive. If it is, an early warning is due within 24 hours of our knowing, a notification within 72 hours, and a final report within a month of the notification [@patch-nis2]. The decision and its reasons go into the case, also if the answer is no. **Makers of appliances** are asked on the first day. In October, attackers used the flaws in PHP against firewalls that contain it [@patch-chain-report].

# Evidence Handling {#sec-evidence_handling}

For each server, the case record keeps the times of installation and restart, the answer of the running process, and the copies of memory and logs with their checksums. Copies are encrypted, since memory contains passwords and the data of customers. Only the analysts of the case can open them. They are deleted after 90 days, unless an incident was found.

# Recovery and Closure {#sec-recovery_and_closure}

The lead closes the response when all of these are true:

- no name is unchecked, and no process is "installed, not running";
- every system that was open has a result: examined, or rebuilt with new secrets;
- each temporary rule at the edge has been removed or has an owner and an end date;
- each site that went offline has a decision of its owner: update, static copy or end.

# Post-Incident Review {#sec-post_incident_review}

A review takes place within ten working days. It compares the times with the limits of the classes and asks two questions. Which process did we find that we had not known? Which number in a report was wrong, and for how long?

**Exercise.** The steps are rehearsed twice a year with a harmless update on all sites. The team is not told in advance which class applies. The time until the last process runs the new version is measured. A real release counts as an exercise, as on 19 November. The next one is due by May 2027.

In November, the last site ran the correction after 25 hours and 40 minutes, more than the 24 hours of version 1.0. Twelve of these hours passed until the distributor published its package [@patch-package-dates]. The hold of S-02 kept the servers from installing it by themselves, and seven more hours passed because nobody was watching at night. The rest went into saving, first look, update and test, one server after the other. At 13:30, the lead allowed the nine sites to stay online until the evening, without being entitled to it. Version 1.1 names who is [@patch-assumptions].
