# VitalBloo: Delivery (`VB-DLV`)

> **Start here**
> 1. Open the order in Shopify (`SPY`) and its stage in Deposco (`VB-LF`).
> 2. Open the tracking (`TRK`). Note the last scan date and the ETA.
> 3. Check Gorgias for an open ticket on the same order. Continue there.
>
> | Tracking shows | Path |
> |---|---|
> | Not shipped (unfulfilled, CO, SO New / Released) | [VB-DLV-01](#not-shipped-yet) |
> | Label created, no scan for 48+ hours | [VB-DLV-02](#label-created-no-scan) |
> | Moving | [VB-DLV-03](#in-transit) |
> | No new scan for 72+ hours, or lost (10+ days) | [VB-DLV-04](#no-movement-or-lost) |
> | Failed attempt, pickup, returning to sender | [VB-DLV-05](#delivery-problem) |
> | Delivered, customer doesn't have it | [VB-DLV-06](#delivered-not-received-dnr) |

## Rules on every path

| Rule | What to do |
|---|---|
| Wording | LF is "our fulfillment team". Give the ETA from tracking when there is one. |
| We don't call the courier | The customer contacts the courier (identity checks). We keep monitoring. |
| Refund asked on Lost, RTS or DNR mismatch | Offer a free reship plus the customer's choice of **one free bag** or **SPECIAL25** (US-based); refund only if declined. **California:** no extra offer, refund on request. |
| Reships and refunds | CS Order Request in #cs-order-requests (CA: #cs-ca-orders). |
| Lost or carrier-damaged parcel | **VB-Claims** form in #cs-vb-lf **and** a CS Order Request for the reship. |
| Status checks with LF | LF Ticket Form in #cs-vb-lf. Snooze the customer ticket while waiting. |
| Shipping fee refund | Only if the customer asks or complains about paying shipping. |
| High risk | Level 3 (bank, dispute or chargeback, BBB, regulator, lawyer, false advertising) → full refund, no offers, request type ESC/HR. See [Escalation](../../toolkit/templates/escalation.md). |
| No reply after an offer + one follow-up | Close with the offer left open. |

---

## Not shipped yet
Code: `VB-DLV-01`

Not shipped yet (unfulfilled, CO – Review / Sourced or SO – New / Released): explain it's being prepared and ships within about 1 business day. Template: [Order Still Processing](../../toolkit/templates/delivery.md#ab--delivery--order-still-processing). Shipped with no issue (SO – Complete): send the tracking link with [In Transit – On Track](../../toolkit/templates/delivery.md#ab--delivery--in-transit--on-track). Close.

---

## Label created, no scan
Code: `VB-DLV-02`

| Step | Do | Customer |
|---|---|---|
| S1 | Confirm "Label Created / Information Received" for **48+ hours** (don't count the weekend). Under 48 hours → explain it's waiting for pickup and close. | [Awaiting Carrier Pickup](../../toolkit/templates/delivery.md#ab--delivery--awaiting-carrier-pickup) |
| S2 | 48+ hours → LF Ticket Form in #cs-vb-lf (order #, status, hours without a scan). Snooze. | [Checking With Our Team](../../toolkit/templates/delivery.md#ab--delivery--checking-with-our-team) |
| S3 | 5+ days with no scan → go to `VB-DLV-04` S2. | |

---

## In transit
Code: `VB-DLV-03`

On track → [In Transit – On Track](../../toolkit/templates/delivery.md#ab--delivery--in-transit--on-track). Past the ETA but still moving → [In Transit – Delayed](../../toolkit/templates/delivery.md#ab--delivery--in-transit--delayed). Close.

---

## No movement or lost
Code: `VB-DLV-04`

| Step | Do | Customer |
|---|---|---|
| S1 | **72 hours – 4 days** without a scan: normal; monitor. Snooze until the next expected update. | [No Movement – Monitoring](../../toolkit/templates/delivery.md#ab--delivery--no-movement--monitoring) |
| S2 | **5+ days:** LF Ticket Form in #cs-vb-lf (status check). Snooze. | [Checking With Our Team](../../toolkit/templates/delivery.md#ab--delivery--checking-with-our-team) |
| S3 | **10+ calendar days** or LF confirms lost: offer a free reshipment, confirm the address (verify a new one). Accepted → **VB-Claims** form + CS Order Request (reship). Close. | [Lost – Free Reshipment](../../toolkit/templates/delivery.md#ab--delivery--lost--free-reshipment) |
| S4 | Wants a refund → reship + one free bag or SPECIAL25, their choice. Declined → VB-Claims + CS Order Request (refund). Close. CA: refund on request. | [Reshipment + SPECIAL25](../../toolkit/templates/delivery.md#ab--delivery--refund-request--reshipment--special25) · [Refund Processed](../../toolkit/templates/delivery.md#ab--delivery--refund-processed) |

---

## Delivery problem
Code: `VB-DLV-05` (from #cs-order-alerts: `OA-SHIP-01` to `-04`)

| Tracking shows | Do | Customer |
|---|---|---|
| Failed attempt | Ask them to contact the courier to rearrange. Couldn't reach the courier → LF Ticket Form (status + redelivery). Snooze. | [Failed Delivery – Contact Courier](../../toolkit/templates/delivery.md#ab--delivery--failed-delivery--contact-courier) |
| Held for pickup | Give the pickup location and deadline. | [Available for Pickup](../../toolkit/templates/delivery.md#ab--delivery--available-for-pickup) |
| Returning / returned to sender (RTS) | Explain the reason from tracking. Offer a free reshipment, confirm or verify the address. Accepted → CS Order Request. Refund asked → as `VB-DLV-04` S4. | [Returned to Sender – Free Reshipment](../../toolkit/templates/delivery.md#ab--delivery--returned-to-sender--free-reshipment) |

---

## Delivered not received (DNR)
Code: `VB-DLV-06`

| Step | Do | Customer |
|---|---|---|
| S0 | Check the proof of delivery (POD) against the address (QA checks this). Always include the POD in the first reply. **Doesn't match** → report to LF (LF Ticket Form in #cs-vb-lf), free reship; refund asked → reship + offer, then refund. **No POD** → ask LF (LF Ticket Form in #cs-vb-lf), snooze 1 day. | [POD Mismatch](../../toolkit/templates/delivery.md#ab--delivery--dnr--pod-mismatch--free-reshipment) · [No POD](../../toolkit/templates/delivery.md#ab--delivery--dnr--no-pod-available) · [Reshipment + SPECIAL25](../../toolkit/templates/delivery.md#ab--delivery--refund-request--reshipment--special25) |
| S1 | **POD matches:** help them look (household, neighbors, mailroom) and ask them to contact the courier. Snooze 1 day. | [DNR – Stage 1](../../toolkit/templates/delivery.md#ab--delivery--dnr--stage-1--initial-check) |
| S2 | Still missing and they complain → **one-time reship at our cost**, no claim needed. Confirm the address → CS Order Request in #cs-order-requests. Close. | [DNR – Stage 2 – One-Time Reshipment](../../toolkit/templates/delivery.md#ab--delivery--dnr--stage-2--one-time-reshipment) |
| S3 | Asks for a **refund** → they file a claim with the courier and send us a copy. Snooze 1 day. Copy received → CS Order Request (refund). | [DNR – Stage 3 – Claim Copy](../../toolkit/templates/delivery.md#ab--delivery--dnr--stage-3--refund--claim-copy-needed) → [Refund Processed](../../toolkit/templates/delivery.md#ab--delivery--refund-processed) |
| CA | **California:** reship or refund, their choice, no claim needed. | |

**Stolen after delivery (Porch Pirate Protection, PPP):** PPP bought → reship straight away, no claim ([Porch Pirate Protection](../../toolkit/templates/delivery.md#vb--delivery--dnr--porch-pirate-protection)). Not bought → the flow above.

No reply after the reship offer + one follow-up → close, offer left open.

📞 **Phone:** ✅ S0–S2 on the call. ↪️ S3 (the claim copy comes by email).

---

## Internal note

```
CA Customer? No
Concern/s: DNR, POD matches, day 6 after delivery
Action Taken / Path: VB-DLV-06 S6 → reshipment submitted
Checked: SPY, TRK (POD photo), VB-LF
Slack/Reign Link: [#cs-order-requests thread]
Status: Closed
```

