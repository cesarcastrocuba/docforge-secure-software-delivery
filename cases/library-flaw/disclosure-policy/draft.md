# Vulnerability Disclosure Policy

*How to report a vulnerability in Quillmere's apps, SDK, kitchen scales, partner interfaces and online store, and what we do with it*

2026-09-11
<a id="sec-scope"></a>

# Scope

This policy covers the products Quillmere Retail Group builds and distributes, and the services it chooses to treat as products [1]:

- the loyalty app for Android and iOS, and the loyalty SDK that partner apps embed;
- the kitchen scales firmware and the scales' companion app;
- the public APIs that partners use for orders, stock and loyalty points, and their developer portal;
- the online store and checkout at quillmere.example;
- the open source libraries we maintain, each through the private vulnerability reporting of its code repository, under the same timelines.

It does not cover the services of our suppliers, which have their own policies, or the stores' point-of-sale and warehouse systems, which are not reachable from the internet. If you are not sure whether something is in scope, report it: we will tell you, and we will pass a report about a supplier to that supplier with your permission.

This document follows ISO/IEC 29147:2018, ISO/IEC 30111:2019, [RFC 9116 (security.txt)](https://www.rfc-editor.org/rfc/rfc9116) and [Cyber Resilience Act (Regulation (EU) 2024/2847)](https://eur-lex.europa.eu/eli/reg/2024/2847/oj). It is aligned with their structure and vocabulary; it is not a certification of conformance.

The product security incident response team (PSIRT) handles every report. It is a small core team with the product security specialists and the security champions of each product team; product teams own the analysis and the fix [1].

<a id="sec-how_to_report"></a>

# How to Report

Report by e-mail or through the form, or through our bug bounty programme, which pays for valid reports on the loyalty app, the SDK and the public APIs. Reports sent to customer support or to a partner manager reach us too: those teams route anything that looks like a vulnerability to the PSIRT rather than answering it as an ordinary ticket [1].

Tell us what is affected and which version, how to reproduce the issue, and what an attacker could do with it. A proof of concept helps; data you accessed does not, and you should not keep it. Encrypt sensitive details with our key. Our `security.txt`, published at `/.well-known/security.txt`, says the same:

```text
Contact: mailto:security@quillmere.example
Contact: https://quillmere.example/security/report
Expires: 2027-09-10T00:00:00Z
Encryption: https://quillmere.example/security/pgp-key.txt
Preferred-Languages: en
Policy: https://quillmere.example/security/policy
```

<a id="sec-what_to_expect"></a>

# What to Expect

A person, not an automatic message, replies with a case number. We tell you whether we reproduced the issue and how we classify it, send you a status update at least monthly, and tell you when a target slips, and why [2].

<a id="tbl-disclosure-timelines"></a>**Table 1.** What a reporter can expect

| Stage | Target (days) | Note |
| :--- | ---: | :--- |
| Acknowledge the report | 2 | Working days; a person replies and gives you a case number |
| Triage and first assessment | 10 | Working days; we tell you whether we reproduced it and how we classify it |
| Public disclosure | 90 | Default from your report; an advisory with a CVE identifier and a CSAF document goes out with the fix or when partners are ready |

The 90 days are an outer limit agreed with you, not the time we give ourselves. Kitchen scales firmware fixes need a certification test of about three weeks; for those we agree the date with you case by case [2]. Internally, a vulnerability we classify as Act must be mitigated within 48 hours and fixed within 7 days, and one classified Attend within 30 days [2] [3]. When exploitation is reported, the clock does not wait for analysis to finish.

<a id="sec-safe_harbour"></a>

# Safe Harbour

We will not take legal action against research that follows this policy, and we will tell anyone who asks that the research was authorised. Research follows this policy when it:

- stays within the scope above and uses only accounts you own or test accounts we give you;
- stops as soon as the issue is shown, and does not read, change or delete other people's data;
- avoids harm to customers, partners and our services, including denial of service;
- keeps the details confidential until the agreed publication date.

If you come across personal data or credentials by accident, stop, report it to us at once, do not use it and delete any copy once we confirm receipt. We will not report research that follows this policy to law enforcement. We cannot authorise research on systems that belong to others, such as a partner's app or a supplier's service; if a third party takes action against you for research on our products that followed this policy, we will confirm that we authorised it. If you are unsure whether something is allowed, ask us first at the address above [2].

<a id="sec-coordinated_disclosure"></a>

# Coordinated Disclosure

We agree the publication date with you. When a fix is ready, we publish an advisory on our advisories page with a CVE identifier and a machine-readable CSAF document, and we credit you if you wish [4]. An advisory says at the top who is affected, what the risk is and what they must do; technical detail follows [4].

**Partners first.** When a vulnerability affects the loyalty SDK or a partner API, every partner that embeds or calls it must be able to update before publication. We notify the verified security contact of each partner under embargo at least 14 days before publication, through an encrypted channel, with the fixed version and a realistic deadline, and ask for a confirmation of receipt [2]; we follow up through the partner's account manager when no confirmation arrives [4]. Partners must keep a security contact under the SDK and API terms, and we verify each contact once a year [5].

**Users.** Apps prompt users to update, and when the risk justifies it we raise the minimum supported version on the server [4]. Services we run are fixed centrally; we publish an advisory for them when customers or partners need to know or act.

**Early publication.** If details leak or exploitation starts before the agreed date, we publish what users need to protect themselves at once and tell you before we do [2].

<a id="sec-third_party_statements"></a>

# Statements on Third-Party Components

When a widely exploited vulnerability is published in a component that many products use, partners and customers ask whether we are affected before they ask anything else. For each such event, our PSIRT publishes a statement within one working day for every product we distribute, which means the loyalty app, the loyalty SDK, the kitchen scales firmware and the scales' companion app: affected, not affected with the reason, or under investigation, as a VEX document in CSAF and as a short note on the advisories page [4] [6]. In July 2026 none of these four products included the JSON library in question; the statements said so on the second day.

These statements say nothing about the services we run ourselves, including the online store, checkout and the partner APIs. A flaw in a component of those services is fixed centrally, under the targets of our vulnerability management [3], and we publish an advisory when customers or partners need to know or act. A partner who needs to know whether a flaw affects an API it uses can ask the PSIRT.

<a id="sec-out_of_scope"></a>

# Out of Scope

Denial of service, social engineering of staff or customers, physical attacks on stores, spam, findings from automated scanners without a shown impact, missing security headers without a shown impact, and vulnerabilities in outdated browsers or rooted devices are out of scope. Reports about supplier services are passed on, not handled here.

<a id="sec-recognition"></a>

# Recognition

With your permission, we name you in the advisory and on our acknowledgements page. Bug bounty rewards follow the programme's bands; a report outside the programme's scope is still credited.

<a id="sec-regulatory_reporting"></a>

# Regulatory Reporting

The loyalty app, the loyalty SDK, the kitchen scales firmware and the scales' companion app are products with digital elements under the Cyber Resilience Act [7]. Since 11 September 2026, when we become aware that a vulnerability in one of them is actively exploited, we notify it to the CSIRT designated as coordinator and to ENISA at the same time, through the single reporting platform: an early warning within 24 hours, a vulnerability notification within 72 hours and a final report no later than 14 days after a corrective or mitigating measure is available. A severe incident that affects the security of one of these products follows the same platform, with an early warning within 24 hours, a notification within 72 hours and a final report within one month. We inform affected users, and all users where appropriate, of the measures they can take [8]. Our PSIRT lead decides on these reports, with the head of product security as deputy [8].

We treat a vulnerability as actively exploited when we see exploitation in our own telemetry, receive a credible report with evidence from a partner or customer, find it in a public catalogue of exploited vulnerabilities, or receive a statement from a CSIRT. Uncertain cases go to our named decision maker, and the decision and its evidence are recorded in the case [8]. Reports to authorities may include the details of your report; we tell you when they do. When a vulnerability has been exploited against our own systems or customers, our security incident process leads the response and makes any other notifications the law requires [9].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 21.1: PSIRT services*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch21-product-security-incident-response-and-disclosure.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 21.2: Coordinated vulnerability disclosure*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch21-product-security-incident-response-and-disclosure.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 20.3: Remediation targets and risk acceptance*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch20-vulnerability-management-for-software.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 21.3: Advisories, CVE records and CSAF*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch21-product-security-incident-response-and-disclosure.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 21.6: Disclosing a flaw in the retailer's mobile app*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch21-product-security-incident-response-and-disclosure.qmd
6. DocForge secure software delivery examples (2026). *Library flaw case: assumptions*. https://github.com/cesarcastrocuba/docforge-secure-software-delivery/blob/main/cases/library-flaw/assumptions.yaml
7. European Parliament and Council of the European Union (2024). *Regulation (EU) 2024/2847 (Cyber Resilience Act)*. https://eur-lex.europa.eu/eli/reg/2024/2847/oj
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 21.4: Reporting exploited vulnerabilities under the CRA*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch21-product-security-incident-response-and-disclosure.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 21.5: Hand-off to incident response*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch21-product-security-incident-response-and-disclosure.qmd
