# Mamafique: Delivery (`MA-DLV`)

> **Start here**
> 1. Open the order in Shopify (`SPY`). Leggings = ShiptQuick (`MA-SH`), everything else = Zendrop (`MA-ZD`). Mixed orders ship as **two parcels**: leggings arrive first.
> 2. Open the tracking (`TRK`), local carrier site if there is one.
> 3. Check Gorgias for an open ticket on the same order. Continue there.
>
> | Tracking shows | Path |
> |---|---|
> | Not shipped / no label | [MA-DLV-01](#not-shipped-yet) |
> | Label created, no carrier scan | [MA-DLV-02](#label-created-no-scan) |
> | Moving | [MA-DLV-03](#in-transit-or-delayed) |
> | No new scan for days | [MA-DLV-04](#no-movement-or-lost) |
> | Failed attempt, pickup, returning to sender | [MA-DLV-05](#delivery-problem) |
> | Delivered, customer doesn't have it | [MA-DLV-06](#delivered-not-received-dnr) |

## Who to ask

| Route | Not shipped / label only | Moving or stuck at the carrier | Reship | Refund (customer declines reship + SPECIAL25) |
|---|---|---|---|---|
| Leggings (ShiptQuick) | Rocky / Lindsey in #mamafique_shiptquick | **Courier only.** ShiptQuick has no control over the carrier. | CS Order Request | CS Order Request, right away |
| Zendrop items | /ZD Ticket in #mamafique_zendrop | /ZD Ticket in #mamafique_zendrop | Send a /ZD Ticket | **Supplier first:** report it with a /ZD Ticket; refund once Zendrop confirms. Customer escalates over the wait → tag Steve, who decides on an early refund. Agent or @processor monitors until Zendrop confirms |

## Rules on every path

| Rule | What to do |
|---|---|
| Never confirm what the route hasn't confirmed | "I've asked our warehouse team and will update you within 24–48 hours." |
| Refund asked on Lost, RTS or DNR mismatch | Offer a free reship first, plus: **leggings** (US-based) → the customer's choice of one free item or **SPECIAL25**; **Zendrop items** (China-based) → **SPECIAL25** only. Refund only if they decline. |
| Reships | First one free. Second reship for the same order: Agent Form in #cs-general (Goodwill Approval). |
| Shipping fee refund | Only if the customer asks or complains about paying shipping. |
| High risk | Level 3 (bank, dispute or chargeback, BBB, regulator, lawyer, false advertising) → full refund, no offers, request type ESC/HR. See [Escalation](../../toolkit/templates/escalation.md). |
| Wording | "our warehouse team", "international shipment". Never China or Amazon. |
| California | Requests go to #cs-ca-orders. |

---

## Not shipped yet
Code: `MA-DLV-01`

| Step | Do | Customer |
|---|---|---|
| S1 | Within processing time → reassure. Close. | [Order Still Processing](../../toolkit/templates/delivery.md#ab--delivery--order-still-processing) |
| S2 | Past processing time → ask the route (table above). Snooze 1 day. | [Checking With Our Team](../../toolkit/templates/delivery.md#ab--delivery--checking-with-our-team) |
| S3 | Out of stock found → [Out of stock](../../toolkit/templates/out-of-stock.md) (`MA-OOS`). Otherwise give the update. | |

📞 **Phone:** ✅ S1. ↪️ S2: hand off and post to the route linking the handoff.

---

## Label created, no scan
Code: `MA-DLV-02`

| Step | Do | Customer |
|---|---|---|
| S1 | Under 48 hrs → reassure. Close. | [Awaiting Carrier Pickup](../../toolkit/templates/delivery.md#ab--delivery--awaiting-carrier-pickup) |
| S2 | 48+ hrs → ask the route (leggings: Rocky / Lindsey; Zendrop: /ZD Ticket). Snooze 1 day. | [Checking With Our Team](../../toolkit/templates/delivery.md#ab--delivery--checking-with-our-team) |

📞 **Phone:** ✅ S1. ↪️ S2.

---

## In transit or delayed
Code: `MA-DLV-03`

| Step | Do | Customer |
|---|---|---|
| S1 | Within the delivery window → give tracking. Close. | [In Transit – On Track](../../toolkit/templates/delivery.md#ab--delivery--in-transit--on-track) |
| S2 | Past the window → explain the delay, tracking link. Shipping refund only if asked (CS Order Request). | [In Transit – Delayed](../../toolkit/templates/delivery.md#ab--delivery--in-transit--delayed) |
| S3 | Still unhappy → **MAMA10** code. Still upset after that → $10 store credit (CS Order Request). Close. | [MA Delayed – Goodwill](../../toolkit/templates/delivery.md#ma--delivery--in-transit--delayed--goodwill) |
| S4 | Wants to cancel → [MA-CXL-03](cancellation.md#cancel-shipped). | |

📞 **Phone:** ✅ finish on the call (phone agent submits the request for a shipping refund or credit).

---

## No movement or lost
Code: `MA-DLV-04`

| Step | Do | Customer |
|---|---|---|
| S1 | No scan 3–4 days → monitor. Snooze. | [No Movement – Monitoring](../../toolkit/templates/delivery.md#ab--delivery--no-movement--monitoring) |
| S2 | 5+ days (or "Info Received" 48+ hrs) → leggings: check the carrier's site / contact the carrier; Zendrop: ask Zendrop with a /ZD Ticket. Snooze 1 day. | [Checking With Our Team](../../toolkit/templates/delivery.md#ab--delivery--checking-with-our-team) |
| S3 | 10+ calendar days and it can't be located → lost. Zendrop: report it with a /ZD Ticket. Offer a free reship. | [Lost – Free Reshipment](../../toolkit/templates/delivery.md#ab--delivery--lost--free-reshipment) |
| S4a | Accepts → reship (leggings: CS Order Request; Zendrop: send a /ZD Ticket). Close. | |
| S4b | Wants a refund → reship + offer (leggings: free item or SPECIAL25, their choice; Zendrop: SPECIAL25). Snooze 1 day. | [Refund Request – Reshipment + SPECIAL25](../../toolkit/templates/delivery.md#ab--delivery--refund-request--reshipment--special25) |
| S5 | Declines → leggings: CS Order Request (refund), close. Zendrop: request the refund with a /ZD Ticket; refund once Zendrop refunds us. | Leggings: [Refund Processed](../../toolkit/templates/delivery.md#ab--delivery--refund-processed) · Zendrop: [Refund Submitted to Warehouse Team](../../toolkit/templates/delivery.md#ab--delivery--refund-submitted-to-warehouse-team), then Refund Processed |

📞 **Phone:** ✅ S1, and offers in S3–S4. ↪️ anything that needs a /ZD Ticket or the carrier.

---

## Delivery problem
Code: `MA-DLV-05` (from #cs-order-alerts: `OA-SHIP-01` to `-04`)

| Step | Tracking shows | Do | Customer |
|---|---|---|---|
| S1 | Failed attempt (incl. invalid address) | Customer contacts the courier. Snooze 1 day. | [Failed Delivery – Contact Courier](../../toolkit/templates/delivery.md#ab--delivery--failed-delivery--contact-courier) |
| S2 | Held for pickup | Give the location and deadline. Snooze 1 day. | [Available for Pickup](../../toolkit/templates/delivery.md#ab--delivery--available-for-pickup) |
| S3 | Returning / returned to sender | Confirm the address, then free reship (leggings: CS Order Request; Zendrop: send a /ZD Ticket). Refund asked → `MA-DLV-04` S4b–S5. | [Returned to Sender – Free Reshipment](../../toolkit/templates/delivery.md#ab--delivery--returned-to-sender--free-reshipment) |

From an order alert: email only if the customer needs to act. Comment in the alert thread for every action.

📞 **Phone:** ✅ S1–S2 on the call. S3: ✅ confirm the address on the call; ↪️ for a Zendrop reship.

---

## Delivered not received (DNR)
Code: `MA-DLV-06`

| Step | Do | Customer |
|---|---|---|
| S0 | Check the proof of delivery (POD) against the address (QA checks this). Always include the POD in the first reply. **Doesn't match** → report to the carrier (leggings) or Zendrop (/ZD Ticket), free reship; refund asked → reship + offer, then refund. **No POD** → ask the carrier (leggings) or Zendrop (/ZD Ticket), snooze 1 day. | [POD Mismatch](../../toolkit/templates/delivery.md#ab--delivery--dnr--pod-mismatch--free-reshipment) · [No POD](../../toolkit/templates/delivery.md#ab--delivery--dnr--no-pod-available) · [Reshipment + SPECIAL25](../../toolkit/templates/delivery.md#ab--delivery--refund-request--reshipment--special25) |
| S1 | **POD matches:** help them look (household, neighbors, mailroom) and ask them to contact the courier. Snooze 1 day. | [DNR – Stage 1](../../toolkit/templates/delivery.md#ab--delivery--dnr--stage-1--initial-check) |
| S2 | Still missing and they complain → **one-time reship at our cost**, no claim needed. Confirm the address → CS Order Request (leggings) or send a /ZD Ticket in #mamafique_zendrop (Zendrop). Close. | [DNR – Stage 2 – One-Time Reshipment](../../toolkit/templates/delivery.md#ab--delivery--dnr--stage-2--one-time-reshipment) |
| S3 | Asks for a **refund** → they file a claim with the courier and send us a copy. Snooze 1 day. Copy received → CS Order Request (refund). **Zendrop items:** also send the claim in a /ZD Ticket and request the refund from Zendrop. | [DNR – Stage 3 – Claim Copy](../../toolkit/templates/delivery.md#ab--delivery--dnr--stage-3--refund--claim-copy-needed) → [Refund Processed](../../toolkit/templates/delivery.md#ab--delivery--refund-processed) |
| CA | **California:** reship or refund, their choice, no claim needed. | |

📞 **Phone:** ✅ S0–S2 on the call. ↪️ S3 (the claim copy comes by email).

---

## Internal note

```
CA Customer? No
Concern/s: Lost in transit, Zendrop item, no scan 12 days
Action Taken / Path: MA-DLV-04 S5 (reship + SPECIAL25 declined) → refund submitted via /ZD Ticket
Checked: SPY, TRK (last scan [date]), MA-ZD
Slack/Reign Link: [#mamafique_zendrop thread]
Status: Snoozed (waiting on Zendrop refund)
```

