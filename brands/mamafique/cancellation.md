# Mamafique: Cancellation (`MA-CXL`)

> **Start here**
> 1. Open the order in Shopify (`SPY`). For each item, note its route: leggings = ShiptQuick (`MA-SH`), everything else = Zendrop (`MA-ZD`).
> 2. Check the status where the item is fulfilled, not only in Shopify: ShipHero for leggings, the Zendrop app for Zendrop items.
> 3. Pick the path:
>
> | What the customer wants | Status | Path |
> |---|---|---|
> | Cancel the whole order | Not shipped | [MA-CXL-01](#cancel-whole-order-not-shipped) |
> | Cancel the whole order | Label created, no scans yet | [MA-CXL-02](#cancel-label-created-no-scans) |
> | Cancel the whole order | Moving (carrier scans) | [MA-CXL-03](#cancel-shipped) |
> | Remove add-on item(s) only | Any | [MA-CXL-04](#remove-add-on-items) |
> | Duplicate order / ordered by mistake | Any | [MA-CXL-05](#duplicate-or-ordered-by-mistake) |

## Rules on every path

| Rule | What to do |
|---|---|
| No reason given | Send **Ask for Reason** first. |
| Offer ladder | **Not shipped:** 25% → 35% → cancel. Duplicate / mistake starts at 35%. **Shipped, in transit:** 25% → 35% → 40% if asked → 50% final (no approval) → refuse or return. |
| Asks for more than the current offer | **40% Counter-Offer**. Above 40%: Agent Form in #cs-general (Goodwill Approval). |
| Medical reason or miscarriage (RNA) | No offers. Go straight to the cancel step. |
| High risk (by level) | **Level 1** frustration, "scam", wants a manager → keep handling, offers as normal. **Level 2** social-media review threat or a vague "I'll post this online" → ask in #cs-general. **Level 3** bank dispute or chargeback (threatened or filed), BBB, regulator, lawyer, false-ad report → full refund, no offers, no approval; request type **ESC/HR**. See [Escalation](../../toolkit/templates/escalation.md). |
| California | One 35% offer, then honor. Requests go to #cs-ca-orders. |
| No reply | Snooze 1 day after every offer. One follow-up. Still no reply: **not shipped → honor the cancel**; shipped → close, offer left open. |
| Whole order cancelled (incl. advised to refuse) | Submit the VIP cancellation ([VIP playbook](../../vip-subscription/README.md)). |
| Every request | CS Order Request in #cs-order-requests (CA: #cs-ca-orders): partial refund for an accepted offer, or cancel + refund. |

---

## Cancel: whole order, not shipped
Code: `MA-CXL-01`

**Leggings (ShiptQuick)**

| Step | Do | Customer |
|---|---|---|
| S1 | Put the order on hold in **Shopify and ShipHero** right away. Add a Shopify timeline comment: why it's on hold. | Ask for Reason if needed |
| S2 | Offer 25%. Snooze 1 day. | [Whole Order – Unfulfilled – 25%](../../toolkit/templates/cancellation.md#ab--cancellation--whole-order--unfulfilled--25-retention-offer) |
| S3 | Declined → offer 35%. Snooze 1 day. | [Whole Order – Unfulfilled – 35%](../../toolkit/templates/cancellation.md#ab--cancellation--whole-order--unfulfilled--35-retention-offer) |
| S4a | **Accepted:** release the hold in Shopify and ShipHero. CS Order Request (partial refund). Close. | [Retention Accepted](../../toolkit/templates/cancellation.md#ab--cancellation--retention-accepted) |
| S4b | **Declined, RNA, high risk or no reply:** keep the hold (don't release). CS Order Request (cancel + full refund). Shopify timeline comment. VIP cancellation. Close. | [Whole Order – Cancelled](../../toolkit/templates/cancellation.md#ab--cancellation--whole-order--cancelled) |

**Zendrop items**

| Step | Do | Customer |
|---|---|---|
| S1 | Hold in Shopify, then check the order in the **Zendrop app**. Not paid → the hold synced; you handle it. **Paid in the app** → send a /ZD Ticket in #mamafique_zendrop to hold it (order #, item); a Shopify hold doesn't reach a paid order. Don't wait for the customer's answer. | Ask for Reason if needed |
| S2 | Offer 25%. Snooze 1 day. | [Whole Order – Unfulfilled – 25%](../../toolkit/templates/cancellation.md#ab--cancellation--whole-order--unfulfilled--25-retention-offer) |
| S3 | Declined → offer 35%. Snooze 1 day. | [Whole Order – Unfulfilled – 35%](../../toolkit/templates/cancellation.md#ab--cancellation--whole-order--unfulfilled--35-retention-offer) |
| S4a | **Accepted:** release the hold in Shopify and check the app. A /ZD Ticket was sent → tell Zendrop in its thread to keep the order. CS Order Request (partial refund). Close. | [Retention Accepted](../../toolkit/templates/cancellation.md#ab--cancellation--retention-accepted) |
| S4b | **Declined, RNA, high risk or no reply:** cancel. Not paid: CS Order Request (cancel + full refund), then check the Zendrop app shows it cancelled (if not, cancel it there: release the Shopify hold first, then Actions → Cancel, and post a plain message in #mamafique_zendrop for the record). Paid: wait for Zendrop's confirmation (snooze 24 hrs, follow up in the thread). Shopify timeline note, VIP cancellation. Close. | Waiting: [Request Sent to Fulfillment Team](../../toolkit/templates/cancellation.md#ab--cancellation--request-sent-to-fulfillment-team) · Confirmed: [Whole Order – Cancelled](../../toolkit/templates/cancellation.md#ab--cancellation--whole-order--cancelled) |
| S5 | Fulfilled in the app or Zendrop says it shipped → [MA-CXL-03](#cancel-shipped). | |

**Mixed order:** run both tables. One email to the customer, one CS Order Request for the total.

📞 **Phone**
- Leggings: ✅ finish on the call (hold, 25% → 35%, request).
- Zendrop: ✅ not paid in the Zendrop app → make the offers and cancel on the call, then check the app. Paid or tracking exists → ↪️ send a /ZD Ticket and [hand off](../../toolkit/phone-scripts/phone-basics.md#5-handoff-to-the-email-team).

---

## Cancel: label created, no scans
Code: `MA-CXL-02`

| Step | Do | Customer |
|---|---|---|
| S1 | Leggings: post in #mamafique_shiptquick for Rocky / Lindsey: "Order [#] has a label but no movement. Customer wants to cancel. Can we stop the shipment? Tracking: [#]". (ShipHero has no stop button.) Zendrop: tracking exists → send a /ZD Ticket in #mamafique_zendrop to check if it can still be cancelled. | [Request Sent to Fulfillment Team](../../toolkit/templates/cancellation.md#ab--cancellation--request-sent-to-fulfillment-team) and say the stop isn't guaranteed |
| S2 | While waiting, run the offers as in `MA-CXL-01` S2–S3. | 25% → 35% |
| S3 | **Stopped:** finish as `MA-CXL-01` S4a / S4b. | |
| S4 | **Not stopped / already moving:** go to [MA-CXL-03](#cancel-shipped) S3 (offers already made). | |

📞 **Phone:** ↪️ make the offers on the call, hand off, then post the stop request linking the handoff.

---

## Cancel: shipped
Code: `MA-CXL-03`

| Step | Do | Customer |
|---|---|---|
| S1 | Check tracking (`TRK`). Explain it's on its way and can't be stopped. Offer 25%. Snooze 1 day. | [Whole Order – Shipped – 25%](../../toolkit/templates/cancellation.md#ab--cancellation--whole-order--shipped--25-retention-offer) |
| S2 | Declined → offer 35%. Snooze 1 day. | [Whole Order – Shipped – 35%](../../toolkit/templates/cancellation.md#ab--cancellation--whole-order--shipped--35-retention-offer) |
| S2b | Asks for more → 40%. Declined at 35% or 40% → **50% final**, no approval (all brands, in transit). Snooze 1 day. | [40% Counter-Offer](../../toolkit/templates/cancellation.md#ab--cancellation--40-counter-offer), [Shipped – 50% Final Offer](../../toolkit/templates/cancellation.md#ab--cancellation--shipped--50-final-offer) |
| S3a | **Accepted:** CS Order Request (partial refund). Close. | [Retention Accepted](../../toolkit/templates/cancellation.md#ab--cancellation--retention-accepted) |
| S3b | **Declined:** give the two options, refuse delivery or return. VIP cancellation. Snooze 5–7 business days. | [Shipped – Refuse Delivery or Return](../../toolkit/templates/cancellation.md#ab--cancellation--shipped--refuse-delivery-or-return) |
| S4 | **Refused:** once tracking shows refused / returning to sender (leggings or Zendrop), CS Order Request (refund). Close. **Accepted the package instead:** go to [Returns](../../toolkit/templates/returns.md#2-mamafique-ma) (`MA-RTN`). | [Whole Order – Cancelled](../../toolkit/templates/cancellation.md#ab--cancellation--whole-order--cancelled) |
| — | **High risk:** full refund honoring the website, no form. **Dispute filed:** [Escalation](../../toolkit/templates/escalation.md). | [Escalation – High Risk – Full Refund](../../toolkit/templates/escalation.md) |

No reply after the follow-up: close with the offer left open.

📞 **Phone:** ✅ offers and the refuse-or-return options on the call. Request submitted by the phone agent.

---

## Remove add-on items
Code: `MA-CXL-04`

Same steps as the whole-order path for the item's status and route (`-01`, `-02` or `-03`), with these changes:
- Amounts are **per item**. Remove only the add-on(s); the rest of the order keeps going.
- Leggings, not shipped: put the hold on, ask Rocky / Lindsey in #mamafique_shiptquick to remove the item, then release the hold for the rest once they confirm.
- Zendrop: not paid → cancel that item in the Zendrop app (release the Shopify hold first, Actions → Cancel) and check it took, then post a plain message in #mamafique_zendrop; paid → send a /ZD Ticket to cancel that item only.
- Templates: [Add-on – Unfulfilled](../../toolkit/templates/cancellation.md#1b-add-on-items) · [Add-on – Shipped](../../toolkit/templates/cancellation.md#3b-add-on-items) · [Add-on – Cancelled](../../toolkit/templates/cancellation.md#ab--cancellation--add-on--cancelled).
- No VIP cancellation (the order isn't fully cancelled).

📞 **Phone:** same as the whole-order path for that status.

---

## Duplicate or ordered by mistake
Code: `MA-CXL-05`

- Confirm which order to keep (check both in Shopify).
- Start at **35%** on the order to cancel ([Duplicate – Unfulfilled – 35%](../../toolkit/templates/cancellation.md#1c-duplicate-order--ordered-by-mistake-start-at-35) / [Duplicate – Shipped – 35%](../../toolkit/templates/cancellation.md#3c-duplicate-order-start-at-35)), then follow `-01`, `-02` or `-03` for its status from the cancel step.
- VIP cancellation only if the customer has no order left.

📞 **Phone:** same as the whole-order path for that status.

---

## Internal note

```
CA Customer? No
Concern/s: Cancel request, order unfulfilled (leggings)
Action Taken / Path: MA-CXL-01 S4b (25% and 35% declined) → cancelled
Checked: SPY, MA-SH (not picked)
Slack/Reign Link: [CS Order Request link]
Status: Closed
```

## Gaps
| Code | Gap |
|---|---|

