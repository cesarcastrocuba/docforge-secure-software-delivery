---
title: "Security Requirements: Saved Carts"
subtitle: "ASVS 5.0.0 level 2 requirements for saving, sharing and converting carts"
doc_type: "security-requirements"
system: "Saved carts in the checkout service and the storefront back end for front end"
target_level: 2
asvs_version: "5.0.0"
version: "1.1.0"
status: "Approved"
owner: "Checkout champion"
language: "en"
date: "2025-12-12"
data:
  requirements: "data/requirements.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Checkout champion"
  reviewers:
    - "Product security engineer"
    - "Fraud analyst"
    - "Data protection officer"
  approvers:
    - "Checkout product owner"
  history:
    - version: "1.0.0"
      date: "2025-09-22"
      author: "Checkout champion"
      changes: "18 requirements from the tier 1 catalogue, five from the abuse case session, 14 acceptance criteria"
    - version: "1.0.1"
      date: "2025-10-03"
      author: "Checkout champion"
      changes: "After the design review: SC-24 for the cart cookie, SC-20 and SC-22 restated for the token exchange, AC-02 extended to cart cookies, AC-15 to AC-17, exception EX-01"
    - version: "1.1.0"
      date: "2025-12-12"
      author: "Checkout champion"
      changes: "SC-25 and AC-18 after share tokens reached the email tracking system; statuses after launch"
---

# Scope {#sec-scope}

These requirements apply to saved carts: saving a cart, sharing it through a link, viewing a shared cart and converting a saved cart into an order. They cover the checkout service and the storefront back end for front end [@cart-handbook-3-6]. Payment is out of scope: conversion hands the cart to the existing order flow, whose requirements do not change.

<!-- standards -->

The requirement texts are the team's own words; the ASVS column gives the requirement each traces to [@cart-asvs]. The threat ids refer to the threat model of the same change.

## How the set was built {#sec-selection}

The team compared a generic tier 1 checklist, a two-day workshop and a generated baseline plus an abuse case session, and chose the last one: the checklist would miss the sharing and pricing risks, and the workshop would miss the sale [@cart-handbook-3-6]. The set has three sources:

1. **The catalogue.** The product security team's requirements catalogue tags each requirement with its sources and tiers and generates a set for a service [@cart-handbook-3-1]. For saved carts it gave 18 requirements, and the service template and the platform already meet 13 of them [@cart-handbook-3-6]. Those are SC-01 to SC-13. The other five, SC-14 to SC-18, are generic ASVS requirements that the team had to implement for the feature: object and field access, non-guessable values, business limits and anti-automation.
2. **The abuse case session.** A one-hour session with the champion, a fraud analyst and a product security engineer listed 11 abuse cases [@cart-handbook-3-6]. They turned the generic requirements into feature rules, written as acceptance criteria: 20 carts at most, no stock reservation, re-pricing at conversion. Five cases needed requirements the catalogue had not generated: the referrer policy (SC-19), the token in the link (SC-20), retention and expiry (SC-21), immediate revocation (SC-22) and cart names (SC-23).
3. **Later reviews.** The design review added SC-24 for the cookie that the token exchange introduced, and the campaign leak added SC-25.

Generic requirements and feature requirements are kept apart on purpose. The inherited 13 are verified once by the platform for every service. The feature's 12 requirements have acceptance criteria that the team owns.

## What the platform covers {#sec-inherited}

Every service is built from the shared service template, which already enforces authentication and structured logging [@cart-handbook-1-6]. The 13 catalogue requirements that the template and platform meet cover sessions, headers, logging and error handling [@cart-assumptions]. The team does not re-specify them. It checks only that the new shared cart page does not weaken them. The page has its own content security policy with no third-party script source, because a third-party script on that page could read the token (T-06).

# Target Level {#sec-target_level}

The feature handles personal data and prices in a tier 1 service, so it targets ASVS level 2. Two level 3 requirements are included. Immediate revocation (V8.3.2): a sharer who withdraws a link expects it to stop working at once, not when a cache expires. Automatic deletion on a schedule (V14.2.7): saved carts link a customer to what they buy, and the data protection officer asked for a fixed retention period.

<!-- requirements-summary -->

# Requirements {#sec-requirements}

SC-01 to SC-13 are inherited from the platform, SC-14 to SC-18 come from the catalogue and belong to the feature, SC-19 to SC-23 come from the abuse case session, and SC-24 and SC-25 were added by the design review and after the campaign leak.

<!-- requirements-table -->

## Acceptance criteria {#sec-criteria}

The session wrote 14 acceptance criteria, 12 of them automated as tests in the checkout pipeline [@cart-handbook-3-6]. The design review added three automated criteria (AC-15 to AC-17) and the campaign leak one manual criterion (AC-18): 18 criteria, 15 automated. Tests for ownership, field-level access and revocation call the checkout service directly, without the storefront, so a rule enforced only in a client would fail them. The sign-in codes showed the failure this prevents: a rule sat in the client library, and an app with an older version of it skipped the rule [@cart-handbook-4-6].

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

: Acceptance criteria {#tbl-criteria}

The session set the 14-day expiry and the 20-cart limit [@cart-handbook-3-6]. The data protection officer set the 90-day retention period, and the team the 40-character name limit [@cart-assumptions].

# Gaps and Plan {#sec-gaps_and_plan}

<!-- requirements-gaps -->

SC-20 is partial. ASVS asks that sensitive data such as a session token never travels in a URL (V14.2.1), and a share link is a URL that grants access. Share links are the feature: customers send them to family members who mostly have no account. The exposure is reduced instead. A GET of the link returns a page with no cart data, so link previews in messaging apps see nothing. Some mail scanners also run the page's script, so the script posts nothing by itself: the token goes to the back end only when the person presses *Open cart*. The back end exchanges it for a cart-scoped cookie and replaces the address with one without the token; access logs drop tokens. Two exposures remain: the message the sharer sent, which a scanner can store and replay, and the URL of the first request. Exception EX-01 records both.

SC-25 was not in version 1.0. A month after launch, a marketing campaign emailed customers their saved carts with a "buy now" link built by a marketing tool outside the checkout team's control. The link carried the share token in clear in the email tracking system, where hundreds of marketing staff could read it [@cart-handbook-3-6]. The tool had called the share endpoint for each customer through the internal service interface, so links were created that no customer had chosen to share [@cart-assumptions]. The requirement that share links are visible only to the sharer and the people they choose had been applied to the feature but not to integrations other teams built on it. The tokens were revoked, and the campaign now links to the signed-in cart page. The catalogue gained a requirement that any integration carrying a capability token is reviewed by the token's owning team [@cart-handbook-3-6]. SC-25 is that requirement for saved carts, with one addition: the share endpoint accepts only the customer's own session.

# Verification {#sec-verification}

"Test" means an automated test in the checkout pipeline, or the load test for SC-18; "inspection" a recurring check of logs, configuration or a report; "review" a reviewed change. Twenty of the 25 requirements are verified by tests. Nineteen of those run in the pipeline on every change, so a release that breaks one does not reach customers. The other, SC-18, is checked by a load test before each sale; between load tests the alert on invalid tokens is the only sign that a limit has stopped working.

The penetration test before the sale covered the shared cart page and conversion, and found no issue in the feature [@cart-handbook-3-6]. After launch, monitoring showed about 2,000 blocked attempts a week to open expired or invalid links, most of them from a small number of automated clients [@cart-handbook-3-6]. SC-18 blocked them. With 128-bit tokens those attempts cannot find a live link; they matter as a sign of automated clients that will be busier at the sale peak (T-08).

# Exceptions {#sec-exceptions}

| Id | Requirement | What is accepted | Residual threat | Approved by | Review by |
| :--- | :--- | :--- | :--- | :--- | :--- |
| EX-01 | SC-20 (V14.2.1, level 1) | The share token travels in the link and the first request | T-06, T-14: a stored message, or a scanner that keeps the link, holds a working token for up to 14 days; it shows items and quantities, never a name or an address | Checkout product owner, 3 October 2025 | 30 June 2026 |

: Accepted exceptions {#tbl-exceptions}

EX-01 is a risk acceptance, not a design note: it leaves a level 1 requirement partly unmet. The architecture review tracks moving the token to the URL fragment as AR-10. Browsers leave the fragment out of the request, so the token would be in no request URL and no access log, and the service would receive it only in the body of the POST. That removes the second exposure. The first stays as long as a link is what the customer shares, so SC-20 stays partial and EX-01 is then renewed for the link alone.
