# Senior brands: Delivery (`XY-DLV`)

> **Start here**
> 1. Check Shopify (`SPY`) and tracking (`TRK`: 17Track, then the local carrier once handed over).
> 2. Pick the path:
>
> | What you see | Path |
> |---|---|
> | Unfulfilled, within 1–3 business days | [XY-DLV-01](#still-processing) |
> | "Info Received" | [XY-DLV-02](#info-received) |
> | Moving, on time or late | [XY-DLV-03](#in-transit) |
> | No new scan for 3+ days | [XY-DLV-04](#no-movement) |
> | 10+ days no scan, or XinYou says lost | [XY-DLV-05](#lost) |
> | Returned to sender | [XY-DLV-06](#returned-to-sender) |
> | Delivered, not received (DNR) | [XY-DLV-07](#delivered-not-received) |
> | Failed delivery / pickup notice | [XY-DLV-08](#failed-delivery-or-pickup) |
> | Wants to cancel because it's late | [Cancellation XY-CXL-04](cancellation.md#cancel-because-of-a-delay) |

## Rules on every path

| Rule | What to do |
|---|---|
| Timeline | Processing 1–3 business days; delivery **8–13 business days** after shipping. **Late only after the 13th business day**; before that, set the timeline. The Hematos and Karmi store pages still show 3–5 / 4–6 days: a customer quoting them gets the real timeline, and the order is late only after the 13th business day. |
| Never say | The supplier's name or the country. Say "international warehouse" only if needed. |
| Refund asked on lost, RTS or DNR mismatch | Free reship + **SPECIAL25** only (China-based: no free item, the supplier may still recover the parcel); refund if declined. |
| When the refund happens | **Supplier first, then us:** request the refund from XinYou in the thread; refund once XinYou confirms. Customer escalates over the wait → tag Steve, who decides on an early refund. Agent or @processor monitors until XinYou refunds. |
| Supplier refuses or offers part | Tag Steve in the supplier thread. |
| California | Reship or refund, the customer's choice, on lost, RTS and DNR. Requests go to #cs-ca-orders. |
| High risk | Level 3 (bank, dispute or chargeback, BBB, regulator, lawyer, false advertising) → full refund, no offers, request type ESC/HR; also request the refund from XinYou. See [Escalation](../../toolkit/templates/escalation.md). |
| Goodwill on a delay | Only if the customer asks: refund the shipping fee, or **$10 store credit** if shipping was free. Never up front. |

---

## Still processing
Code: `XY-DLV-01`

| Step | Do | Customer |
|---|---|---|
| S1 | Within 1–3 business days → explain. Past 3 business days → supplier ticket. | [Order Still Processing](../../toolkit/templates/delivery.md#ab--delivery--order-still-processing) |

---

## Info Received
Code: `XY-DLV-02`

| Step | Do | Customer |
|---|---|---|
| S1 | Under 48 hours → explain. | [Awaiting Carrier Pickup](../../toolkit/templates/delivery.md#ab--delivery--awaiting-carrier-pickup) |
| S2 | 48+ hours → supplier ticket. | [Checking With Our Team](../../toolkit/templates/delivery.md#ab--delivery--checking-with-our-team) |

---

## In transit
Code: `XY-DLV-03`

| Step | Do | Customer |
|---|---|---|
| S1 | Moving, within 13 business days of shipping → set the timeline. | [In Transit – On Track](../../toolkit/templates/delivery.md#ab--delivery--in-transit--on-track) |
| S2 | Customer asks about customs / where it ships from, or it's in customs. | [In Transit – International](../../toolkit/templates/delivery.md#xy--delivery--in-transit--international) |
| S3 | **Late** (past the 13th business day). Still moving → no supplier ticket. **No new scans, or stalled after customs clearance** → supplier ticket in #cs-xy-requests. Snooze and monitor. | [In Transit – Delayed](../../toolkit/templates/delivery.md#ab--delivery--in-transit--delayed) |
| S4 | Asks for goodwill or complains about the shipping fee → shipping-fee refund, or $10 store credit if shipping was free. | [Delay – Shipping Fee Refund or Store Credit](../../toolkit/templates/delivery.md#ab--delivery--delay--shipping-fee-refund-or-store-credit) |
| S5 | Wants to cancel or a refund while it's moving → [XY-CXL-04](cancellation.md#cancel-because-of-a-delay). | |

---

## No movement
Code: `XY-DLV-04`

| Step | Do | Customer |
|---|---|---|
| S1 | 3–4 days no scan → monitor. Snooze 2 days. | [No Movement – Monitoring](../../toolkit/templates/delivery.md#ab--delivery--no-movement--monitoring) |
| S2 | 5+ days → supplier ticket. | [Checking With Our Team](../../toolkit/templates/delivery.md#ab--delivery--checking-with-our-team) |
| S3 | 10+ days, or XinYou says lost → [XY-DLV-05](#lost). | |

---

## Lost
Code: `XY-DLV-05`

| Step | Do | Customer |
|---|---|---|
| S1 | XinYou confirms lost → offer a free reship. | [Lost – Free Reshipment](../../toolkit/templates/delivery.md#ab--delivery--lost--free-reshipment) |
| S2 | Wants a refund → reship + SPECIAL25. | [Refund Request – Reshipment + SPECIAL25](../../toolkit/templates/delivery.md#ab--delivery--refund-request--reshipment--special25) |
| S3a | Accepts → supplier ticket (reship), CS Order Request. Add the new tracking after the first scan. Close. | |
| S3b | Declines → refund request to XinYou in the thread, CS Order Request. | [Refund Submitted to Warehouse Team](../../toolkit/templates/delivery.md#ab--delivery--refund-submitted-to-warehouse-team) → [Refund Processed](../../toolkit/templates/delivery.md#ab--delivery--refund-processed) |

Supplier agreement: XinYou covers lost parcels **30 days** after shipping (45 for remote areas). A reship or refund before that is brand goodwill. Never tell the customer this.

---

## Returned to sender
Code: `XY-DLV-06`

| Step | Do | Customer |
|---|---|---|
| S1 | Find the reason (tracking, XinYou). Carrier or supplier fault, incl. a carrier failing because of access details → XinYou covers. Customer fault (wrong address, refused, not picked up) → our cost. | |
| S2 | Confirm the address, offer a free reship. | [Returned to Sender – Free Reshipment](../../toolkit/templates/delivery.md#ab--delivery--returned-to-sender--free-reshipment) |
| S3 | Wants a refund → reship + SPECIAL25 → refund if declined (as [XY-DLV-05 S2–S3](#lost)). Customer fault → goodwill reship, no refund up front: Agent Form in #cs-general if they insist. | [Refund Request – Reshipment + SPECIAL25](../../toolkit/templates/delivery.md#ab--delivery--refund-request--reshipment--special25) |

---

## Delivered not received
Code: `XY-DLV-07`

| Step | Do | Customer |
|---|---|---|
| S0 | Check the proof of delivery (POD) against the address (QA checks this). Always include the POD in the first reply. **Doesn't match** → report to XinYou (supplier ticket in #cs-xy-requests), free reship; refund asked → reship + offer, then refund. **No POD** → ask XinYou (supplier ticket in #cs-xy-requests), snooze 1 day. | [POD Mismatch](../../toolkit/templates/delivery.md#ab--delivery--dnr--pod-mismatch--free-reshipment) · [No POD](../../toolkit/templates/delivery.md#ab--delivery--dnr--no-pod-available) · [Reshipment + SPECIAL25](../../toolkit/templates/delivery.md#ab--delivery--refund-request--reshipment--special25) |
| S1 | **POD matches:** help them look (household, neighbors, mailroom) and ask them to contact the courier. Snooze 1 day. | [DNR – Stage 1](../../toolkit/templates/delivery.md#ab--delivery--dnr--stage-1--initial-check) |
| S2 | Still missing and they complain → **one-time reship at our cost**, no claim needed. Confirm the address → supplier ticket for the reship (XinYou covers a POD mismatch or unsafe / unclear POD; a matching POD is our cost) + CS Order Request. Close. | [DNR – Stage 2 – One-Time Reshipment](../../toolkit/templates/delivery.md#ab--delivery--dnr--stage-2--one-time-reshipment) |
| S3 | Asks for a **refund** → they file a claim with the courier and send us a copy. Snooze 1 day. Copy received → CS Order Request (refund). Also forward the claim in the supplier ticket and request the refund from XinYou. | [DNR – Stage 3 – Claim Copy](../../toolkit/templates/delivery.md#ab--delivery--dnr--stage-3--refund--claim-copy-needed) → [Refund Processed](../../toolkit/templates/delivery.md#ab--delivery--refund-processed) |
| CA | **California:** reship or refund, their choice, no claim needed. | |

---

## Failed delivery or pickup
Code: `XY-DLV-08`

| Step | Do | Customer |
|---|---|---|
| S1 | Failed attempt → customer contacts the local courier. | [Failed Delivery – Contact Courier](../../toolkit/templates/delivery.md#ab--delivery--failed-delivery--contact-courier) |
| S2 | Waiting at a pickup point. | [Available for Pickup](../../toolkit/templates/delivery.md#ab--delivery--available-for-pickup) |
| S3 | Not collected and returning → [XY-DLV-06](#returned-to-sender). | |

**Customs duties charged to the customer:** XinYou refunds them. Ask for the receipt → supplier ticket with the receipt → refund the duty once XinYou confirms (CS Order Request). [XY Customs Duty – Receipt Needed](../../toolkit/templates/delivery.md#xy--delivery--customs-duty--receipt-needed) → [Refund Processed](../../toolkit/templates/delivery.md#ab--delivery--refund-processed).

---

## Internal note
```
CA Customer? Yes/No
Concern/s: Delivery – [WISMO / no movement / lost / RTS / DNR]
Action Taken / Path: XY-DLV-0N S#
Checked: SPY, TRK (17Track + local carrier), [brand]-XY
Slack/Reign Link: [supplier thread] [CS Order Request]
Status: [monitoring / waiting on XinYou / reship sent / refunded]
```

