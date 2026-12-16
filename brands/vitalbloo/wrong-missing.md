# VitalBloo: Missing or wrong item (`VB-WRG`)

> **Start here**
> 1. Open the order in Shopify (`SPY`): quantity ordered, amount paid, and whether the **Buy 2 Get 1 bundle** was selected at checkout.
> 2. Pick the path:
>
> | What happened | Path |
> |---|---|
> | Something other than VitalBloo arrived | [VB-WRG-01](#wrong-item) |
> | Fewer bags than the order shows | [VB-WRG-02](#missing-bags) |
> | Expected a free B2G1 bag, bundle wasn't selected | [VB-WRG-03](#buy-2-get-1-item-expected) |
> | Received matches the order, no B2G1 concern | Explain it matches. Close. |

## Rules on every path

| Rule | What to do |
|---|---|
| Our error | Short shipment is a fulfillment error: reship free, we cover every fee. No offers. |
| Requests | CS Order Request in #cs-order-requests with the photos and the right issue type (CA: #cs-ca-orders). |
| Always report packing errors | Wrong or missing bags → also **LF Ticket Form** in #cs-vb-lf, so Launch Fulfillment fixes the cause. |
| Refund asked instead | Reship + the customer's choice of one free bag **or** SPECIAL25. Declined → refund the affected bags. |
| No reply | One follow-up after the photo request, then close. |

---

## Wrong item
Code: `VB-WRG-01`

The Notion VB playbook has no wrong-item section (one product). All-brand path: ask for photos → CS Order Request for the correct bags + LF Ticket Form → close.

| Step | Do | Customer |
|---|---|---|
| S1 | Ask for photos of what arrived and the packing slip. | [Wrong Item – Request Photos](../../toolkit/templates/wrong-missing.md#ab--wrong-item--request-photos) |
| S2 | CS Order Request (correct bags) + LF Ticket Form in #cs-vb-lf. Close. | [Correct Item Arranged](../../toolkit/templates/wrong-missing.md#ab--wrong-item--correct-item-arranged) |

---

## Missing bags
Code: `VB-WRG-02`

| Step | Do | Customer |
|---|---|---|
| S1 | Ask for photos or video of what arrived, the packing label and the outer packaging. | [Missing Item – Request Photos](../../toolkit/templates/wrong-missing.md#ab--missing-item--request-photos) |
| S2 | Proof matches → CS Order Request (ship the missing bags, no charge) with the photos + LF Ticket Form in #cs-vb-lf. Close. | [Missing Item Arranged](../../toolkit/templates/wrong-missing.md#ab--missing-item--missing-item-arranged) |
| S3 | Can't send proof → one-time courtesy shipment, same request. Close. | [Missing Item Arranged](../../toolkit/templates/wrong-missing.md#ab--missing-item--missing-item-arranged) |

---

## Buy 2 Get 1 item expected
Code: `VB-WRG-03`

| Step | Do | Customer |
|---|---|---|
| S1 | Check Gorgias for an earlier B2G1 concern (`GRS`). First time → explain the bundle must be selected; CS Order Request for one courtesy bag. That order is then no longer eligible for return. Close. | [Bundle Not Applied – One-Time Courtesy](../../toolkit/templates/wrong-missing.md#ab--missing-item--bundle-not-applied--one-time-courtesy) |
| S2 | Courtesy given before, or signs of abuse → Agent Form in #cs-general. | |

Not shipped yet → [Change order: Buy 2 Get 1](change-order.md#buy-2-get-1-not-selected) (`VB-CHG-05`).

---

## Internal note

```
CA Customer? No
Concern/s: Ordered 3 bags, received 2, photos sent
Action Taken / Path: VB-WRG-02 S2 → missing bag shipment submitted
Checked: SPY
Slack/Reign Link: [#cs-order-requests thread]
Status: Closed
```

