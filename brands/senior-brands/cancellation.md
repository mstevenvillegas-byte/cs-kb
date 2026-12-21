# Senior brands: Cancellation (`XY-CXL`)

> **Start here**
> 1. Open the order in Shopify (`SPY`) and check tracking (`TRK`, 17Track).
> 2. Check Gorgias for an open ticket on the same order. Continue there.
> 3. Pick the path:
>
> | What you see | Path |
> |---|---|
> | Unfulfilled | [XY-CXL-01](#cancel-not-shipped) |
> | Fulfilled, "Info Received" / no carrier scan | [XY-CXL-02](#cancel-info-received) |
> | Tracking moving | [XY-CXL-03](#cancel-shipped) |
> | Wants to cancel because the order is late | [XY-CXL-04](#cancel-because-of-a-delay) |
> | Address can't be served (P.O. Box, area not covered) | [XY-CXL-05](#destination-not-serviceable) |
>
> Removing some items only is a quantity change: [Change order](change-order.md#fewer-items-not-shipped).

## Rules on every path

| Rule | What to do |
|---|---|
| Stop the order first | Put it on hold in Shopify **and** send a stop-shipment supplier ticket at once, before the offers. A Shopify hold alone does not stop XinYou. |
| No reason given | Send **Ask for Reason** first. |
| Offer ladder | **Not shipped:** 25% → 35% → cancel. Duplicate order: one 35% offer only. **Shipped, in transit:** 25% → 35% → 40% if asked → 50% final (no approval) → refuse or return. |
| High risk (by level) | **Level 1** frustration, "scam", wants a manager → keep handling, offers as normal. **Level 2** social-media review threat or a vague "I'll post this online" → ask in #cs-general. **Level 3** bank dispute or chargeback (threatened or filed), BBB, regulator, lawyer, false-ad report → full refund, no offers, no approval; request type **ESC/HR**. See [Escalation](../../toolkit/templates/escalation.md). |
| Asks for more than the current offer | **40% Counter-Offer**. Above 40%: Agent Form in #cs-general. |
| Retention not appropriate (RNA) | Medical reason, gift recipient unavailable, frustration after the first offer. No (more) offers. |
| California | One 35% offer, then honor. Requests go to #cs-ca-orders. |
| No reply | Snooze 1 day after every offer. One follow-up. Still no reply: **not shipped → honor the cancel**; shipped → close, offer left open. |
| Never confirm early | Tell the customer "cancelled" only after XinYou confirms. |
| Whole order cancelled (incl. advised to refuse) | Submit the VIP cancellation ([VIP playbook](../../vip-subscription/README.md)). |

---

## Cancel: not shipped
Code: `XY-CXL-01`

| Step | Do | Customer |
|---|---|---|
| S1 | Hold in Shopify, timeline comment. Supplier ticket: **stop shipment** for the order. | Ask for Reason if needed |
| S2 | Offer 25%. Snooze 1 day. | [Whole Order – Unfulfilled – 25%](../../toolkit/templates/cancellation.md#ab--cancellation--whole-order--unfulfilled--25-retention-offer) |
| S3 | Declined → offer 35%. Snooze 1 day. | [Whole Order – Unfulfilled – 35%](../../toolkit/templates/cancellation.md#ab--cancellation--whole-order--unfulfilled--35-retention-offer) |
| S4a | **Accepted:** tell XinYou in the thread to release the order, release the Shopify hold, CS Order Request (partial refund). Close. | [Retention Accepted](../../toolkit/templates/cancellation.md#ab--cancellation--retention-accepted) |
| S4b | **Declined, RNA or no reply:** ask XinYou in the thread to cancel. | [Request Sent to Fulfillment Team](../../toolkit/templates/cancellation.md#ab--cancellation--request-sent-to-fulfillment-team) |
| S5 | XinYou confirms → CS Order Request (cancel + full refund), timeline comment, VIP cancellation. Close. XinYou says it already shipped → [XY-CXL-03](#cancel-shipped). XinYou says the order isn't in their system → agree in the thread before cancelling in Shopify. | [Whole Order – Cancelled](../../toolkit/templates/cancellation.md#ab--cancellation--whole-order--cancelled) |

Add-on only: same steps with the add-on templates ([25%](../../toolkit/templates/cancellation.md#ab--cancellation--add-on--unfulfilled--25-retention-offer), [35%](../../toolkit/templates/cancellation.md#ab--cancellation--add-on--unfulfilled--35-retention-offer), [Cancelled](../../toolkit/templates/cancellation.md#ab--cancellation--add-on--cancelled)). Duplicate: [Duplicate – Unfulfilled – 35%](../../toolkit/templates/cancellation.md#ab--cancellation--duplicate--unfulfilled--35-retention-offer).

📞 **Phone:** 🔁 start on the call (hold, ticket, offers). The cancel waits for XinYou: tell the caller you'll email once it's confirmed.

---

## Cancel: Info Received
Code: `XY-CXL-02`

| Step | Do | Customer |
|---|---|---|
| S1 | Supplier ticket: **stop shipment**. Not guaranteed. | [Request Sent to Fulfillment Team](../../toolkit/templates/cancellation.md#ab--cancellation--request-sent-to-fulfillment-team) |
| S2 | XinYou stopped it → continue at [XY-CXL-01 S2](#cancel-not-shipped). | |
| S3 | Already handed to the carrier → [XY-CXL-03](#cancel-shipped). | |

---

## Cancel: shipped
Code: `XY-CXL-03`

| Step | Do | Customer |
|---|---|---|
| S1 | Offer 25%. Snooze 1 day. | [Whole Order – Shipped – 25%](../../toolkit/templates/cancellation.md#ab--cancellation--whole-order--shipped--25-retention-offer) |
| S2 | Declined → offer 35%. Snooze 1 day. | [Whole Order – Shipped – 35%](../../toolkit/templates/cancellation.md#ab--cancellation--whole-order--shipped--35-retention-offer) |
| S2b | Asks for more → 40%. Declined at 35% or 40% → **50% final**, no approval (all brands, in transit). Snooze 1 day. | [40% Counter-Offer](../../toolkit/templates/cancellation.md#ab--cancellation--40-counter-offer), [Shipped – 50% Final Offer](../../toolkit/templates/cancellation.md#ab--cancellation--shipped--50-final-offer) |
| S3 | Accepted → CS Order Request (partial refund). Close. | [Retention Accepted](../../toolkit/templates/cancellation.md#ab--cancellation--retention-accepted) |
| S4 | Declined → advise to **refuse the delivery**. Refund once tracking shows it going back. Delivered anyway → the brand's return path in [Returns & refunds](returns.md) (no item sent back; $4 per item fee). | [Shipped – Refuse Delivery or Return](../../toolkit/templates/cancellation.md#ab--cancellation--shipped--refuse-delivery-or-return) |

---

## Cancel because of a delay
Code: `XY-CXL-04`

Late = past the 13th business day after shipping. Check tracking first: no movement 10+ days or XinYou says lost → [Delivery](delivery.md#lost) instead. The offer depends on what the customer is asking for:

| The customer | Do | Customer |
|---|---|---|
| Is just following up | Set the timeline from the latest scan. Late with no new scans, or stalled after customs → supplier ticket. | [In Transit – Delayed](../../toolkit/templates/delivery.md#ab--delivery--in-transit--delayed) |
| Asks for goodwill or complains about the shipping fee | Refund the shipping fee, or $10 store credit if shipping was free. | [Delay – Shipping Fee Refund or Store Credit](../../toolkit/templates/delivery.md#ab--delivery--delay--shipping-fee-refund-or-store-credit) |
| Wants to cancel or a refund while it's moving | Can't intercept → 25% → 35% → 40% if asked → 50% final → refuse delivery; refund once tracking shows it going back (`XY-CXL-03`). | [Shipped – 25%](../../toolkit/templates/cancellation.md#ab--cancellation--whole-order--shipped--25-retention-offer) → [Shipped – 35%](../../toolkit/templates/cancellation.md#ab--cancellation--whole-order--shipped--35-retention-offer) → [Shipped – 50% Final](../../toolkit/templates/cancellation.md#ab--cancellation--shipped--50-final-offer) → [Refuse or Return](../../toolkit/templates/cancellation.md#ab--cancellation--shipped--refuse-delivery-or-return) |
| Is Level 3 high risk | Full refund, no offers, request type ESC/HR; request the refund from XinYou. | [High Risk – Full Refund](../../toolkit/templates/escalation.md#ab--escalation--high-risk--full-refund) |
| Is in California | One 35% offer → refund. | |

---

## Destination not serviceable
Code: `XY-CXL-05`

| Step | Do | Customer |
|---|---|---|
| S1 | XinYou or the carrier says it can't deliver to the address (P.O. Box / APO / FPO, area not covered). Ask for a street address first. | [Cannot Ship to PO Box / APO / FPO](../../toolkit/templates/address.md#xy--address--outbound--cannot-ship-to-po-box--apo--fpo) |
| S2 | No other address → supplier ticket to cancel → CS Order Request (cancel + full refund), VIP cancellation. | [Destination Not Serviceable](../../toolkit/templates/cancellation.md#xy--cancellation--destination-not-serviceable) |

---

## Internal note
```
CA Customer? Yes/No
Concern/s: Cancellation – [reason]
Action Taken / Path: XY-CXL-0N S#
Checked: SPY, TRK, [TH-XY / WE-XY / HT-XY / HR-XY / HI-XY / KA-XY]
Slack/Reign Link: [supplier thread] [CS Order Request]
Status: [waiting on XinYou / offer sent / cancelled]
```

