# Senior brands: Damaged, wrong or missing item (`XY-DMG`, `XY-WRG`)

> **Start here**
>
> | Customer says | Path |
> |---|---|
> | Damaged packaging or product, defective, broken bracelet | [XY-DMG-01](#damaged-or-defective) |
> | Supplement expired, near expiry, looks or tastes wrong | [XY-DMG-02](#supplement-quality-or-expiry) |
> | Wrong item | [XY-WRG-01](#wrong-item) |
> | Item missing (incl. pouch / cloth on Buy 2 Get 1) | [XY-WRG-02](#missing-item) |

## Rules on every path

| Rule | What to do |
|---|---|
| Evidence | Photos of the item **and** the package label. Supplements: the lot number too. |
| Replacement first | XinYou reships at its cost. Refund only if the customer asks. |
| Refund timing | **Supplier first:** submit the refund to XinYou; refund the customer once XinYou confirms. Customer escalates over the wait → tag Steve, who decides on an early refund. Agent or @processor monitors until XinYou refunds. |
| Refund asked instead of a replacement | Replacement + **SPECIAL25** first (China-based: no free item); declined → refund. |
| TrueHealthic and Wellvi damage | Photos accepted within **30 days of delivery**; the sites' 48-hour rule isn't enforced, since the supplier is told anyway. Over 30 days → returns paths. |
| No fee, nothing back | Our or XinYou's fault: no $4 fee and nothing sent back. |
| California | Reship or refund, the customer's choice. Requests go to #cs-ca-orders. |

---

## Damaged or defective
Code: `XY-DMG-01`

| Step | Do | Customer |
|---|---|---|
| S1 | Ask for photos. | [Packaging – Request Photos](../../toolkit/templates/damage.md#ab--damaged--packaging--request-photos) or [Product – Request Photos](../../toolkit/templates/damage.md#ab--damaged--product--request-photos) |
| S2 | Photos in → supplier ticket (replacement) with the photos. Snooze 2 days. | [Replacement Request Submitted](../../toolkit/templates/damage.md#ab--damaged--replacement-request-submitted) |
| S3 | XinYou confirms → CS Order Request (reship). Add tracking after the first scan. Close. | [Replacement Arranged](../../toolkit/templates/damage.md#ab--damaged--replacement-arranged) |
| S4 | Wants a refund instead → replacement + SPECIAL25. Declined → refund request to XinYou, refund once XinYou confirms. | [Refund Asked – Replacement Offer](../../toolkit/templates/damage.md#ab--damaged-wrong-or-missing--refund-asked--replacement-offer) → [Refund Requested Instead](../../toolkit/templates/damage.md#ab--damaged-wrong-or-missing--refund-requested-instead) |

**Damaged packaging only, product fine:** apologize and close, no replacement. [Packaging Only – Item Fine](../../toolkit/templates/damage.md#ab--damaged--packaging-only--item-fine)

---

## Supplement quality or expiry
Code: `XY-DMG-02` (TH, Wellvi)

| Step | Do | Customer |
|---|---|---|
| S1 | Ask for photos incl. the lot number and expiry date. Tell them to stop using it. | [Expired or Near Expiry – Request Photos](../../toolkit/templates/damage.md#ab--damaged--expired-or-near-expiry--request-photos) or [Quality – Request Information](../../toolkit/templates/product.md#ab--quality--request-information) |
| S2 | Supplier ticket with the lot photo (quality review). Then as [XY-DMG-01 S2–S4](#damaged-or-defective). | [Replacement Request Submitted](../../toolkit/templates/damage.md#ab--damaged--replacement-request-submitted) |
| S3 | Felt unwell → [Returns TH-RTN-02](returns.md#supplement-medical-coa-or-reaction). | |

---

## Wrong item
Code: `XY-WRG-01`

| Step | Do | Customer |
|---|---|---|
| S1 | Ask for photos of the item and label. | [Wrong Item – Request Photos](../../toolkit/templates/wrong-missing.md#ab--wrong-item--request-photos) |
| S2 | **Always report it:** supplier ticket in #cs-xy-requests → XinYou confirms → CS Order Request (reship the right item). Customer keeps the wrong one. | [Wrong Item – Correct Item Arranged](../../toolkit/templates/wrong-missing.md#ab--wrong-item--correct-item-arranged) |
| S3 | Wants a refund → as [XY-DMG-01 S4](#damaged-or-defective). | [Refund Asked – Replacement Offer](../../toolkit/templates/damage.md#ab--damaged-wrong-or-missing--refund-asked--replacement-offer) |

---

## Missing item
Code: `XY-WRG-02`

| Step | Do | Customer |
|---|---|---|
| S1 | Check the order (Buy 2 Get 1 applied? pouch and cloth come **only** with Buy 2 Get 1 for hematite: 3 pouches, 3 cloths). The Men's Vitality Guide is an **ebook**, never in the parcel: "missing guide" is never a reship: send the download link with [HT – Missing Item – Vitality Guide](../../toolkit/templates/wrong-missing.md#ht--missing-item--vitality-guide-ebook). Ask for photos of what arrived and the label. | [Missing Item – Request Photos](../../toolkit/templates/wrong-missing.md#ab--missing-item--request-photos) |
| S2 | Supplier ticket → XinYou confirms → CS Order Request (ship the missing item). | [Missing Item – Missing Item Arranged](../../toolkit/templates/wrong-missing.md#ab--missing-item--missing-item-arranged) |
| S3 | Free item not applied to the order (customer's mistake) → one-time courtesy. | [Bundle Not Applied – One-Time Courtesy](../../toolkit/templates/wrong-missing.md#ab--missing-item--bundle-not-applied--one-time-courtesy) |

---

## Internal note
```
CA Customer? Yes/No
Concern/s: [Damaged / Wrong / Missing / Quality] – [item]
Action Taken / Path: XY-DMG-0N / XY-WRG-0N S#
Checked: SPY, TRK, [brand]-XY, photos (item + label + lot)
Slack/Reign Link: [supplier thread] [CS Order Request]
Status: [waiting on photos / waiting on XinYou / reship sent / refund after supplier]
```

