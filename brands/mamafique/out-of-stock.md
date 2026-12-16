# Mamafique: Out of stock (`MA-OOS`)

Leggings only (ShiptQuick). A Zendrop item that can't ship: ask Zendrop with a /ZD Ticket, then [Cancellation](cancellation.md) or [Change order](change-order.md).

> **Start here**
> 1. Check the out-of-stock announcement in **#cx_team** for the item and restock date. None → ask Rocky / Lindsey in #mamafique_shiptquick. Never guess a date.
> 2. Confirm the order is held (Shopify and ShipHero).
> 3. Pick the path:
>
> | Situation | Path |
> |---|---|
> | Leggings on backorder, restock expected | [MA-OOS-01](#backorder-ladder) |
> | Item discontinued / no restock, we reach out first | [MA-OOS-02](#item-unavailable) |

## Rules on every path

| Rule | What to do |
|---|---|
| Cancel last | Work the ladder in order. Cancel only when every offer is declined. |
| Never mention Amazon | Backup stock = "we found remaining stock". |
| Backup stock | MF-AMZ form in **#cs-ma-amz**. Ships in about 3–5 days. |
| Store credit | CS Order Request (tag Neil) with the reason, e.g. "OOS – willing to wait, $10 store credit accepted". CA: #cs-ca-orders. |
| Notes | Shopify order note at every step (e.g. "OOS – customer willing to wait"). |
| Snooze | 1 day after each offer. Close once the customer picks an option and the request is in. |
| California | One offer, then honor (cancel if they still want to). |
| Medical / miscarriage / high risk | No ladder → cancel ([MA-CXL-01](cancellation.md#cancel-whole-order-not-shipped) S4b). |

---

## Backorder ladder
Code: `MA-OOS-01`

| Step | Do | Customer |
|---|---|---|
| S1 | Tell them it's on backorder with the restock date; offer to wait or swap. Snooze 1 day. | [Wait or Swap](../../toolkit/templates/out-of-stock.md#ma--oos--wait-or-swap) |
| S2A | Waits → order note. Keep the hold until restock. Close. | [Wait Confirmed](../../toolkit/templates/out-of-stock.md#ma--oos--wait-confirmed) |
| S2B | Swaps → update the item as [MA-CHG-01](change-order.md#swap-or-fewer-items-not-shipped). Close. | [Swap Confirmed](../../toolkit/templates/out-of-stock.md#ma--oos--swap-confirmed) |
| S3 | Wants to cancel → $10 store credit to wait. Accepts → store credit request + Wait Confirmed. | [$10 Store Credit](../../toolkit/templates/out-of-stock.md#ma--oos--10-store-credit) |
| S4 | Declines → backup stock offer. Accepts → MF-AMZ form. Close. | [Ships Sooner Offer](../../toolkit/templates/out-of-stock.md#ma--oos--ships-sooner-offer) → [Ships Sooner – Confirmed](../../toolkit/templates/out-of-stock.md#ma--oos--ships-sooner--confirmed) |
| S5 | Declines → $15 credit + backup stock. Accepts → store credit request + MF-AMZ form. Close. | [$15 Credit + Ships Sooner](../../toolkit/templates/out-of-stock.md#ma--oos--15-credit--ships-sooner) |
| S6 | Declines → cancel as [MA-CXL-01](cancellation.md#cancel-whole-order-not-shipped) S4b (no further retention offers). | [Whole Order – Cancelled](../../toolkit/templates/cancellation.md#ab--cancellation--whole-order--cancelled) |

Mixed order: only the OOS leggings are held. Zendrop items keep going unless the customer cancels everything.

---

## Item unavailable
Code: `MA-OOS-02`

| Step | Do | Customer |
|---|---|---|
| S1 | Reach out: the item is no longer available; ask them to choose another. Snooze 1 day. One follow-up. | [Item Unavailable – Choose Another](../../toolkit/templates/out-of-stock.md#ma--oos--item-unavailable--choose-another) |
| S2 | Picks another → as [MA-CHG-01](change-order.md#swap-or-fewer-items-not-shipped). | [Swap Confirmed](../../toolkit/templates/out-of-stock.md#ma--oos--swap-confirmed) |
| S3 | No reply after the follow-up, or wants to cancel → cancel the item (not shipped → honor the cancel). | [Add-on – Cancelled](../../toolkit/templates/cancellation.md#ab--cancellation--add-on--cancelled) / [Whole Order – Cancelled](../../toolkit/templates/cancellation.md#ab--cancellation--whole-order--cancelled) |

📞 **Phone:** ✅ finish on the call.

---

## Internal note

```
CA Customer? No
Concern/s: OOS leggings (backorder), wanted to cancel
Action Taken / Path: MA-OOS-01 S4 ($10 credit declined) → backup stock accepted
Checked: SPY, MA-SH (on hold), #cx_team restock [date]
Slack/Reign Link: [MF-AMZ link]
Status: Closed
```

