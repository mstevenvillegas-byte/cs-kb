# VitalBloo: Damaged, expired or quality issue (`VB-DMG`, `VB-QLT`)

> **Start here**
> 1. Open the order in Shopify (`SPY`): products and quantities. Check Gorgias for earlier issues on the same order or lot (`GRS`).
> 2. California? Use the CA lines on each path. Requests: #cs-order-requests (CA: #cs-ca-orders), with the right issue type.
> 3. Pick the path:
>
> | Customer says | Path |
> |---|---|
> | Box or mailer damaged, product fine | [VB-DMG-01](#damaged-packaging) |
> | Product broken, leaking, crushed, opened, unsealed | [VB-DMG-02](#damaged-product) |
> | Expired, or too close to expiry | [VB-DMG-03](#expired-or-near-expiry) |
> | Taste, smell, colour or texture is off (no symptoms) | [VB-QLT-01](#quality-concern) |
> | Packaging looks different from the website | [VB-GEN-05](product-general.md#product-questions) |
>
> Felt unwell → [Returns: adverse reaction](returns.md#adverse-reaction). Just dislikes the taste → [Returns: just wants to return](returns.md#just-wants-to-return).

## Rules on every path

| Rule | What to do |
|---|---|
| Stop use | Tell them not to use the affected product. |
| Proof first | Photos / video, how many are affected, batch or lot code, outer packaging, all bags on hand. |
| Only what's affected | Reship or refund the confirmed affected bags only, unless Steve approves more. |
| Refund asked instead of a reship | Standard: offer reship + the customer's choice of **one free bag or SPECIAL25**; still refund → refund affected bags only. CA: refund on request, no extra offer. |
| Refund for the whole order | Refund the affected bags; the rest follows [Returns: just wants to return](returns.md#just-wants-to-return). |
| No LF ticket | Product quality issues never use the LF Ticket Form. Damaged by the carrier → also **VB-Claims** in #cs-vb-lf. Repeated issues on one lot → #cs-general for quality review. |
| No reply | One follow-up, then close with the offer left open. |

---

## Damaged packaging
Code: `VB-DMG-01`

| Step | Do | Customer |
|---|---|---|
| S1 | Ask for photos of the packaging and of the product inside. | [Packaging – Request Photos](../../toolkit/templates/damage.md#ab--damaged--packaging--request-photos) |
| S2 | Product fine → it can still be used; the incident is documented with the fulfillment team. No replacement or refund. Close. | [Packaging Only – Item Fine](../../toolkit/templates/damage.md#ab--damaged--packaging-only--item-fine) |
| S3 | Product damaged, or they're not comfortable using it, or they ask to return → [VB-DMG-02](#damaged-product). | |

---

## Damaged product
Code: `VB-DMG-02`

| Step | Do | Customer |
|---|---|---|
| S1 | Stop-use advice. Ask for proof. | [Product – Request Photos](../../toolkit/templates/damage.md#ab--damaged--product--request-photos) |
| S2 | **Confirmed damaged:** offer a free reshipment of the affected bags, confirm or verify the address → CS Order Request with the photos. Close. | [Replacement Arranged](../../toolkit/templates/damage.md#ab--damaged--replacement-arranged) |
| S3 | Wants a refund → reship + one free bag or SPECIAL25 → still refund: CS Order Request (refund, affected bags). | [Refund Asked – Replacement Offer](../../toolkit/templates/damage.md#ab--damaged-wrong-or-missing--refund-asked--replacement-offer) → [Refund Requested Instead](../../toolkit/templates/damage.md#ab--damaged-wrong-or-missing--refund-requested-instead) |
| S4 | **Not damaged** (gummies stuck together or a bit misshapen, seal intact): explain it's normal and safe. Close. Insists → Agent Form in #cs-general for a reship. | |
| S5 | **Can't send proof:** reship the affected bags at no cost; this reship can't be returned or refunded. Close. | [Replacement Arranged](../../toolkit/templates/damage.md#ab--damaged--replacement-arranged) |

**California:** no proof needed to go on. Insists after "not damaged" → reship. Refund on request (no extra-bag step).

---

## Expired or near expiry
Code: `VB-DMG-03`

**Enough time left** = the longer of: 90 days from delivery, or the time to finish the quantity per the label + 30 days.

| Step | Do | Customer |
|---|---|---|
| S1 | Stop-use advice. Ask for the expiry date photo, lot code, count, all bags on hand. | [Expired or Near Expiry – Request Photos](../../toolkit/templates/damage.md#ab--damaged--expired-or-near-expiry--request-photos) |
| S2 | **Expired or not enough time:** no return. Reship the affected bags (CS Order Request). Refund asked → as `VB-DMG-02` S3, no return. | [Replacement Arranged](../../toolkit/templates/damage.md#ab--damaged--replacement-arranged) |
| S3 | **Enough time:** it can be used until the label date; documented with the fulfillment team. Close. Insists → [Returns: just wants to return](returns.md#just-wants-to-return) for those bags. | |
| S4 | Can't send proof → as `VB-DMG-02` S5. | |

**California:** no proof needed. Enough time but still uncomfortable → reship, or refund if preferred.

---

## Quality concern
Code: `VB-QLT-01`

Unusual or different from before / from the description (e.g. "tastes like soap") = quality concern. Just dislikes it = return. Any symptoms = adverse reaction.

| Step | Do | Customer |
|---|---|---|
| S1 | Stop-use advice. Ask for a detailed description, count, packaging and close-up photos, all bags with the lot code. No photos → go on once the description is detailed. | [Quality – Request Information](../../toolkit/templates/product.md#ab--quality--request-information) |
| S2 | Agent Form in #cs-general with everything received. Snooze. Follow Steve's answer. | |

---

## Internal note

```
CA Customer? No
Concern/s: 1 of 3 bags arrived unsealed, lot code sent
Action Taken / Path: VB-DMG-02 S2 → reshipment of 1 bag submitted
Checked: SPY, GRS
Slack/Reign Link: [#cs-order-requests thread]
Status: Closed
```

