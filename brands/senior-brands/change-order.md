# Senior brands: Change order (`XY-CHG`)

> **Start here**
>
> | Request | Path |
> |---|---|
> | Remove items, not shipped | [XY-CHG-01](#fewer-items-not-shipped) |
> | Buy 2 Get 1 (or BOGO) missed, not shipped | [XY-CHG-02](#bogo-missed) |
> | Add items | [XY-CHG-03](#add-items) |
> | Already shipped | [XY-CHG-04](#shipped) |
> | Address change | [Address](address.md) |
> | Whole order cancel | [Cancellation](cancellation.md) |

## Rules on every path

| Rule | What to do |
|---|---|
| Stop first | Hold in Shopify **and** supplier ticket (stop shipment) before anything else. |
| Never confirm early | Confirm the change only after XinYou confirms. |
| No reply from XinYou in time | Order ships as placed. Tell the customer and move to [XY-CHG-04](#shipped). |
| California | Requests go to #cs-ca-orders. |

---

## Fewer items: not shipped
Code: `XY-CHG-01`

| Step | Do | Customer |
|---|---|---|
| S1 | Unclear request → ask what to remove. | [Ask for Details](../../toolkit/templates/change-order.md#ab--change-order--ask-for-details) |
| S2 | Hold + supplier ticket: reduce quantity to [n]. | [Request Sent to Fulfillment Team](../../toolkit/templates/change-order.md#ab--change-order--request-sent-to-fulfillment-team) |
| S3 | XinYou confirms → CS Order Request (refund the removed items), release the hold, timeline comment. Close. | [Unfulfilled – Order Updated](../../toolkit/templates/change-order.md#ab--change-order--unfulfilled--order-updated) |
| S4 | XinYou can't (already packed or shipped) → [XY-CHG-04](#shipped). | |

---

## BOGO missed
Code: `XY-CHG-02`

| Step | Do | Customer |
|---|---|---|
| S1 | First time for this customer: hold + supplier ticket to cancel → XinYou confirms → CS Order Request to cancel and **reprocess with the free item**. Repeat customer → Agent Form in #cs-general. | [Request Sent to Fulfillment Team](../../toolkit/templates/change-order.md#ab--change-order--request-sent-to-fulfillment-team) |
| S2 | Reprocessed. Close. | [Unfulfilled – Order Updated](../../toolkit/templates/change-order.md#ab--change-order--unfulfilled--order-updated) |
| S3 | Already shipped → courtesy path in [Product issue](product-issue.md#missing-item). | |

---

## Add items
Code: `XY-CHG-03`

| Step | Do | Customer |
|---|---|---|
| S1 | Suggest a separate order, or send an invoice for the extra items (CS Order Request). Don't edit the original order. | [Adding Items – Invoice Sent](../../toolkit/templates/change-order.md#ab--change-order--adding-items--invoice-sent) |

---

## Shipped
Code: `XY-CHG-04`

| Step | Do | Customer |
|---|---|---|
| S1 | Can't change. Removing items → the brand's [returns path](returns.md) (keep, $4 per item fee). | [Shipped – Can't Change](../../toolkit/templates/change-order.md#ab--change-order--shipped--cant-change) |

---

## Internal note
```
CA Customer? Yes/No
Concern/s: Change order – [what]
Action Taken / Path: XY-CHG-0N S#
Checked: SPY, TRK, [brand]-XY
Slack/Reign Link: [supplier thread] [CS Order Request]
Status: [waiting on XinYou / updated / shipped as placed]
```

