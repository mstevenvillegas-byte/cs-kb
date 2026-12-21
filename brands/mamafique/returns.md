# Mamafique: Returns & refunds (`MA-RTN`)

Damaged, wrong or missing items aren't returns: [Damaged item](damage.md) / [Wrong or missing item](wrong-missing.md). Size or style swap: [Exchanges](exchange.md).

> **Start here**
> 1. Open the order in Shopify (`SPY`). Note the **delivery date** (tracking) and which items are leggings (`MA-SH`) or Zendrop (`MA-ZD`). Check Gorgias for past exchanges or returns on these items (`GRS`).
> 2. No reason given → [Ask for Reason](../../toolkit/templates/returns.md#ab--returns--ask-for-reason) (`MA-RTN-01`).
> 3. Pick the path:
>
> | Situation | Path |
> |---|---|
> | Comfort, fit or wearability issue, within 45 days of delivery, not a sale item | [MA-RTN-02](#comfort-guarantee-return) |
> | Over 45 days, no comfort issue, sale item, already exchanged | [MA-RTN-03](#not-eligible) |
> | Miscarriage | [MA-RTN-04](#miscarriage) |
> | Refund sent but not received | [MA-RTN-05](#refund-not-received) |

## Rules on every path

| Rule | What to do |
|---|---|
| Our fault (damaged, wrong, defect) | Not a return. No offers, no fees. |
| Ladder | Educate → free exchange → 25% keep-it → (asks for more) 40% → return. Above 40%: Agent Form in #cs-general (Goodwill Approval). |
| California | One 35% offer, then honor. Requests go to #cs-ca-orders. |
| Fees | $5 for 1 item, $4 per item for 2+. Leggings return shipping is the customer's (USPS label cost deducted, or own courier). No fee on our error or miscarriage. |
| Where to submit | Returns, refunds, partial refunds and return label (RL) requests: **Returns Log in #cs-returns** (CA: #cs-ca-orders). Exchanges: #cs-ma-exchanges. |
| VIP | Submit the VIP cancellation on every return ([VIP playbook](../../vip-subscription/README.md)). |
| Chargeback threat | Early: stay calm, keep to the ladder. Several rounds in and high risk, or dispute filed → [Escalation](../../toolkit/templates/escalation.md). |
| Close | Once the return is approved, the label or address is sent, and it's logged. Octo follows up: [Returns monitoring](../../channels/returns-monitoring.md). |

---

## Comfort Guarantee return
Code: `MA-RTN-02`

| Step | Do | Customer |
|---|---|---|
| S1 | Educate with the fit tip for their reason. Snooze 1 day. | [2a. Educate by reason](../../toolkit/templates/returns.md#2a-educate-by-reason-step-1) |
| S2 | Still not right → offer a free exchange. Accepts → [MA-EXC](exchange.md). | [Comfort Guarantee – Free Exchange](../../toolkit/templates/returns.md#ma--returns--comfort-guarantee--free-exchange) |
| S3 | Declines → 25% to keep it, with return info for the items in the order. Snooze 1 day. | [2c. 25% Keep-It](../../toolkit/templates/returns.md#2c-25-keep-it-offer--return-info-step-3) (Leggings / Zendrop / Mixed) |
| S3a | Asks for more → 40%. Snooze 1 day. More than 40% → Agent Form first. | [40% Final Offer](../../toolkit/templates/returns.md#ab--returns--40-final-offer) |
| S3b | Accepts 25% or 40% → Returns Log (partial refund). VIP cancellation. Close. | [Partial Refund Processed](../../toolkit/templates/returns.md#ab--returns--partial-refund-processed) |
| S4 | Declines → return by route (below). | |

**S4: return by route**

| Items | Do | Customer |
|---|---|---|
| Leggings | Customer chooses: USPS label (Returns Log RL request; cost deducted) or own courier (give the return address). Ships within 7 days. VIP cancellation. Close once logged. Refund (minus fee and label cost) once it's on its way: tracking moving, or accepted / scanned at the facility. | [Return Label Sent](../../toolkit/templates/returns.md#ma--returns--return-label-sent) / [Own Courier](../../toolkit/templates/returns.md#ma--returns--return-address--own-courier) → [Full Refund Processed](../../toolkit/templates/returns.md#ab--returns--full-refund-processed) |
| Zendrop items | No return. Refund minus the fee via Returns Log. VIP cancellation. Close. | [Refund Processed – No Return Needed](../../toolkit/templates/returns.md#ab--returns--refund-processed--no-return-needed) |
| Mixed | Leggings back as above; Zendrop items kept, refunded minus fee now. | Both |

**After logging:** Octo checks in on Day 4 and Day 7 and closes the request on Day 9 if nobody reacts. Steps, reactions and the follow-up ticket: [Returns monitoring](../../channels/returns-monitoring.md).

📞 **Phone:** ✅ S1–S3 and Zendrop-only refunds on the call (phone agent submits the Returns Log). ↪️ label or address by email: hand off.

---

## Not eligible
Code: `MA-RTN-03`

| Reason | Customer |
|---|---|
| Over 45 days from delivery | [Not Eligible – Outside 45 Days](../../toolkit/templates/returns.md#ma--returns--not-eligible--outside-45-days) |
| No comfort issue (changed mind, no longer needed, gift) | [Not Eligible – No Comfort Issue](../../toolkit/templates/returns.md#ma--returns--not-eligible--no-comfort-issue) |
| Sale / BFCM item | [Sale Item – Final Sale + 15% Code](../../toolkit/templates/returns.md#ma--returns--sale-item--final-sale--15-code) |
| Item already exchanged once | [Previously Exchanged – Not Eligible](../../toolkit/templates/exchange.md#ma--exchange--previously-exchanged--not-eligible) |

Still insists, or a one-time exception looks right → Agent Form in #cs-general (Goodwill Approval). California → one 35% offer, then honor. High risk → [Escalation](../../toolkit/templates/escalation.md).

📞 **Phone:** ✅ explain on the call.

---

## Miscarriage
Code: `MA-RTN-04`

No offers, no fees, no questions beyond what's needed.

| Step | Do | Customer |
|---|---|---|
| S1 | Leggings: free return label (Returns Log RL, no cost deducted). Zendrop items: kept. Full refund: Zendrop now; leggings once on its way (standard refund timing). VIP cancellation. | [Miscarriage – No Fees](../../toolkit/templates/returns.md#ma--returns--miscarriage--no-fees) |

📞 **Phone:** ✅ Zendrop-only on the call. ↪️ leggings label by email.

---

## Refund not received
Code: `MA-RTN-05`

| Step | Do | Customer |
|---|---|---|
| S1 | Under 5 business days → explain bank timing. 5+ → check the refund in Shopify; open an investigation (Returns Log / CS Order Request with the refund details). Snooze 1 day. | [Refund – Not Received – Investigation Opened](../../toolkit/templates/returns.md#ab--refund--not-received--investigation-opened) |
| S2 | Didn't go through → reprocess. Close. | [Refund Reprocessed](../../toolkit/templates/returns.md#ab--refund--not-received--refund-reprocessed) |

📞 **Phone:** ✅ S1 explanation; ↪️ investigation.

---

## Internal note

```
CA Customer? No
Concern/s: Return, leggings too snug, delivered 12 days ago
Action Taken / Path: MA-RTN-02 S4 (exchange and 25% declined) → USPS label, cost deducted
Checked: SPY, TRK (delivered [date]), GRS (no past exchange)
Slack/Reign Link: [Returns Log link]
Status: Closed
```

