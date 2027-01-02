# Saved carts: four person-days of requirements, one leak

*What the requirements work bought, and the leak no review asked about*

Checkout champion · 2026-02-20
# Saved carts: four person-days of requirements, one leak

<sub>CHAMPIONS GUILD AND ENGINEERING MANAGERS</sub>

What the requirements work bought, and the leak no review asked about

<details>
<summary>Speaker notes</summary>

Saved carts went live before the sale. This is what the security work cost, what it found, and the one thing we got wrong, so that other teams can reuse the method.

</details>

## What we built

A feature that shares data with people who are not signed in

<sub>WHY THE FEATURE WAS RISKY</sub>

## A share link reaches customer data without a sign-in

### Personal data

- Carts belong to a named customer
- A competitor leaked addresses through links

### Prices

- A cart can outlive its promotion
- Conversion is a new order later

### Stock

- Carts could hold limited items
- Saving in bulk could hoard them

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.14.0 Section 3.6

<details>
<summary>Speaker notes</summary>

The checkout service is tier 1, the sale was eight weeks away and the team had two sprints.

</details>

<sub>THREE WAYS TO SET THE REQUIREMENTS</sub>

## A generated baseline plus one hour on abuse fit the risk and the deadline

| Option | Finds feature risks | Fits two sprints |
|:--- |:--- |:--- |
| Generic tier 1 checklist | No: misses sharing and pricing | Yes |
| Two-day threat modelling workshop | Yes | No |
| Catalogue baseline plus abuse case session | Yes | Yes |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.14.0 Section 3.6

<details>
<summary>Speaker notes</summary>

The session depends on the right people in the room: the champion, a fraud analyst and a product security engineer.

</details>

## What it cost and found

Most requirements were already met by the platform

<sub>THE WORK</sub>

## The platform met 13 of 18 requirements; the session found 11 abuse cases

### Catalogue

- 18 requirements generated
- 13 met by template and platform

### Abuse cases

- 11 cases in one hour
- Links, addresses, prices, stock

### Criteria

- 14 acceptance criteria
- 12 automated as tests

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.14.0 Section 3.6

<details>
<summary>Speaker notes</summary>

The catalogue gave generic limits; the session turned them into feature rules such as 20 carts at most and re-pricing at conversion. All eleven abuse cases are in the threat model, each with the threat it maps to.

</details>

<sub>THREE DESIGN DECISIONS</sub>

## Removing a risk beat limiting it

### No reservation

- Saved carts hold no stock
- Bulk saving gains nothing

### No stored price

- Conversion prices as new
- Expired promotions cannot return

### A separate shared view

- Items and quantities only
- New fields are not shared by default

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.14.0 Section 3.6

<details>
<summary>Speaker notes</summary>

The session required items and quantities only. The design review caught that the draft met the rule by hiding the owner's fields, which would have shared any field added later.

</details>

<sub>RESULTS</sub>

## The requirements work stopped abuse of the feature itself

- Requirements work: about 4 person-days, 10% of a 40-day feature
- Penetration test before the sale: no issue in the feature
- First three months: no abuse recorded by the fraud team
- About 2,000 attempts a week to open invalid links, blocked

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.14.0 Section 3.6

<details>
<summary>Speaker notes</summary>

Most blocked attempts come from a small number of automated clients. Against 128-bit tokens they find nothing. Edge blocking is planned before the next sale. Our target was under 10%, so we missed it by a hair. The four days are the abuse case session, the requirements, the threat model and the criteria. The design review and its six fixes took about three more, inside the feature's estimate. The load test and the penetration test cover all of checkout before the sale and are not counted.

</details>

## What we missed

Another team built on the feature

<sub>THE CAMPAIGN LEAK</sub>

## A campaign created share links and stored them where hundreds could read

<a id="fig-deck-leak"></a>

![Timeline. A month after launch, marketing starts a campaign that emails customers their saved carts with a buy now link. The marketing tool creates a share link for each customer and the links, tokens included, are stored in the email tracking system. A marketing analyst asks why tracking reports contain cart links. The checkout team revokes the exposed tokens the same day. The campaign is changed to link to the signed-in cart page. The catalogue adds a requirement that integrations carrying a capability token are reviewed by the token's owning team.](draft_files/diagram-1.svg)

Figure 1. Incident timeline diagram: Share tokens in the email tracking system

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.14.0 Section 3.6

<details>
<summary>Speaker notes</summary>

Day 0 is 3 December. Nobody was looking for this: a marketing analyst noticed the links in a report. The open records could not tell a customer's click from a colleague's, so every exposed token was treated as used and revoked: about 31,000 of them. The data protection officer documented the leak as a personal data breach; the shared view shows no name or address, and no notification was needed.

</details>

<sub>WHAT CHANGED</sub>

## Who builds on a feature is now a review question

### Catalogue rule

- Token-carrying integrations
- Reviewed by the owning team

### Campaign

- Links to the signed-in cart
- Carries no token

### Share endpoint

- Customer's own session only
- No internal callers

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Secure Software Delivery Handbook, release v1.14.0*. https://github.com/cesarcastrocuba/handbook-secure-software-delivery/releases/tag/v1.14.0 Section 3.6

<details>
<summary>Speaker notes</summary>

The shared view held. What failed was the boundary: the model had no flow out of the checkout team, and the share endpoint also trusted internal callers.

</details>

## Design the feature, then ask who builds on it

Next: the method goes into the champions' guide for every high-risk feature
