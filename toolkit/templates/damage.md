# Damaged item templates (`DMG`)

> **Start here:** what's damaged?
>
> | Customer says | Go to |
> |---|---|
> | Box or bag arrived crushed or torn | [1. Ask for proof](#1-ask-for-proof) → Damaged Packaging. Item inside is fine → [Packaging Only – Item Fine](#ab--damaged--packaging-only--item-fine) |
> | Product arrived broken, leaking, opened | [1. Ask for proof](#1-ask-for-proof) → Damaged Product |
> | Product is expired or close to expiry | [1. Ask for proof](#1-ask-for-proof) → Expired |
> | Proof received and confirmed | [2. Make it right](#2-make-it-right) |
> | MA clothing tore or got a hole after wearing (within 45 days of delivery) | [3. MA wear and tear](#3-mamafique-wear-and-tear) |
>
> Wrong or missing items: [Wrong or missing item templates](wrong-missing.md). Taste, smell or "doesn't work": `QLT`.

**Rules**
- **No proof, no action.** No photos after the follow-up → internal note "Damage claimed, no proof provided. No action taken." → close.
- **Our fault:** no fee, no offers, the customer **keeps** the item.
- **Replacement first.** Refund asked instead → offer the replacement plus: **US-based** (MA leggings, VB) the customer's choice of one free item or **SPECIAL25**; **China-based** (XinYou brands, MA Zendrop items) **SPECIAL25** only. Declined → refund.
- **Packaging damaged, item fine:** apologize and close. No replacement or refund.
- **Supplement brands:** tell the customer not to use the affected product.
- Snooze 2 days while waiting for photos.

**Where to send it (by route)**

| Route | Replacement | Refund (only if the customer asks) |
|---|---|---|
| MA leggings (ShiptQuick) | CS Order Request. Wrong or missing item: also log it in #cs-sq-issues | Process it directly |
| MA Zendrop items | Send a /ZD Ticket with proof in #mamafique_zendrop → Zendrop reships once confirmed | Report it with a /ZD Ticket first → refund once Zendrop confirms. Customer escalates over the wait → tag Steve |
| VB (Launch Fulfillment) | CS Order Request in #cs-order-requests. Carrier damage: also **VB-Claims** in #cs-vb-lf. Product quality issues never use the LF Ticket Form | Process it directly |
| XinYou brands (TH, WE, HT, HR, HI, KA) | Supplier ticket in #cs-xy-requests (tag Susan and Lucy) | Supplier ticket first → refund once XinYou confirms. Customer escalates over the wait → tag Steve |

> Never name the supplier or the country to the customer. Say "our warehouse team".

```mermaid
flowchart TD
  A[Damage reported] --> P[Ask for proof]
  P -->|no proof| N[Internal note, close]
  P -->|confirmed| R{Route}
  R -- Leggings or VB --> RS[Replacement Arranged]
  R -- Zendrop or XinYou --> SUB[Replacement Request Submitted] -->|supplier confirms| RS
  RS -->|customer wants money back| RF[Refund: direct, or after supplier refunds us]
```

---

## 1. Ask for proof

#### AB | Damaged – Packaging – Request Photos
Used in: `*-DMG-01 S1` · Subject: `[Brand] Order [order number] - Damaged Package` · Snooze 2 days

> Hi [Customer Name],
>
> Thank you for reaching out, and I'm sorry your package arrived damaged. To look into this, could you send:
>
> - A clear photo or video of the damaged packaging, including the shipping label
> - A clear photo or video of the product inside, showing whether it was damaged too
>
> Once we have these, we'll review them right away and let you know the next steps.
>
> Kind regards,
> Customer Service Team

Product inside is fine → thank them and close. Product damaged too → Damaged Product flow.

#### AB | Damaged – Product – Request Photos
Used in: `*-DMG-02 S1` · Subject: `[Brand] Order [order number] - Damaged Product` · Snooze 2 days

> Hi [Customer Name],
>
> Thank you for letting us know, and I'm so sorry your item arrived damaged. That's not the experience we want for you.
>
> [Supplements: Please don't use the affected product.] To help us resolve this quickly, could you send:
>
> - How many items were affected
> - A clear photo or video of the damage (for example broken, leaking, crushed or opened)
> - A clear photo of the product label [Supplements: and the batch or lot code, if visible]
> - A photo of the outer packaging, so we can see whether it happened in transit
>
> Once we receive them, we'll review your case right away.
>
> Kind regards,
> Customer Service Team

#### AB | Damaged – Expired or Near Expiry – Request Photos
Used in: `*-DMG-03 S1` (supplements) · Subject: `[Brand] Order [order number] - Product Concern` · Snooze 2 days

> Hi [Customer Name],
>
> Thank you for reaching out. Please don't use the affected product. To look into this, could you send:
>
> - How many items were affected
> - A clear photo of the expiration date on the packaging
> - A clear photo of the batch or lot code
> - A photo of all the products from the order you have now
>
> Once we have these, we'll review your case right away.
>
> Kind regards,
> Customer Service Team

#### AB | Damaged – Packaging Only – Item Fine
Used in: `*-DMG-01` when the photos show the product inside is intact · Subject: keep thread · Close

> Hi [Customer Name],
>
> Thank you for sending the photos, and I'm sorry the packaging arrived in that condition. That's not the first impression we want you to have.
>
> I've checked them, and the good news is that the [product] itself looks intact and safe to use. I've shared the photos with our fulfillment team so they can look at how orders are packed and shipped.
>
> If you notice anything wrong with the product itself, just reply here and we'll take care of it.
>
> Kind regards,
> Customer Service Team

## 2. Make it right

#### AB | Damaged – Replacement Request Submitted
Used in: `*-DMG S2` for Zendrop and XinYou items · Subject: keep thread · Snooze 2 days

> Hi [Customer Name],
>
> Thank you for sending the photos. I'm sorry again that your [item / product] arrived [damaged / expired].
>
> I've sent a replacement request to our warehouse team. Once it's approved, I'll send you the new tracking details. You don't need to return anything.
>
> Thank you for your patience while we arrange this.
>
> Kind regards,
> Customer Service Team

#### AB | Damaged – Replacement Arranged
Used in: `*-DMG S3` (S2 for leggings and VB) · Subject: keep thread

> Hi [Customer Name],
>
> Thank you for sending the photos. I've confirmed that your [item / product] arrived [damaged / expired], and I'm sorry for the trouble. We've reported it to our fulfillment team so it doesn't happen again.
>
> We'll send a **replacement at no cost**, and you don't need to return anything. Can you confirm it should go to the same address?
>
> [Original shipping address]
>
> [Once sent: Your replacement is on its way. You can track it here: [tracking link].]
>
> Kind regards,
> Customer Service Team

#### AB | Damaged, Wrong or Missing – Refund Asked – Replacement Offer
Used in: `*-DMG S3`, `*-WRG S3` when the customer asks for money back instead of a replacement · Subject: keep thread · Snooze 1 day

> Hi [Customer Name],
>
> I completely understand, and I'm sorry this wasn't the experience you expected.
>
> Before we go the refund route, I'd like to make it right: we'll send a **replacement at no cost**, and you don't need to return anything. As a thank-you for your patience:
>
> [US-based (MA leggings, VB): you can choose either **one free [item / bag]** with the replacement, or code **SPECIAL25** for **25% off your next order**.]
> [China-based (XinYou brands, MA Zendrop items): I'd also like to give you code **SPECIAL25** for **25% off your next order**.]
>
> Would you like me to go ahead? If you'd still prefer a refund, that's completely fine; just let me know and I'll take care of it.
>
> Kind regards,
> Customer Service Team

Declined → **Refund Requested Instead**.

#### AB | Damaged, Wrong or Missing – Refund Requested Instead
Used in: `*-DMG S3`, `*-WRG S3` when the customer declines the replacement offer · Subject: keep thread

> Hi [Customer Name],
>
> Of course, and thank you for letting me know. We'll refund the [damaged / wrong / missing item(s)] in full, and you don't need to send anything back.
>
> [Leggings / VB: I've processed the refund of $[amount]. It usually shows within 3–5 business days, depending on your bank.]
> [Zendrop / XinYou: I've submitted the refund to our warehouse team. Once it's confirmed, I'll process it and let you know right away.]
>
> Kind regards,
> Customer Service Team

Refund done → [AB | Returns – Refund Processed – No Return Needed](returns.md).

## 3. Mamafique wear and tear

Small hole, loose stitch or tear **after wearing**, reported **within 45 days of delivery**. Not always a defect: check the photos first. Customer keeps the item in all cases. After 45 days: not covered; offer the 15% stitching courtesy only if Steve approves.

| What the photos show | Do this |
|---|---|
| Clear defect: big tear out of the bag, structural fault | Replacement straight away, no fee. Zendrop: send a /ZD Ticket first |

#### MA | Damaged – Wear and Tear – 15% for Stitching
Used in: `MA-DMG-04 S2` · Subject: keep thread · Snooze 1 day

> Hi [Customer Name],
>
> I'm sorry about your [leggings / item], especially after such a short time.
>
> As a first option, we'd like to offer a **15% partial refund** on the [item], so you can have it quickly stitched at a local tailor and keep enjoying it. Small repairs like this are usually quick and affordable.
>
> Would that work for you? If you'd prefer something else, let me know and we'll find the best option together.
>
> Kind regards,
> Customer Service Team

Declines → **AB | Damaged – Replacement Arranged**.

#### MA | Damaged – Clear Defect – Replacement
Used in: `MA-DMG-04 S2` · Subject: keep thread

> Hi [Customer Name],
>
> I'm so sorry. Looking at your photos, this is clearly a defect, and that isn't acceptable.
>
> We'll send a **replacement at no cost**, and you're welcome to keep the original. I'll send your new tracking as soon as it's on its way.
>
> Kind regards,
> Customer Service Team

---

