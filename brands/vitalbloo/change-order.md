# VitalBloo: Change order (`VB-CHG`)

> **Start here**
> 1. Open the order in Shopify (`SPY`) and find its stage in Deposco (`VB-LF`).
> 2. Unclear what they want → [Ask for Details](../../toolkit/templates/change-order.md#ab--change-order--ask-for-details).
> 3. Pick the path:
>
> | What the customer wants | Stage | Path |
> |---|---|---|
> | Fewer bags | Unfulfilled or CO – Review / Sourced | [VB-CHG-01](#fewer-bags-not-shipped) |
> | More bags | Any | [VB-CHG-02](#add-bags) |
> | Any change | Shipped | [VB-CHG-03](#shipped) |
> | Any change | SO – New / Released | [VB-CHG-04](#any-change-so-new-or-released) |
> | Expected Buy 2 Get 1 but didn't select the bundle | Not shipped | [VB-CHG-05](#buy-2-get-1-not-selected) |
>
> Address changes: [address.md](address.md). Cancel the whole order: [cancellation.md](cancellation.md).

Codes match every brand: `-01` fewer or swap, `-02` add, `-03` shipped. VB only: `-04` SO New / Released, `-05` Buy 2 Get 1 not selected.

## Rules on every path

| Rule | What to do |
|---|---|
| Fewer bags | No fee, no retention offers. Refund the difference. |
| More bags | Invoice; the extra ships as a separate order. |
| Deposco and Shopify | A change made only in Deposco is overwritten when the SO is created. Change both, or cancel and reprocess. |
| California | Requests go to #cs-ca-orders. |
| Every request | CS Order Request in #cs-order-requests. |

---

## Fewer bags, not shipped
Code: `VB-CHG-01`

| Step | Do | Customer |
|---|---|---|
| S1 | Confirm the new quantity. Put the order on hold in Shopify; if it's in Deposco (CO), cancel it there. | [Ask for Details](../../toolkit/templates/change-order.md#ab--change-order--ask-for-details) if needed |
| S2 | CS Order Request: cancel and **reprocess** with the new quantity, refund the difference. Close. | [Reducing Quantity – Order Reprocessed](../../toolkit/templates/change-order.md#vb--change-order--reducing-quantity--co-review--sourced--order-reprocessed) |

📞 **Phone:** ✅ finish on the call.

---

## Any change, SO New or Released
Code: `VB-CHG-04`

| Step | Do | Customer |
|---|---|---|
| S1 | LF Ticket Form in #cs-vb-lf: stop the order. | [SO New / Released – Stop Request Sent](../../toolkit/templates/change-order.md#vb--change-order--so-new--released--stop-request-sent) |
| S2 | **Stopped:** follow `VB-CHG-01` (or `-05` / `-02`) as if not shipped. | |
| S3 | **Not stopped:** go to [VB-CHG-03](#shipped). | |

📞 **Phone:** ↪️ hand off, then submit the LF Ticket Form linking the handoff.

---

## Buy 2 Get 1 not selected
Code: `VB-CHG-05`

| Step | Do | Customer |
|---|---|---|
| S1 | Check Gorgias for an earlier B2G1 concern (`GRS`). First time → CS Order Request to reprocess the order with the free bag. Close. | [Buy 2 Get 1 Not Selected – Order Reprocessed](../../toolkit/templates/change-order.md#vb--change-order--buy-2-get-1-not-selected--order-reprocessed) |
| S2 | Had a B2G1 courtesy before, or signs of abuse → Agent Form in #cs-general. Follow Steve's answer. | |

Already shipped → [Wrong or missing item: Buy 2 Get 1](wrong-missing.md#buy-2-get-1-item-expected) (`VB-WRG-03`).

---

## Add bags
Code: `VB-CHG-02`

| Step | Do | Customer |
|---|---|---|
| S1 | CS Order Request for an invoice for the added bags. The original order is not changed. Snooze 2 days. | [Adding Items – Invoice Sent](../../toolkit/templates/change-order.md#ab--change-order--adding-items--invoice-sent) |
| S2 | Paid → close. Not paid after the follow-up → close, invoice left open. | |

---

## Shipped
Code: `VB-CHG-03`

Explain it can't be changed now. Extra bags → `VB-CHG-02`. Fewer bags → [Returns](returns.md) (`VB-RTN`). Template: [Shipped – Can't Change](../../toolkit/templates/change-order.md#ab--change-order--shipped--cant-change).

---

## Internal note

```
CA Customer? No
Concern/s: Reduce 3 bags to 2, CO – Review / Sourced
Action Taken / Path: VB-CHG-01 S2 → reprocessed
Checked: SPY, VB-LF (cancelled in Deposco)
Slack/Reign Link: [#cs-order-requests thread]
Status: Closed
```

