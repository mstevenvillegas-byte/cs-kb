# Mamafique: Wrong or missing item (`MA-WRG`)

> **Start here**
> 1. Open the order in Shopify (`SPY`). Check what was really ordered (line items) and which route each item ships from.
> 2. Pick the path:
>
> | Customer says | Path |
> |---|---|
> | Got a different item, size or color | [MA-WRG-01](#wrong-item) |
> | Leggings arrived, the rest hasn't (mixed order) | [MA-WRG-02](#missing-item) → Ships Separately |
> | Something's missing from the package | [MA-WRG-02](#missing-item) |
> | Free / bundle item missing | [MA-WRG-03](#bundle-item-missing) |
> | Whole package never arrived | [Delivery – DNR](delivery.md#delivered-not-received-dnr) |

## Rules on every path

| Rule | What to do |
|---|---|
| No proof, no action | Snooze 2 days for photos. One follow-up. Nothing → note "Wrong/missing item claimed, no proof provided. No action taken." Close. |
| Our fault | No fee, no retention offers. Customer keeps the wrong item (except 2+ wrong leggings). |
| Replacement first | Refund asked → offer the replacement plus: leggings (US-based) one free item **or** SPECIAL25, customer's choice; Zendrop (China-based) SPECIAL25 only. Declined → refund. |
| Leggings | **Always log the error in #cs-sq-issues.** Replacement or refund: CS Order Request (CA: #cs-ca-orders). |
| Zendrop | **Always report it**: send a /ZD Ticket with proof in #mamafique_zendrop. Zendrop reships once confirmed. Refund: report it with a /ZD Ticket first, refund once Zendrop confirms. Customer escalates over the wait → tag Steve. |

---

## Wrong item
Code: `MA-WRG-01`

| Step | Do | Customer |
|---|---|---|
| S1 | Ask for photos of the item and its label/tag, and the packing slip. Snooze 2 days. | [Wrong Item – Request Photos](../../toolkit/templates/wrong-missing.md#ab--wrong-item--request-photos) |
| S2a | **Leggings, 1 unit:** log in #cs-sq-issues. CS Order Request (send the correct item). Customer keeps the wrong one. Close. | [Correct Item Arranged](../../toolkit/templates/wrong-missing.md#ab--wrong-item--correct-item-arranged) |
| S2b | **Leggings, 2+ units:** log in #cs-sq-issues. Free return label (RL in the Returns Log, #cs-returns). Snooze 7 days. Once the return is moving → CS Order Request (correct items). | [2+ Leggings – Return Label](../../toolkit/templates/wrong-missing.md#ma--wrong-item--2-leggings--return-label) → [Correct Item Arranged](../../toolkit/templates/wrong-missing.md#ab--wrong-item--correct-item-arranged) |
| S2c | **Zendrop:** send a /ZD Ticket with the photos. Snooze 2 days, follow up in the thread. Confirmed → Zendrop sends the correct item. Close. | [Correct Item Arranged](../../toolkit/templates/wrong-missing.md#ab--wrong-item--correct-item-arranged) |
| S3 | Wants a refund instead → replacement offer. Declined → leggings: CS Order Request (refund). Zendrop: ask Zendrop with a /ZD Ticket; refund once Zendrop confirms. | [Refund Asked – Replacement Offer](../../toolkit/templates/damage.md#ab--damaged-wrong-or-missing--refund-asked--replacement-offer) → [Refund Requested Instead](../../toolkit/templates/damage.md#ab--damaged-wrong-or-missing--refund-requested-instead) |

📞 **Phone:** ↪️ photos by email: hand off.

---

## Missing item
Code: `MA-WRG-02`

| Step | Do | Customer |
|---|---|---|
| S0 | **Mixed order, leggings came first:** the Zendrop items ship separately. Give their tracking. Close. Stuck → ask Zendrop with a /ZD Ticket; delivered → [DNR](delivery.md#delivered-not-received-dnr). | [Ships Separately](../../toolkit/templates/wrong-missing.md#ma--missing-item--ships-separately) |
| S1 | Really missing → ask for photos of the package contents and the packing slip. Snooze 2 days. | [Missing Item – Request Photos](../../toolkit/templates/wrong-missing.md#ab--missing-item--request-photos) |
| S2 | Leggings: log in #cs-sq-issues, CS Order Request (send it). Zendrop: send a /ZD Ticket, Zendrop sends it once confirmed. Close. | [Missing Item Arranged](../../toolkit/templates/wrong-missing.md#ab--missing-item--missing-item-arranged) |
| S3 | Wants a refund instead → as `MA-WRG-01` S3. | [Refund Asked – Replacement Offer](../../toolkit/templates/damage.md#ab--damaged-wrong-or-missing--refund-asked--replacement-offer) → [Refund Requested Instead](../../toolkit/templates/damage.md#ab--damaged-wrong-or-missing--refund-requested-instead) |

📞 **Phone:** ✅ S0 on the call. ↪️ S1 onward: hand off.

---

## Bundle item missing
Code: `MA-WRG-03`

| Step | Do | Customer |
|---|---|---|
| S1 | The free / bundle item is a line item → treat as `MA-WRG-02`. Not a line item (promo not applied at checkout) → send it once as a courtesy: CS Order Request. Note: "Bundle not applied at checkout. Courtesy item sent as a one-time exception." Close. | [Bundle Not Applied – One-Time Courtesy](../../toolkit/templates/wrong-missing.md#ab--missing-item--bundle-not-applied--one-time-courtesy) |

📞 **Phone:** ✅ finish on the call.

---

## Internal note

```
CA Customer? No
Concern/s: Wrong size leggings (ordered M, got S), 1 unit, photos received
Action Taken / Path: MA-WRG-01 S2a → correct size sent, customer keeps wrong item
Checked: SPY, MA-SH
Slack/Reign Link: [#cs-sq-issues post] · [CS Order Request]
Status: Closed
```

