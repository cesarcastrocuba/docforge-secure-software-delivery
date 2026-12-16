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
  approvers:
    - "Checkout product owner"
  history:
    - version: "1.0.0"
      date: "2025-09-22"
      author: "Checkout champion"
      changes: "18 requirements from the tier 1 catalogue, four from the abuse case session, 14 acceptance criteria"
    - version: "1.1.0"
      date: "2025-12-12"
      author: "Checkout champion"
      changes: "SC-22 added after share tokens reached the email tracking system; statuses after launch"
---

# Scope {#sec-scope}

These requirements apply to saved carts: saving a cart, sharing it through a link, viewing a shared cart and converting a saved cart into an order. They cover the checkout service and the storefront back end for front end [@cart-handbook-3-6]. Payment is out of scope: conversion hands the cart to the existing order flow, whose requirements do not change.

<!-- standards -->

The requirement texts are the team's own words; the ASVS column gives the requirement each traces to [@cart-asvs]. The threat ids refer to the threat model of the same change.

## How the set was built {#sec-selection}

The team did not start from a blank page or a two-day workshop. It used two sources, as the handbook recommends for a tier 1 feature on a tight timeline [@cart-handbook-3-6]:

1. **The catalogue.** The requirements catalogue generates the applicable ASVS subset for a tier 1 service from a short questionnaire about the change. For saved carts it gave 18 requirements. The service template and the platform already meet 13 of them (SC-01 to SC-13), so only five were new work for the team (SC-14 to SC-18) [@cart-handbook-3-6].
2. **The abuse case session.** A one-hour session with the champion, a fraud analyst and a product security engineer listed 11 abuse cases [@cart-handbook-3-6]. Four of them needed requirements the catalogue had not generated: the referrer policy (SC-19), the token in the link (SC-20), retention (SC-21) and immediate revocation (SC-23).

Generic requirements and feature requirements are kept apart on purpose. The inherited 13 are verified once by the platform for every service. The feature's own requirements each have acceptance criteria that the team owns.

## What the platform covers {#sec-inherited}

Sessions, cookies, security headers, logging and error handling come from the service template [@cart-handbook-1-6]. The team does not re-specify them. It checks only that the new shared cart page does not weaken them. The page has its own content security policy with no third-party script source, because a third-party script on that page could read the token (T-06).

# Target Level {#sec-target_level}

The feature handles personal data and prices in a tier 1 service, so it targets ASVS level 2. One level 3 requirement is included: immediate revocation (V8.3.2). A sharer who withdraws a link expects it to stop working at once, not when a cache expires.

<!-- requirements-summary -->

# Requirements {#sec-requirements}

<!-- requirements-table -->

## Acceptance criteria {#sec-criteria}

The feature's requirements are verified by 14 acceptance criteria written in the abuse case session. Twelve are automated tests in the checkout pipeline [@cart-handbook-3-6]. Tests for ownership and field-level access call the checkout service directly, without the storefront, so a rule enforced only in a client would fail them [@cart-handbook-4-6].

| Criterion | Requirement | Threat | How |
| :--- | :--- | :--- | :--- |
| AC-01 A token has 128 bits from the secure generator; only its hash is stored | SC-16 | T-01 | Test |
| AC-02 A token older than 14 days opens nothing | SC-16 | T-01 | Test |
| AC-03 The shared response contains only allow-listed fields | SC-15 | T-02 | Test |
| AC-04 A new field on the cart model does not appear in the shared view | SC-15 | T-02 | Test |
| AC-05 One customer cannot read another's cart by identifier | SC-14 | T-05 | Test |
| AC-06 A token cannot change a cart | SC-14 | T-07 | Test |
| AC-07 Conversion re-prices every item | SC-17 | T-03 | Test |
| AC-08 An expired promotion is not applied at conversion | SC-17 | T-03 | Test |
| AC-09 A 21st saved cart is refused, and saving reserves no stock | SC-17 | T-04 | Test |
| AC-10 Conversion applies the quantity limits of a new order | SC-17 | T-13 | Test |
| AC-11 Cart names over 40 characters or with markup are refused | SC-13 | T-09 | Test |
| AC-12 Link opens are limited per client under sale load | SC-18 | T-08 | Load test before the sale |
| AC-13 The shared cart page sends Referrer-Policy no-referrer | SC-19 | T-06 | Test |
| AC-14 No token remains in the address bar or the access logs after first open | SC-20 | T-06 | Inspection |

: Acceptance criteria {#tbl-criteria}

The 90-day retention period, the 40-character name limit and the 14-day expiry were set in the session [@cart-handbook-3-6] [@cart-assumptions].

# Gaps and Plan {#sec-gaps_and_plan}

<!-- requirements-gaps -->

One requirement is partial, by design. ASVS asks that sensitive data never travels in a URL (V14.2.1), and a share link is a URL that grants access. The team kept links, because customers share them through messaging apps that carry nothing else. It reduced the exposure instead. On first open, the storefront exchanges the token for a short-lived cookie scoped to that cart. It then removes the token from the address bar, and the access logs drop it. The product security engineer recorded this as a design decision with the threat it leaves (T-06) [@cart-assumptions].

SC-22 was not in version 1.0. A month after launch, a marketing campaign emailed customers their saved carts with a link built in marketing's own tool. The link carried the share token in clear into the email tracking system, where hundreds of marketing staff could read it [@cart-handbook-3-6]. The requirement that share links are visible only to the sharer and the people they choose had been applied to the feature but not to integrations other teams built on it. The tokens were revoked, and the campaign now links to the signed-in cart page. The catalogue gained a requirement that any integration carrying a capability token is reviewed by the token's owning team [@cart-handbook-3-6]. SC-22 is that requirement for saved carts.

# Verification {#sec-verification}

"Test" means an automated test in the checkout pipeline; "inspection" a recurring check of logs, configuration or a report; "review" a reviewed change. Seventeen of the 23 requirements are verified by tests, so a release that breaks one of them does not reach customers.

The penetration test before the sale covered the shared cart page and conversion, and found no issue in the feature [@cart-handbook-3-6]. After launch, monitoring blocked about 2,000 attempts a week to open expired or invalid links, most of them from a small number of automated clients [@cart-handbook-3-6]. That is SC-18 working, and it is why T-08 keeps a medium residual risk.

# Exceptions {#sec-exceptions}

No exception is accepted. SC-20 is partial under a recorded design decision, not an exception. If the team ever removed the token exchange, SC-20 would become not met, and the change would need the product owner's approval with an end date.
