# Security Requirements: Saved Carts

*ASVS 5.0.0 level 2 requirements for saving, sharing and converting carts*

2025-12-12
<a id="sec-scope"></a>

# Scope

These requirements apply to saved carts: saving a cart, sharing it through a link, viewing a shared cart and converting a saved cart into an order. They cover the checkout service and the storefront back end for front end [1]. Payment is out of scope: conversion hands the cart to the existing order flow, whose requirements do not change.

This document follows [OWASP Application Security Verification Standard (ASVS) 5.0.0](https://owasp.org/www-project-application-security-verification-standard/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

The requirement texts are the team's own words; the ASVS column gives the requirement each traces to [2]. The threat ids refer to the threat model of the same change.

<a id="sec-selection"></a>

## How the set was built

The team compared a generic tier 1 checklist, a two-day workshop and a generated baseline plus an abuse case session, and chose the last one: the checklist would miss the sharing and pricing risks, and the workshop would miss the sale [1]. The set has three sources:

1. **The catalogue.** The product security team's requirements catalogue tags each requirement with its sources and tiers and generates a set for a service [3]. For saved carts it gave 18 requirements, and the service template and the platform already meet 13 of them [1]. Those are SC-01 to SC-13. The other five, SC-14 to SC-18, are generic ASVS requirements that the team had to implement for the feature: object and field access, non-guessable values, business limits and anti-automation.
2. **The abuse case session.** A one-hour session with the champion, a fraud analyst and a product security engineer listed 11 abuse cases [1]. They turned the generic requirements into feature rules, written as acceptance criteria: 20 carts at most, no stock reservation, re-pricing at conversion. Five cases needed requirements the catalogue had not generated: the referrer policy (SC-19), the token in the link (SC-20), retention and expiry (SC-21), immediate revocation (SC-22) and cart names (SC-23).
3. **Later reviews.** The design review added SC-24 for the cookie that the token exchange introduced, and the campaign leak added SC-25.

Generic requirements and feature requirements are kept apart on purpose. The inherited 13 are verified once by the platform for every service. The feature's 12 requirements have acceptance criteria that the team owns.

<a id="sec-inherited"></a>

## What the platform covers

Every service is built from the shared service template, which already enforces authentication and structured logging [4]. The 13 catalogue requirements that the template and platform meet cover sessions, headers, logging and error handling [5]. The team does not re-specify them. It checks only that the new shared cart page does not weaken them. The page has its own content security policy with no third-party script source, because a third-party script on that page could read the token (T-06).

<a id="sec-target_level"></a>

# Target Level

The feature handles personal data and prices in a tier 1 service, so it targets ASVS level 2. Two level 3 requirements are included. Immediate revocation (V8.3.2): a sharer who withdraws a link expects it to stop working at once, not when a cache expires. Automatic deletion on a schedule (V14.2.7): saved carts link a customer to what they buy, and the data protection officer asked for a fixed retention period.

<a id="tbl-requirements-summary"></a>**Table 1.** Requirements by ASVS chapter

| ASVS chapter | Requirements | Met | Partially met | Not met | Not applicable |
| :--- | ---: | ---: | ---: | ---: | ---: |
| V1 | 1 | 1 | 0 | 0 | 0 |
| V2 | 3 | 3 | 0 | 0 | 0 |
| V3 | 6 | 6 | 0 | 0 | 0 |
| V4 | 1 | 1 | 0 | 0 | 0 |
| V7 | 2 | 2 | 0 | 0 | 0 |
| V8 | 3 | 3 | 0 | 0 | 0 |
| V11 | 1 | 1 | 0 | 0 | 0 |
| V14 | 4 | 3 | 1 | 0 | 0 |
| V16 | 4 | 4 | 0 | 0 | 0 |

<a id="sec-requirements"></a>

# Requirements

SC-01 to SC-13 are inherited from the platform, SC-14 to SC-18 come from the catalogue and belong to the feature, SC-19 to SC-23 come from the abuse case session, and SC-24 and SC-25 were added by the design review and after the campaign leak.

<a id="tbl-requirements"></a>**Table 2.** Security requirements

| ID | ASVS | Requirement | Level | Status | Verification | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| SC-01 | V7.2.1 | Session tokens are verified by the platform and never by the client | 1 | Met | Test | Service template session tests |
| SC-02 | V7.2.4 | A new session token is issued at every sign-in and re-authentication | 1 | Met | Test | Service template session tests |
| SC-03 | V3.3.4 | Session cookies are HttpOnly | 2 | Met | Test | Storefront header tests |
| SC-04 | V3.3.2 | Session cookies carry a SameSite value chosen for their purpose | 2 | Met | Test | Storefront header tests |
| SC-05 | V3.4.3 | Every storefront page sends a content security policy | 2 | Met | Test | Storefront header tests |
| SC-06 | V3.4.4 | Responses send X-Content-Type-Options nosniff | 2 | Met | Test | Storefront header tests |
| SC-07 | V4.1.2 | Only browser-facing endpoints redirect from HTTP to HTTPS | 2 | Met | Inspection | Edge configuration scan |
| SC-08 | V14.3.2 | Responses with personal data are not cached by browsers | 2 | Met | Test | Storefront header tests |
| SC-09 | V16.2.1 | Log entries carry when; where; who and what | 2 | Met | Inspection | Structured logging in the service template |
| SC-10 | V16.4.1 | Logged values are encoded to prevent log injection | 2 | Met | Test | Service template logging tests |
| SC-11 | V16.4.2 | Logs are protected from unauthorized access and from changes; services can write but not read or alter them | 2 | Met | Inspection | Central log platform access review |
| SC-12 | V16.5.1 | Unexpected errors return a generic message | 2 | Met | Test | Service template error handler tests |
| SC-13 | V1.2.1 | Output is encoded for its context by the rendering framework | 1 | Met | Test | Storefront rendering tests |
| SC-14 | V8.2.2 | Access to a saved cart is limited to its owner or to a valid share token and is checked in the checkout service | 1 | Met | Test | AC-05 and AC-06 call the service directly without the storefront |
| SC-15 | V8.2.3 | Each caller receives only the fields it may see; a link holder sees items and quantities only | 2 | Met | Test | AC-03 and AC-04 |
| SC-16 | V11.5.1 | Values that must not be guessed are 128 random bits from a cryptographically secure generator | 2 | Met | Test | AC-01 |
| SC-17 | V2.3.2 | Business limits documented for the feature are enforced in the service | 2 | Met | Test | AC-07; AC-09 and AC-10 |
| SC-18 | V2.4.1 | Functions that can be called at volume have anti-automation controls | 2 | Met | Test | AC-12 (load test); invalid-token alert |
| SC-19 | V3.4.5 | The shared cart page sends Referrer-Policy no-referrer | 2 | Met | Test | AC-13 |
| SC-20 | V14.2.1 | A share token is not kept in the address bar or in logs: the page exchanges it by POST for a cart cookie when the person presses Open cart | 1 | Partially met | Inspection | AC-14 and AC-15; the token stays in the link and in the URL of the first request; exception EX-01 |
| SC-21 | V14.2.7 | Saved carts are deleted after 90 days without use and share links and the cart cookies exchanged for them expire after 14 days | 3 | Met | Test | AC-02; monthly retention job report |
| SC-22 | V8.3.2 | Revoking a link or closing an account stops access at once on every open and every request with the cart cookie | 3 | Met | Test | AC-08 and AC-17 call the service directly |
| SC-23 | V2.2.1 | Cart names are validated in the service as plain text of at most 40 characters | 1 | Met | Test | AC-11 |
| SC-24 | V3.3.3 | The cart cookie uses the __Host- prefix and the Secure and HttpOnly attributes with SameSite Strict | 2 | Met | Test | AC-16 |
| SC-25 | V14.2.3 | Share tokens are created only in the sharer's own session and are not sent to or stored by a system the sharer did not choose; integrations that carry one are reviewed by the checkout team | 2 | Met | Code review | AC-18; campaign changed to the signed-in cart page |

<a id="sec-criteria"></a>

## Acceptance criteria

The session wrote 14 acceptance criteria, 12 of them automated as tests in the checkout pipeline [1]. The design review added three automated criteria (AC-15 to AC-17) and the campaign leak one manual criterion (AC-18): 18 criteria, 15 automated. Tests for ownership, field-level access and revocation call the checkout service directly, without the storefront, so a rule enforced only in a client would fail them. The sign-in codes showed the failure this prevents: a rule sat in the client library, and an app with an older version of it skipped the rule [6].

<a id="tbl-criteria"></a>**Table 3.** Acceptance criteria

| Criterion | Requirement | Threat | How |
| :--- | :--- | :--- | :--- |
| AC-01 A token has 128 bits from the secure generator; the store holds only its hash | SC-16 | T-01 | Test |
| AC-02 A token older than 14 days opens nothing, nor does a cart cookie exchanged for it | SC-21 | T-01, T-13 | Test |
| AC-03 The shared response contains only allow-listed fields | SC-15 | T-02 | Test |
| AC-04 A new field on the cart model does not appear in the shared view | SC-15 | T-02 | Test |
| AC-05 One customer cannot read another's cart by identifier | SC-14 | T-05 | Test |
| AC-06 A token cannot change a cart | SC-14 | T-07 | Test |
| AC-07 Conversion re-prices every item and drops expired promotions | SC-17 | T-03 | Test |
| AC-08 A revoked link, or the link of a closed account, opens nothing on the next request | SC-22 | T-11 | Test |
| AC-09 A 21st saved cart is refused, and saving reserves no stock | SC-17 | T-04 | Test |
| AC-10 Conversion applies the quantity limits of a new order | SC-17 | T-12 | Test |
| AC-11 Cart names over 40 characters or with markup are refused by the service | SC-23 | T-09 | Test |
| AC-12 Link opens are limited per client under sale load | SC-18 | T-08 | Load test before the sale |
| AC-13 The shared cart page sends Referrer-Policy no-referrer | SC-19 | T-06 | Test |
| AC-14 Access logs of the storefront and the service hold no share token | SC-20 | T-06 | Inspection |
| AC-15 A GET of the share link returns no cart data, and rendering the page in a scripted browser posts nothing; only pressing *Open cart* starts the exchange | SC-20 | T-06, T-14 | Test |
| AC-16 The cart cookie has the __Host- prefix, Secure, HttpOnly and SameSite Strict | SC-24 | T-06 | Test |
| AC-17 Revoking a link ends access through cart cookies already issued | SC-22 | T-11 | Test |
| AC-18 Every integration that creates or carries a share token has the checkout team's recorded review | SC-25 | T-15 | Review |

The session set the 14-day expiry and the 20-cart limit [1]. The data protection officer set the 90-day retention period, and the team the 40-character name limit [5].

<a id="sec-gaps_and_plan"></a>

# Gaps and Plan

<a id="tbl-requirements-gaps"></a>**Table 4.** Gaps at the target level

| ID | ASVS | Requirement | Status | Owner |
| :--- | :--- | :--- | :--- | :--- |
| SC-20 | V14.2.1 | A share token is not kept in the address bar or in logs: the page exchanges it by POST for a cart cookie when the person presses Open cart | Partially met | Checkout team |

SC-20 is partial. ASVS asks that sensitive data such as a session token never travels in a URL (V14.2.1), and a share link is a URL that grants access. Share links are the feature: customers send them to family members who mostly have no account. The exposure is reduced instead. A GET of the link returns a page with no cart data, so link previews in messaging apps see nothing. Some mail scanners also run the page's script, so the script posts nothing by itself: the token goes to the back end only when the person presses *Open cart*. The back end exchanges it for a cart-scoped cookie and replaces the address with one without the token; access logs drop tokens. Two exposures remain: the message the sharer sent, which a scanner can store and replay, and the URL of the first request. Exception EX-01 records both.

SC-25 was not in version 1.0. A month after launch, a marketing campaign emailed customers their saved carts with a "buy now" link built by a marketing tool outside the checkout team's control. The link carried the share token in clear in the email tracking system, where hundreds of marketing staff could read it [1]. The tool had called the share endpoint for each customer through the internal service interface, so links were created that no customer had chosen to share [5]. The requirement that share links are visible only to the sharer and the people they choose had been applied to the feature but not to integrations other teams built on it. The tokens were revoked, and the campaign now links to the signed-in cart page. The catalogue gained a requirement that any integration carrying a capability token is reviewed by the token's owning team [1]. SC-25 is that requirement for saved carts, with one addition: the share endpoint accepts only the customer's own session.

<a id="sec-verification"></a>

# Verification

"Test" means an automated test in the checkout pipeline, or the load test for SC-18; "inspection" a recurring check of logs, configuration or a report; "review" a reviewed change. Twenty of the 25 requirements are verified by tests. Nineteen of those run in the pipeline on every change, so a release that breaks one does not reach customers. The other, SC-18, is checked by a load test before each sale; between load tests the alert on invalid tokens is the only sign that a limit has stopped working.

The penetration test before the sale covered the shared cart page and conversion, and found no issue in the feature [1]. After launch, monitoring showed about 2,000 blocked attempts a week to open expired or invalid links, most of them from a small number of automated clients [1]. SC-18 blocked them. With 128-bit tokens those attempts cannot find a live link; they matter as a sign of automated clients that will be busier at the sale peak (T-08).

<a id="sec-exceptions"></a>

# Exceptions

<a id="tbl-exceptions"></a>**Table 5.** Accepted exceptions

| Id | Requirement | What is accepted | Residual threat | Approved by | Review by |
| :--- | :--- | :--- | :--- | :--- | :--- |
| EX-01 | SC-20 (V14.2.1, level 1) | The share token travels in the link and the first request | T-06, T-14: a stored message, or a scanner that keeps the link, holds a working token for up to 14 days; it shows items and quantities, never a name or an address | Checkout product owner, 3 October 2025 | 30 June 2026 |

EX-01 is a risk acceptance, not a design note: it leaves a level 1 requirement partly unmet. The architecture review tracks moving the token to the URL fragment as AR-10. Browsers leave the fragment out of the request, so the token would be in no request URL and no access log, and the service would receive it only in the body of the POST. That removes the second exposure. The first stays as long as a link is what the customer shares, so SC-20 stays partial and EX-01 is then renewed for the link alone.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 3.6: Security requirements for saved carts*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch03-security-requirements-and-abuse-cases.qmd
2. OWASP Foundation (2025). *OWASP Application Security Verification Standard 5.0.0*. https://github.com/OWASP/ASVS/tree/master/5.0
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 3.1: Sources of security requirements*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch03-security-requirements-and-abuse-cases.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 1.6: Baseline of the checkout delivery system*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch01-secure-software-delivery-foundations.qmd
5. DocForge secure software delivery examples (2026). *Saved carts case: illustrative assumptions (cases/saved-carts/assumptions.yaml)*. https://github.com/cesarcastrocuba/docforge-secure-software-delivery/blob/main/cases/saved-carts/assumptions.yaml
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, Section 4.6: Threat modelling a change, not a system*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/v1.14.0/manuscript/chapters/ch04-threat-modelling-in-delivery-teams.qmd
