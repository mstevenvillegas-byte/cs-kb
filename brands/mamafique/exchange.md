# Mamafique: Exchanges (`MA-EXC`)

Not delivered yet → [Change order](change-order.md). Damaged or wrong item → [Damaged item](damage.md) / [Wrong or missing item](wrong-missing.md).

> **Start here**
> 1. Open the order in Shopify (`SPY`). Check the delivery date (`TRK`) and Gorgias for a past exchange on the same item (`GRS`).
> 2. Check eligibility:
>
> | Check | Fails → |
> |---|---|
> | Within 45 days of delivery | [Returns – Not Eligible](returns.md#not-eligible) |
> | Comfort or fit issue | [Returns – Not Eligible](returns.md#not-eligible) |
> | Not a sale / BFCM item (one-time exception OK if they insist) | [Returns – Not Eligible](returns.md#not-eligible) |
> | Not exchanged before (one exchange per item) | [Previously Exchanged](../../toolkit/templates/exchange.md#ma--exchange--previously-exchanged--not-eligible) |

## Rules on every path

| Rule | What to do |
|---|---|
| Always free | No fee, no shipping, no price difference, any item in the collection. Never invoice. |
| Same quantity | Wants more → new order + invoice ([MA-CHG-02](change-order.md#add-items)). |
| Final sale after | The new item can't be exchanged, returned or refunded. |
| New item out of stock | [Out of stock](../../toolkit/templates/out-of-stock.md) (`MA-OOS`). |
| Submit | CS Exchange Request in **#cs-ma-exchanges**. Log in the Returns Log. California: #cs-ca-orders. |

---

## Ask and check
Code: `MA-EXC-01`

| Step | Do | Customer |
|---|---|---|
| S1 | Ask the reason and the new item, size and color. Educate first if a fit tip could solve it ([Returns 2a](../../toolkit/templates/returns.md#2a-educate-by-reason-step-1)). Snooze 2 days. | [Ask Reason + Item Details](../../toolkit/templates/exchange.md#ma--exchange--ask-reason--item-details) |

---

## Approve
Code: `MA-EXC-02`

| Step | What's being sent back | Do | Customer |
|---|---|---|---|
| S1 | Any Zendrop item, or 1 leggings unit | Customer keeps the original. Go to `MA-EXC-03`. | [Approved – Keep Original](../../toolkit/templates/exchange.md#ma--exchange--approved--keep-original) |
| S2 | 2+ leggings units | Free return label (Returns Log RL request, no cost). Close once logged; Octo follows up ([Returns monitoring](../../channels/returns-monitoring.md)). Once it's on its way (moving, or accepted / scanned at the facility) → `MA-EXC-03`. | [Approved – Return First](../../toolkit/templates/exchange.md#ma--exchange--approved--return-first) |

---

## Place the exchange
Code: `MA-EXC-03`

| Step | Do | Customer |
|---|---|---|
| S1 | Submit the CS Exchange Request in #cs-ma-exchanges. Log it. Shopify timeline comment. Close. | [Order Placed](../../toolkit/templates/exchange.md#ma--exchange--order-placed) |

📞 **Phone:** ✅ Keep-original exchanges finish on the call (phone agent submits the CS Exchange Request). ↪️ Return-first (label by email): hand off.

---

## Internal note

```
CA Customer? No
Concern/s: Exchange, leggings M → L, 1 unit
Action Taken / Path: MA-EXC-02 S1 → MA-EXC-03 (keeps original)
Checked: SPY, TRK (delivered [date]), GRS (no past exchange)
Slack/Reign Link: [#cs-ma-exchanges link]
Status: Closed
```

