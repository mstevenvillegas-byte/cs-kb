# Mamafique: Damaged item (`MA-DMG`)

Wrong or missing items: [Wrong or missing item](wrong-missing.md). Fit or comfort: [Returns & refunds](returns.md).

> **Start here**
> 1. Open the order in Shopify (`SPY`). Which item is damaged: leggings (`MA-SH`) or Zendrop (`MA-ZD`)?
> 2. Pick the path:
>
> | Customer says | Path |
> |---|---|
> | Bag or box arrived crushed or torn | [MA-DMG-01](#damaged-on-arrival) |
> | Item arrived torn, stained, broken | [MA-DMG-02](#damaged-on-arrival) |
> | Hole or loose seam **after wearing** | [MA-DMG-04](#wear-and-tear) |

## Rules on every path

| Rule | What to do |
|---|---|
| No proof, no action | Snooze 2 days for photos. One follow-up. Nothing → note "Damage claimed, no proof provided. No action taken." Close. |
| Our fault | No fee, no retention offers. Customer **keeps** the item. |
| Replacement first | Refund asked → offer the replacement plus: leggings (US-based) one free item **or** SPECIAL25, customer's choice; Zendrop (China-based) SPECIAL25 only. Declined → refund. |
| Leggings | Replacement or refund via CS Order Request, right away (CA: #cs-ca-orders). |
| Zendrop | Send a /ZD Ticket with proof in #mamafique_zendrop. Zendrop reships once confirmed. Refund: report it with a /ZD Ticket first, refund once Zendrop confirms. Customer escalates over the wait → tag Steve. |
| Replacement out of stock | [Out of stock](../../toolkit/templates/out-of-stock.md) (`MA-OOS`). |

---

## Damaged on arrival
Codes: `MA-DMG-01` (packaging) · `MA-DMG-02` (product)

| Step | Do | Customer |
|---|---|---|
| S1 | Ask for photos of the item, packaging and shipping label. Snooze 2 days. | [Damaged Packaging – Request Photos](../../toolkit/templates/damage.md#ab--damaged--packaging--request-photos) / [Damaged Product – Request Photos](../../toolkit/templates/damage.md#ab--damaged--product--request-photos) |
| S2 | Leggings: CS Order Request (replacement). Close. Zendrop: send a /ZD Ticket with the photos, snooze 2 days, follow up in the thread. | Leggings: [Replacement Arranged](../../toolkit/templates/damage.md#ab--damaged--replacement-arranged) · Zendrop: [Replacement Request Submitted](../../toolkit/templates/damage.md#ab--damaged--replacement-request-submitted) |
| S3 | Zendrop confirms → close. | [Replacement Arranged](../../toolkit/templates/damage.md#ab--damaged--replacement-arranged) |
| S4 | Wants a refund instead → replacement offer. Declined → leggings: CS Order Request (refund). Zendrop: ask Zendrop with a /ZD Ticket; refund once Zendrop confirms. | [Refund Asked – Replacement Offer](../../toolkit/templates/damage.md#ab--damaged-wrong-or-missing--refund-asked--replacement-offer) → [Refund Requested Instead](../../toolkit/templates/damage.md#ab--damaged-wrong-or-missing--refund-requested-instead) |

Packaging damaged but the item is fine → apologize, no replacement or refund. Close. [Packaging Only – Item Fine](../../toolkit/templates/damage.md#ab--damaged--packaging-only--item-fine)

📞 **Phone:** ↪️ photos come by email: hand off ("reply to our email with photos").

---

## Wear and tear
Code: `MA-DMG-04`

Covered **within 45 days of delivery**. After 45 days: not covered; the 15% stitching courtesy only if Steve approves.

| Step | Do | Customer |
|---|---|---|
| S1 | Ask for photos. Snooze 2 days. | [Damaged Product – Request Photos](../../toolkit/templates/damage.md#ab--damaged--product--request-photos) |
| S2a | **Minor** (small hole, loose seam after a few wears) → 15% on that item "for stitching". Snooze 1 day. Accepts → CS Order Request (partial refund). Close. | [Wear and Tear – 15% for Stitching](../../toolkit/templates/damage.md#ma--damaged--wear-and-tear--15-for-stitching) |
| S2b | Declines → replacement as `MA-DMG-02` S2. Asks for money instead → 25% on that item. | [Replacement Arranged](../../toolkit/templates/damage.md#ab--damaged--replacement-arranged) |
| S2c | **Clear defect** (big tear, structural fault) → replacement straight away as `MA-DMG-02` S2. | [Clear Defect – Replacement](../../toolkit/templates/damage.md#ma--damaged--clear-defect--replacement) |

📞 **Phone:** ↪️ photos by email: hand off.

---

## Internal note

```
CA Customer? No
Concern/s: Damaged on arrival, leggings, photos received
Action Taken / Path: MA-DMG-02 S2 → replacement
Checked: SPY, MA-SH
Slack/Reign Link: [CS Order Request link]
Status: Closed
```

