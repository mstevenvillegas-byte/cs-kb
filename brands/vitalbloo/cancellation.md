# VitalBloo: Cancellation (`VB-CXL`)

> **Start here**
> 1. Open the order in Shopify (`SPY`), then find it in Deposco (`VB-LF`) and note the stage.
> 2. Check Gorgias for an open ticket on the same order. Continue there.
> 3. Pick the path:
>
> | Stage | Path |
> |---|---|
> | Unfulfilled, or Deposco **CO – Review / Sourced** | [VB-CXL-01](#cancel-not-shipped) |
> | Deposco **SO – New / Released** | [VB-CXL-02](#cancel-so-new-or-released) |
> | **SO – Complete** (shipped) | [VB-CXL-03](#cancel-shipped) |
> | Duplicate order | [VB-CXL-04](#duplicate-order) |
>
> Removing some bags only (whole order stays) is a quantity change: [Change order](change-order.md#fewer-bags-not-shipped).

## Rules on every path

| Rule | What to do |
|---|---|
| No reason given | Send **Ask for Reason** first. |
| Offer ladder | **Not shipped:** 25% → 35% → cancel. Duplicate order: one 35% offer only. **Shipped, in transit:** 25% → 35% → 40% if asked → 50% final (no approval) → refuse or return. |
| Asks for more than the current offer | **40% Counter-Offer**. Above 40%: Agent Form in #cs-general. |
| Retention not appropriate (RNA) | Medical reason, gift recipient unavailable, frustration after the first offer. No (more) offers: go straight to the cancel step. |
| High risk (by level) | **Level 1** frustration, "scam", wants a manager → keep handling, offers as normal. **Level 2** social-media review threat or a vague "I'll post this online" → ask in #cs-general. **Level 3** bank dispute or chargeback (threatened or filed), BBB, regulator, lawyer, false-ad report → full refund, no offers, no approval; request type **ESC/HR**. See [Escalation](../../toolkit/templates/escalation.md). |
| California | One 35% offer, then honor. Requests go to #cs-ca-orders. |
| No reply | Snooze 1 day after every offer. One follow-up. Still no reply: **not shipped → honor the cancel**; shipped → close, offer left open. |
| Whole order cancelled (incl. advised to refuse) | Submit the VIP cancellation ([VIP playbook](../../vip-subscription/README.md)). |
| Every request | CS Order Request in #cs-order-requests (CA: #cs-ca-orders). |

---

## Cancel: not shipped
Code: `VB-CXL-01`

| Step | Do | Customer |
|---|---|---|
| S1 | **Not in Deposco yet:** put the order on hold in Shopify, timeline comment. **In Deposco (CO – Review / Sourced):** cancel the order in Deposco **now**, before the offers, so it can't be released. | Ask for Reason if needed |
| S2 | Offer 25%. Snooze 1 day. | [Whole Order – Unfulfilled – 25%](../../toolkit/templates/cancellation.md#ab--cancellation--whole-order--unfulfilled--25-retention-offer) |
| S3 | Declined → offer 35%. Snooze 1 day. | [Whole Order – Unfulfilled – 35%](../../toolkit/templates/cancellation.md#ab--cancellation--whole-order--unfulfilled--35-retention-offer) |
| S4a | **Accepted:** Shopify hold only → release the hold, CS Order Request (partial refund). Cancelled in Deposco → CS Order Request to **reprocess** the order with the partial refund. Close. | [Retention Accepted](../../toolkit/templates/cancellation.md#ab--cancellation--retention-accepted) |
| S4b | **Declined, RNA or no reply:** CS Order Request (cancel + full refund). Shopify timeline comment. VIP cancellation. Close. | [Whole Order – Cancelled](../../toolkit/templates/cancellation.md#ab--cancellation--whole-order--cancelled) |

📞 **Phone:** ✅ finish on the call (hold or Deposco cancel, 25% → 35%, request).

---

## Cancel: SO New or Released
Code: `VB-CXL-02`

| Step | Do | Customer |
|---|---|---|
| S1 | LF Ticket Form in #cs-vb-lf: **stop** the order. Don't ask LF to cancel yet. RNA or escalation → ask to stop **and** cancel at once. | [SO New / Released – Stop Request Sent](../../toolkit/templates/cancellation.md#vb--cancellation--so-new--released--stop-request-sent) |
| S2 | While LF answers, run the offers as in `VB-CXL-01` S2–S3. | 25% → 35% |
| S3 | **Stopped + accepted:** ask LF in the same ticket to release it. CS Order Request (partial refund). Close. | [Retention Accepted](../../toolkit/templates/cancellation.md#ab--cancellation--retention-accepted) |
| S4 | **Stopped + declined or no reply:** ask LF to cancel. Once confirmed, finish as `VB-CXL-01` S4b. | [Whole Order – Cancelled](../../toolkit/templates/cancellation.md#ab--cancellation--whole-order--cancelled) |
| S5 | **Not stopped (shipped):** go to [VB-CXL-03](#cancel-shipped) from the step after the last offer made. | |

📞 **Phone:** ↪️ make the offers on the call, [hand off](../../toolkit/phone-scripts/phone-basics.md#5-handoff-to-the-email-team), then submit the LF Ticket Form linking the handoff.

---

## Cancel: shipped
Code: `VB-CXL-03`

| Step | Do | Customer |
|---|---|---|
| S1 | Check tracking (`TRK`). Explain it can't be stopped. Offer 25%. Snooze 1 day. | [Whole Order – Shipped – 25%](../../toolkit/templates/cancellation.md#ab--cancellation--whole-order--shipped--25-retention-offer) |
| S2 | Declined → offer 35%. Snooze 1 day. | [Whole Order – Shipped – 35%](../../toolkit/templates/cancellation.md#ab--cancellation--whole-order--shipped--35-retention-offer) |
| S2b | Asks for more → 40%. Declined at 35% or 40% → **50% final**, no approval (all brands, in transit). Snooze 1 day. | [40% Counter-Offer](../../toolkit/templates/cancellation.md#ab--cancellation--40-counter-offer), [Shipped – 50% Final Offer](../../toolkit/templates/cancellation.md#ab--cancellation--shipped--50-final-offer) |
| S3a | **Accepted:** CS Order Request (partial refund). Close. | [Retention Accepted](../../toolkit/templates/cancellation.md#ab--cancellation--retention-accepted) |
| S3b | **Declined:** give the two options, refuse delivery or return. VIP cancellation. Snooze 5–7 business days. | [Shipped – Refuse Delivery or Return](../../toolkit/templates/cancellation.md#ab--cancellation--shipped--refuse-delivery-or-return) |
| S4 | **Refused:** once tracking shows it returning to sender, CS Order Request (refund). Close. **Kept the package:** go to [Returns](returns.md) (`VB-RTN`). | [Whole Order – Cancelled](../../toolkit/templates/cancellation.md#ab--cancellation--whole-order--cancelled) |

📞 **Phone:** ✅ offers and the refuse-or-return options on the call.

---

## Duplicate order
Code: `VB-CXL-04`

- Confirm which order to keep (check both in Shopify and Deposco).
- One **35%** offer on the order to cancel ([Duplicate – Unfulfilled – 35%](../../toolkit/templates/cancellation.md#ab--cancellation--duplicate--unfulfilled--35-retention-offer) / [Duplicate – Shipped – 35%](../../toolkit/templates/cancellation.md#ab--cancellation--duplicate--shipped--35-retention-offer)). Declined → follow `-01`, `-02` or `-03` for its stage from the cancel step.
- VIP cancellation only if the customer has no order left.

---

## Internal note

```
CA Customer? No
Concern/s: Cancel whole order, CO – Review / Sourced
Action Taken / Path: VB-CXL-01 S4b (25% and 35% declined) → cancelled
Checked: SPY, VB-LF (CO – Review / Sourced, cancelled in Deposco)
Slack/Reign Link: [#cs-order-requests thread]
Status: Closed
```

