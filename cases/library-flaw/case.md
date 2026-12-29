---
title: A critical library flaw across 60 components
summary: A remote code execution flaw in the JSON library almost every checkout service uses is found in 60 components in 20 minutes and fixed in six days; seven services look fixed for a day when they are not, and the response leads to a new playbook and a disclosure policy that answers partners' questions.
source:
  title: Secure Software Delivery Handbook (release v1.14.0)
  url: https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch20-vulnerability-management-for-software.qmd
  section: "20.6"
---
# A critical library flaw across 60 components

This is the brief product security works from. Facts marked *(handbook 20.6)* or similar
come from the section of the *Secure Software Delivery Handbook* named in brackets;
figures marked *(assumed)* are illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group builds most of checkout's back-end services and their shared
libraries on the JVM *(handbook 1.6)*. When Log4Shell struck in December 2021, the retailer
needed nine days to find and fix affected systems *(handbook 20.6)*. Since then the platform
team has built SBOMs for every production image, linked them to running workloads and
rehearsed an "are we affected" query every quarter, which answered a critical XML library
flaw in 40 minutes *(handbook 14.6)*. The SBOM work finished in the delivery programme's
evidence package at the end of 2025 *(assumed)*. Remediation targets
require mitigation within 48 hours and a fix within 7 days for findings classified Act
*(handbook 20.6)*.

The retailer also distributes products: a loyalty app and an SDK that six partner apps
embed *(handbook 21.6)*, and kitchen scales with firmware and a companion app, all handled
by its product security incident response team (PSIRT) *(handbook 21.1)*.

## 2. Business context and drivers

- **A shared library is a shared risk.** The JSON library is present, directly or through
  internal libraries, in almost every JVM component of checkout *(handbook 20.6)*.
- **Exploitation is fast.** Proof-of-concept code was public on the day of the advisory,
  and exploitation was reported within hours *(handbook 20.6)*.
- **Partners ask first.** Partners and customers ask whether the retailer's own products
  are affected before any advisory exists *(assumed)*.

## 3. The problem

*How does the retailer find, protect and fix every affected component within its targets,
prove that each is fixed, and tell partners where its own products stand?*

## 4. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Know where | Time to list affected components with owners | One hour *(handbook 14.6)* |
| Protect | Act findings mitigated | 48 hours *(handbook 20.6)* |
| Fix | Act findings fixed and verified | 7 days *(handbook 20.6)* |
| Suppliers | Statements from critical delivery suppliers | Two days *(assumed)* |
| Partners | Statement on the products the retailer distributes | One working day *(assumed)* |

## 5. Scope

In scope: the 60 affected components of checkout, the gateway, the platform file and internal
libraries, supplier statements, and the PSIRT's statements on the products the retailer distributes. Out of
scope: the stores' point-of-sale and warehouse systems.

## 6. Stakeholders

| Stakeholder | Interest |
| --- | --- |
| Product security | Leads the response and owns the playbook |
| Platform team | Platform file, gateway rule, update tooling, verification |
| Internal library owners | Release fixed libraries in graph order |
| Engineering managers | Approve tier 1 updates; own interim mitigations |
| PSIRT | Statements and advisories on the retailer's products |
| Product security lead and head of engineering | Accept the risk of an Act finding together |
| Chief information security officer | Informed of severity 1 and of risk acceptances; decides on notifications; approves the report and the playbook |

## 7. What is asked of the team

1. An **incident report** of the response, for the chief information security officer and auditors.
2. A **playbook** for the next critical vulnerability in a shared component.
3. A **disclosure policy** that says how the retailer handles reports and statements on its products.
4. A **presentation** of the response to engineering managers.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Incident report | Request 1 |
| Incident response playbook | Request 2 |
| Vulnerability disclosure policy | Request 3 |
| Presentation | Request 4 |

## Trade-offs accepted

The team chose a graph-driven update with an interim gateway rule over a war room, which had
cost nine days in 2021, and over a gateway rule alone, which leaves the library in place and
is bypassable. The cost is a dependence on current SBOMs, the dependency graph and update
tooling *(handbook 20.6)*.

## Epilogue: what happened

This section is written after the fact; the brief above is what the team started from.
An SBOM query found the library in 60 components within 20 minutes; a gateway rule was live
within three hours; all 14 internet-facing services were fixed within 30 hours, 58 of 60
components within four days and the last two within six days, for about 12 person-days
against an estimated 60 for Log4Shell. The gateway rule did not cover the 46 internal
components. When they were raised to Act on day two, nothing but the fix could protect them,
and nine were still open 48 hours later *(assumed)*. Also on day two, seven services showed as fixed when a
shared library's version override still pulled in the vulnerable version; the closure rule
now accepts only the SBOM of the deployed image *(handbook 20.6)*.

## Provenance

The figures come from Sections 1.6, 14.6, 20.2 to 20.6 and 21.1 to 21.6 of the *Secure
Software Delivery Handbook* v1.14.0; the rest is listed in `assumptions.yaml`.
