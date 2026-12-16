# Mamafique: Change order (`MA-CHG`)

Size, color or item swaps and quantity changes. **Removing an add-on they didn't mean to buy = cancellation** ([MA-CXL-04](cancellation.md#remove-add-on-items)). **Shipping address:** [address.md](address.md).

> **Start here**
> 1. Open the order in Shopify (`SPY`). Leggings = ShiptQuick (`MA-SH`), everything else = Zendrop (`MA-ZD`).
> 2. Check the status in ShipHero / the Zendrop app.
> 3. Not clear what they want? Send [Ask for Details](../../toolkit/templates/change-order.md#ab--change-order--ask-for-details) first.
>
> | What the customer wants | Status | Path |
> |---|---|---|
> | Swap size / color / item, or fewer items | Not shipped | [MA-CHG-01](#swap-or-fewer-items-not-shipped) |
> | Add items | Not shipped | [MA-CHG-02](#add-items) |
> | Any change | Shipped (or the stop failed) | [MA-CHG-03](#shipped) |

## Rules on every path

| Rule | What to do |
|---|---|
| Hold | Hold the order while the change is made (leggings: hold in Shopify, then check ShipHero's **History** shows it; ShipHero then reads "Shipped", which is the hold, not a shipment). Zendrop: a Shopify hold does **not** stop Zendrop, so hold in Shopify **and** send a /ZD Ticket in #mamafique_zendrop. |
| Confirm | Tell the customer it's done only after the change is confirmed. |
| Fewer items | Refund the difference. No fee, no retention offers (it's a change, not a cancel). |
| More items or a pricier item | Invoice for the difference via CS Order Request. The extra ships as a separate order. |
| New size / color out of stock | [Out of stock](../../toolkit/templates/out-of-stock.md) (`MA-OOS`). |
| California | Requests go to #cs-ca-orders. |
| Timeline | Shopify timeline comment for every change: what changed and why. |

---

## Swap or fewer items, not shipped
Code: `MA-CHG-01`

**Leggings (ShiptQuick)**

| Step | Do | Customer |
|---|---|---|
| S1 | Confirm the exact item, new size / color / quantity. Hold in Shopify and ShipHero. | [Ask for Details](../../toolkit/templates/change-order.md#ab--change-order--ask-for-details) if needed |
| S2 | Update the item in Shopify and edit size / quantity in ShipHero yourself. Ask Rocky / Lindsey in #mamafique_shiptquick only if a label already exists. | Waiting on ShiptQuick: [Request Sent to Fulfillment Team](../../toolkit/templates/change-order.md#ab--change-order--request-sent-to-fulfillment-team) |
| S3 | Fewer items or cheaper item → CS Order Request (partial refund of the difference). | |
| S4 | Release the hold. Timeline comment. Close. | [Unfulfilled – Order Updated](../../toolkit/templates/change-order.md#ab--change-order--unfulfilled--order-updated) |
| S5 | ShiptQuick says it already shipped → [MA-CHG-03](#shipped). | |

**Zendrop items**

| Step | Do | Customer |
|---|---|---|
| S1 | Confirm the details. Hold in Shopify, then check the order in the **Zendrop app**. | [Ask for Details](../../toolkit/templates/change-order.md#ab--change-order--ask-for-details) if needed |
| S2 | **Not paid and not fulfilled in the app:** make the change yourself in the Zendrop app (variant / SKU, quantity, remove an item) and in Shopify; check it took in the app. Then post a plain message in #mamafique_zendrop (order #, what you changed) so Zendrop has it on record. **Paid in the app:** send a /ZD Ticket in #mamafique_zendrop (order #, item, from → to); snooze 24 hrs, follow up in the thread. | Waiting on Zendrop: [Request Sent to Fulfillment Team](../../toolkit/templates/change-order.md#ab--change-order--request-sent-to-fulfillment-team) |
| S3 | Done (by you or Zendrop). Fewer items or cheaper item → CS Order Request (partial refund). Timeline comment. Close. | [Unfulfilled – Order Updated](../../toolkit/templates/change-order.md#ab--change-order--unfulfilled--order-updated) |
| S4 | Fulfilled in the app or Zendrop says it shipped → [MA-CHG-03](#shipped). | |

📞 **Phone**
- Leggings: ✅ finish on the call once Shopify and ShipHero are updated. ↪️ if ShiptQuick has to make it.
- Zendrop: ✅ finish on the call when the order isn't paid in the Zendrop app. Paid → ↪️ send a /ZD Ticket and [hand off](../../toolkit/phone-scripts/phone-basics.md#5-handoff-to-the-email-team).

---

## Add items
Code: `MA-CHG-02`

| Step | Do | Customer |
|---|---|---|
| S1 | Confirm the items, sizes and quantity, and the price. The current order is **not** held; it keeps going. | |
| S2 | CS Order Request in #cs-order-requests for a new order + invoice for the extra items. Snooze until paid. | [Adding Items – Invoice Sent](../../toolkit/templates/change-order.md#ab--change-order--adding-items--invoice-sent) |
| S3 | Paid → the extra items ship as a separate order. Close. Not paid after one follow-up → close. | |

📞 **Phone:** ✅ the phone agent submits the CS Order Request and tells the customer to watch for the invoice email.

---

## Shipped
Code: `MA-CHG-03`

| Step | Do | Customer |
|---|---|---|
| S1 | Explain it can't be changed now. Give tracking (`TRK`). Close. | [Shipped – Can't Change](../../toolkit/templates/change-order.md#ab--change-order--shipped--cant-change) |
| S2 | Wrong size / color once delivered → [Exchanges](../../toolkit/templates/exchange.md) (`MA-EXC`). Wants more → new order on the site. Doesn't want it at all → [MA-CXL-03](cancellation.md#cancel-shipped). | |

📞 **Phone:** ✅ finish on the call.

---

## Internal note

```
CA Customer? No
Concern/s: Size change M → L, leggings, unfulfilled
Action Taken / Path: MA-CHG-01 S4 → updated
Checked: SPY, MA-SH (not picked)
Slack/Reign Link: —
Status: Closed
```

