---
title: "Saved carts: secure in four person-days"
subtitle: "What the requirements work bought, and the leak no review asked about"
author: "Checkout champion"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2026-02-20"
topic: "Secure requirements for a tier 1 feature"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: Champions guild and engineering managers
# Saved carts: secure in four person-days
What the requirements work bought, and the leak no review asked about

Note:
Saved carts went live before the sale. This is what the security work cost, what it found, and the one thing we got wrong, so that other teams can reuse the method [@cart-handbook, Section 3.6].

---

<!-- layout: section -->
# What we built
A feature that shares data with people who are not signed in

---

<!-- layout: cards -->
Kicker: Why the feature was risky
# A share link reaches customer data without a sign-in

## Personal data
- Carts belong to a named customer
- A competitor leaked addresses through links

## Prices
- A cart can outlive its promotion
- Conversion happens days later

## Stock
- Carts could hold limited items
- Bots work hardest in the sale

Source: [@cart-handbook, Section 3.6]

Note:
The checkout service is tier 1, the sale was eight weeks away and the team had two sprints.

---

<!-- layout: comparison -->
Kicker: Three ways to set the requirements
# A generated baseline plus one hour on abuse fit the risk and the deadline

| Option | Finds feature risks | Fits two sprints |
| :--- | :--- | :--- |
| Generic tier 1 checklist | No: misses sharing and pricing | Yes |
| Two-day threat modelling workshop | Yes | No |
| Catalogue baseline plus abuse case session {.highlight} | Yes | Yes |

Source: [@cart-handbook, Section 3.6]

Note:
The session depends on the right people in the room: the champion, a fraud analyst and a product security engineer.

---

<!-- layout: section -->
# What it cost and found
Most requirements were already met by the platform

---

<!-- layout: cards -->
<!-- condensed: keep -->
Kicker: The work
# The platform met 13 of 18 requirements; the session found 11 abuse cases

## Catalogue
- 18 requirements generated
- 13 met by template and platform

## Abuse cases
- 11 cases in one hour
- Links, addresses, prices, stock

## Criteria
- 14 acceptance criteria
- 12 automated as tests

Source: [@cart-handbook, Section 3.6]

Note:
The fraud analyst brought the stock and promotion cases; nobody in engineering had thought of saving carts in bulk to hold limited stock.

---

<!-- layout: cards -->
Kicker: Three design decisions
# Removing a risk beat limiting it

## No reservation
- Saved carts hold no stock
- Bulk saving gains nothing

## No stored price
- Conversion prices as new
- Expired promotions cannot return

## A separate shared view
- Items and quantities only
- New fields are not shared by default

Source: [@cart-handbook, Section 3.6]

Note:
The separate view came from the design review: the draft hid the owner's personal fields instead, which would have shared any field added later.

---

<!-- layout: content -->
Kicker: Results
# Four person-days bought a quiet season

- Security work: about 4 person-days against a 40-day feature
- Penetration test before the sale: no issue in the feature
- First three months: no abuse recorded by the fraud team
- About 2,000 attempts a week to open invalid links, blocked

Source: [@cart-handbook, Section 3.6]

Note:
Most blocked attempts come from a small number of automated clients. Edge blocking is planned before the next sale.

---

<!-- layout: section -->
# What we missed
Another team built on the feature

---

<!-- layout: content -->
<!-- condensed: keep -->
Kicker: The campaign leak
# A campaign put share tokens where hundreds of staff could read them

```diagram
type: incident-timeline
id: fig-deck-leak
title: "Share tokens in the email tracking system"
alt: "Timeline. A month after launch, marketing starts a campaign that emails customers their saved carts with a buy now link. The email tool stores the links, tokens included, in the tracking system. A marketing analyst asks why tracking reports contain cart links. The checkout team revokes the exposed tokens the same day. The campaign is changed to link to the signed-in cart page. The catalogue adds a requirement that integrations carrying a capability token are reviewed by the token's owning team."
phases:
  - {id: change, label: Change}
  - {id: detect, label: Detect}
  - {id: respond, label: Respond}
  - {id: recover, label: Recover}
events:
  - {id: start, time: "Day 0", label: Campaign emails saved carts, phase: change}
  - {id: stored, time: "Day 0", label: Links with tokens stored for tracking, phase: change}
  - {id: asked, time: "Day 5", label: Analyst asks about cart links, kind: milestone, phase: detect}
  - {id: revoke, time: "Day 5", label: Exposed tokens revoked, kind: action, phase: respond}
  - {id: relink, time: "Day 6", label: Campaign links to signed-in cart, kind: action, phase: recover}
  - {id: rule, time: "Day 9", label: Catalogue rule for token integrations, kind: action, phase: recover}
```

Source: [@cart-handbook, Section 3.6]

Note:
The days after the campaign start, and how the leak was noticed, are the case's reading. No exposed token was used to open a cart before it was revoked; the open records per token show it.

---

<!-- layout: cards -->
Kicker: What changed
# Who builds on a feature is now a review question

## Change template
- Capability tokens trigger a model
- Wherever the change is built

## Integrations
- Token-carrying ones reviewed
- By the team that owns the token

## Reviews
- One question on every tier 1 agenda
- Who will use what this creates?

Source: [@cart-handbook, Section 3.6]

Note:
Nothing in saved carts was wrong. The model had no flow out of the checkout team, so no review asked.

---

<!-- layout: closing -->
# Design the feature, then ask who builds on it
Next: the method goes into the champions' guide for every high-risk feature
