# Order alerts (`OA`), all brands

Alerts arrive in **#cs-order-alerts**. Each alert gets a path below. Customer wording is in the [Template Library](../toolkit/templates/README.md); this page links to it and never copies it.

> **Start here (every alert)**
> 1. Open the order in Shopify (`SPY`). Check Gorgias for an open ticket on the same order (`GRS`). Continue there; never open a second ticket.
> 2. Find the order's **route** (table below). Shopify is not always where the change happens.
> 3. Pick the path:
>
> | Alert | Path |
> |---|---|
> | Unfulfilled order (48+ hrs) | [OA-UNF-01](#unfulfilled-48-hours) |
> | Unfulfilled after hold release (48+ hrs) | [OA-UNF-02](#unfulfilled-after-hold-release) |
> | VitalBloo unfulfilled 5+ days | [OA-UNF-03](#vitalbloo-unfulfilled-5-days) |
> | Held order, 7 days | [OA-HLD-01](#held-order-7-days) |
> | P.O. Box shipping address detected | [OA-ADR-01](#po-box-detected) |
> | Address validation (error or warning) | [OA-ADR-02](#address-validation) |
> | VitalBloo possible P.O. Box missed (UniUni risk) | [OA-ADR-03](#vitalbloo-possible-po-box-missed-uniuni-risk) |
> | Phone team alert ("Send Alert to Email Team" = True; Helpfully only) | [OA-PHN-01](#phone-team-alert) |
> | Shipping Issue Alert | [OA-SHIP-01 to -06](#shipping-issue-alert) |

## Routes

| Brand / route | Who can act on the order | How to ask | Brand page |
|---|---|---|---|
| XinYou brands (TH, Hematos) | XinYou | Supplier ticket in **#cs-xy-requests**, tag **Susan and Lucy** (same channel as the old #cs-th_tickets) | — |
| VitalBloo | Launch Fulfillment (Deposco) | **LF Ticket Form** in **#cs-vb-lf** to contact LF; **VB-Claims** in #cs-vb-lf for a carrier claim (lost, damaged); reships and refunds by **CS Order Request** in #cs-order-requests | [VitalBloo (VB) playbook paths](../brands/vitalbloo/README.md) |
| Mamafique leggings (ShiptQuick) | Agent in Shopify + ShipHero before a label; Rocky / Lindsey after | **#mamafique_shiptquick** | [Mamafique (MA) playbook paths](../brands/mamafique/README.md) |
| Mamafique other items (Zendrop) | Zendrop | **/ZD Ticket** in **#mamafique_zendrop** | [Mamafique (MA) playbook paths](../brands/mamafique/README.md) |

## Rules on every path

| Rule | What to do |
|---|---|
| Thread comment | After **every** action, a short comment in the alert thread: path code, what you did, ticket or request link. Thread comments count as productivity. |
| Contact the customer | Only when they need to act. Fixable from our side → fix it, no email. |
| Unresponsive | One follow-up. Then close the ticket, tag **unresponsive**, keep the order **on hold**, and add a Shopify timeline comment saying why. (The tag stops the same alert coming back.) |
| Hold | Don't release a hold until the address is valid. |

---

## Unfulfilled 48 hours
Code: `OA-UNF-01`

| Step | Do |
|---|---|
| S1 | Find why it's still unfulfilled in Shopify. |
| S2 | Recent order or nothing to do → thread comment with the status. Done. |
| S3 | Pending cancel + refund → find the customer ticket and check it's being handled. Once cancelled and refunded in Shopify, the order shows "Fulfillment not required" and "Archived". |
| S4 | Another reason that needs action → follow that brand's path. Supplier-side or unclear → `OA-UNF-02` S2 for the route. |
| MA | **Mamafique:** Shopify doesn't show why, so check the item and the address. **Zendrop items:** search the order in the Zendrop app; usually out of stock. Other colors → ask Zendrop with a /ZD Ticket in #mamafique_zendrop whether they're available, then [Change order](../brands/mamafique/change-order.md). One color only → email the customer with the out-of-stock template ([MA out of stock](../brands/mamafique/out-of-stock.md)). **Leggings (ShipHero):** usually in stock, so look for another cause, most often an "incorrect address" message. Fix the address in ShipHero (it syncs to Shopify): accepted → status "Ready"; still "Not ready to ship" → the address needs fixing. Address already valid → **Ignore Address Error**, then **Confirm**. |

Thread comment: `OA-UNF-01 – pending cancel, ticket [link] in progress`

---

## Unfulfilled after hold release
Code: `OA-UNF-02`

| Step | Do |
|---|---|
| S1 | Confirm the hold was released in Shopify. |
| S2 | **XinYou:** search the order # in #cs-xy-requests. Ticket exists → reply in the thread, tag Susan and Lucy, say it's still unfulfilled. None → new supplier ticket, tag Susan and Lucy. |
| S3 | **XinYou says it shipped** with tracking: mark the order fulfilled in Shopify and add both tracking numbers (XinYou and local). |
| S4 | **VitalBloo:** check the stage in Deposco. Stuck → LF Ticket Form in #cs-vb-lf. **Mamafique:** leggings → check ShipHero, ask Rocky / Lindsey if needed; Zendrop items → ask Zendrop with a /ZD Ticket. |
| S5 | Thread comment with the action and link. |

Thread comment: `OA-UNF-02 – still unfulfilled, followed up with XinYou: [thread link]`

---

## VitalBloo unfulfilled 5 days
Code: `OA-UNF-03`

| Step | Do |
|---|---|
| S1 | Check the order in Shopify and its stage in Deposco. |
| S2 | **Still unfulfilled:** LF Ticket Form in #cs-vb-lf to confirm the status. Put the LF ticket link in the **LF Ticket Workflow** thread and the alert thread. |
| S3 | **Already shipped in Deposco, unfulfilled in Shopify:** **Mark as fulfilled** in Shopify and add the tracking from Deposco by hand. |
| S4 | Thread comment. |

Thread comment: `OA-UNF-03 – LF ticket submitted: [link]`

---

## Held order 7 days
Code: `OA-HLD-01`

Usually the **unresponsive** tag was never added after the customer went quiet.

| Step | Do |
|---|---|
| S1 | Read the Shopify timeline to see why it's on hold. Check Gorgias and the route's Slack thread for anything pending. |
| S2 | **Waiting on the supplier or fulfillment team:** follow up in the existing thread or ticket. |
| S3 | **Waiting on the customer:** follow the ticket's follow-up step. **Already unresponsive:** check the follow-up and closing were done; add the **unresponsive** tag and the timeline comment if missing. |
| S4 | **Reason resolved:** release the hold. |
| S5 | Thread comment. |

Thread comment: `OA-HLD-01 – unresponsive tag added, order stays on hold`

---

## P.O. Box detected
Code: `OA-ADR-01`

The order was held automatically and a Gorgias ticket was created. **XinYou brands only** (they can't ship to P.O. Box / APO / FPO). Mamafique and VitalBloo ship to P.O. Boxes: no customer contact, comment and release.

| Situation | Do | Customer |
|---|---|---|
| A physical address is also in the order | Keep the physical address only, release the hold, update XinYou (reply in the existing ticket or new **Change Address** ticket, tag Susan and Lucy). Internal note with the supplier ticket link. Close **without** emailing. | — |
| Only a P.O. Box | Link the order to the ticket. Email for a physical address. Snooze 1 day, Shopify timeline comment. One follow-up, then the unresponsive rule. Keep the hold. | [XY Cannot Ship to PO Box / APO / FPO](../toolkit/templates/address.md#xy--address--outbound--cannot-ship-to-po-box--apo--fpo) |
| Customer sends a physical address | Update Shopify, release the hold, update XinYou as above. Confirm to the customer. | [Address Updated](../toolkit/templates/address.md#ab--address--change--unfulfilled--address-updated) |

Thread comment: `OA-ADR-01 – P.O. Box only – emailed cx for physical address: [ticket link]`

---

## Address validation
Code: `OA-ADR-02`

**Fix it yourself when you can confirm it:** small spelling or direction errors, a city / state / ZIP mismatch you can verify, a municipality name different from the USPS city, or Shopify's suggestion. AI may help, but confirm with a map or postal source.

| Step | Do | Customer |
|---|---|---|
| S1 | Check Shopify's suggestion, the customer's past orders, Google Maps / Street View, USPS verifier. | |
| S2 | **Verified:** update the address in Shopify **and the route** (XinYou: reply or new Change Address ticket; VitalBloo: Deposco if CO, LF Ticket Form if SO New / Released; Mamafique: ShipHero / Zendrop app). Release the hold. No email. | — |
| S3 | **Can't verify:** find or create the Gorgias ticket, link the order, email naming the exact problem (city, state, ZIP, street, unit). One follow-up, then the unresponsive rule. Keep the hold. | [Outbound – Incomplete Address](../toolkit/templates/address.md#ab--address--outbound--incomplete-address) |
| S4 | **Customer replies:** verify again. Valid → as S2, then confirm to the customer. Still invalid → name the problem again, keep the hold. | [Address Updated](../toolkit/templates/address.md#ab--address--change--unfulfilled--address-updated) |

Thread comment: `OA-ADR-02 – ZIP corrected per USPS, hold released, XinYou ticket updated: [link]`

Brand pages: [MA-ADR-04](../brands/mamafique/address.md#address-problem-found-by-us) · [VB-ADR-04](../brands/vitalbloo/address.md#address-problem-found-by-us).

---

## VitalBloo possible P.O. Box missed (UniUni risk)
Code: `OA-ADR-03`

A possible P.O. Box that Deposco's automation may not catch, so the order could go to UniUni instead of USPS.

| Step | Do |
|---|---|
| S1 | Check the shipping address in Shopify: is it a P.O. Box? |
| S2 | **P.O. Box, not yet sent to Deposco:** rewrite Address Line 1 as **PO Box ###** so it routes to USPS, then release the hold. |
| S3 | **P.O. Box, already in Deposco:** LF Ticket Form in #cs-vb-lf asking to change Ship Via to USPS; link it in the LF Ticket Workflow thread and the alert thread. Release the hold once LF confirms. |
| S4 | **Not a P.O. Box:** release the hold. **Can't tell:** follow [OA-ADR-02](#address-validation) and keep it on hold. |
| S5 | Thread comment. |

Thread comment: `OA-ADR-03 – rewritten as PO Box, released`

---

## Phone team alert
Code: `OA-PHN-01`

> ⏳ **Helpfully phone team only.** Stays while Helpfully handles calls. Removed when the in-house phone team launches (next month) and hands off in Slack instead ([phone basics](../toolkit/phone-scripts/phone-basics.md#5-handoff-to-the-email-team)).

The phone agent set **Send Alert to Email Team = True** in the Shopify Order Link.

| Step | Do |
|---|---|
| S1 | Read the phone agent's Shopify timeline comments (and the handoff, if there is one). |
| S2 | Do the action through the route: VitalBloo → LF Ticket Form; XinYou → supplier ticket; Mamafique leggings → #mamafique_shiptquick; Zendrop items → /ZD Ticket. |
| S3 | Customer needs an update, or the phone agent asked us to contact them → outbound ticket. (VitalBloo: once LF answers.) |
| S4 | Thread comment for each action, with the LF / supplier / outbound ticket link. |

**Who owns the ticket**
- **VitalBloo:** whoever submits the LF ticket assigns it to themselves and also owns the outbound ticket. Unavailable when LF answers or the snooze ends → the next agent who picks it up owns both until it's resolved. No customer update needed → share LF's answer in the thread.
- **XinYou and Mamafique:** whoever handles the supplier's Slack update owns the outbound ticket until it's resolved.

Thread comment: `OA-PHN-01 – LF ticket submitted: [link]`

---

## Shipping issue alert
Codes: `OA-SHIP-01` to `-06`

The order already shipped. Check **local tracking** (the last-mile carrier's own site); the alert can be behind. Unknown carrier status → look it up first.

| Status | Code | Do | Customer |
|---|---|---|---|
| Ready for pickup | `OA-SHIP-01` | Email the location and deadline. Snooze 1 day, one follow-up, close. | [Available for Pickup](../toolkit/templates/delivery.md#ab--delivery--available-for-pickup) |
| Failed attempt | `OA-SHIP-02` | Carrier will retry or it's moving → no email. Customer must act → ask them to contact the courier. | [Failed Delivery – Contact Courier](../toolkit/templates/delivery.md#ab--delivery--failed-delivery--contact-courier) |
| Failed attempt – invalid address | `OA-SHIP-03` | Compare Shopify and the carrier note; verify. Email for the full address. Still with the carrier → customer redirects with the courier. Returning → `-04`. Update Shopify and the route for any reship. | [Outbound – Incomplete Address](../toolkit/templates/address.md#ab--address--outbound--incomplete-address) |
| Returning / returned to sender | `OA-SHIP-04` | Email to confirm the address. Confirmed → reship through the route (first reship free; second → #cs-general). Refund asked → reship + offer first (VB and MA leggings: one free item **or** SPECIAL25; XinYou and Zendrop: SPECIAL25), refund if declined. | [Returned to Sender – Free Reshipment](../toolkit/templates/delivery.md#ab--delivery--returned-to-sender--free-reshipment) · [Reshipment + SPECIAL25](../toolkit/templates/delivery.md#ab--delivery--refund-request--reshipment--special25) |
| Exception, no clear reason | `OA-SHIP-05` | Moving or a temporary delay → no email, comment "Monitoring", recheck. Customer must act → email the step. Ask the route to check: XinYou, LF, Zendrop (/ZD Ticket). **Not** ShiptQuick (no say over the carrier). Turns into lost / RTS / DNR → the brand's delivery page. | — |
| Already delivered or handled | `OA-SHIP-06` | No contact. Comment only. | — |

Reships go through the route: XinYou supplier ticket · VitalBloo CS Order Request in #cs-order-requests, plus **VB-Claims** in #cs-vb-lf when the parcel was lost or damaged by the carrier · Mamafique leggings CS Order Request (CA: #cs-ca-orders) · Zendrop items send a /ZD Ticket.

Thread comments: `OA-SHIP-04 – RTS – emailed cx to confirm address for reship: [ticket link]` → later `Reship requested: [request link]`.

---

