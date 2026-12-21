# Returns & refunds templates (`RTN`)

> **Start here:** which brand, then which stage?
>
> | Brand | Go to |
> |---|---|
> | Any brand: reason unknown, refund sent, refund not received, return not shipped yet | [1. All brands](#1-all-brands) |
> | Mamafique | [2. Mamafique (MA)](#2-mamafique-ma) |
> | VitalBloo | [3. VitalBloo (VB)](#3-vitalbloo-vb) |
> | TrueHealthic | [4. TrueHealthic (TH)](#4-truehealthic-th) |
> | Other XinYou brands: Hematos, Hemaros, Hemaris, Karmi, Wellvi | [5. XinYou brands (XY)](#5-xinyou-brands-xy) |
>
> Damaged, wrong or missing items aren't returns: use `DMG` / `WRG`. Exchanges: `EXC`.

**Rules on every return**
- **Ask the reason first** if it isn't given. The reason decides the path.
- **Our fault** (damaged, wrong item, defect): no offers, no fees. Go to `DMG` / `WRG`.
- **Ladder for partial refunds (keep the item):** follow the brand section. **40% rule (all brands):** if the customer asks for more than the current offer, offer 40%. Above 40% needs approval: Agent Form in #cs-general (Goodwill Approval).
- **No offers (RNA):** miscarriage → straight to the brand's return or refund.
- **High risk by level** ([Escalation](escalation.md)): social-media review threat (Level 1) → keep following the ladder. Vague "I'll post this online" (Level 2) → ask in #cs-general. Bank, dispute or chargeback (threatened or filed), BBB, regulator, lawyer, false-advertising report (Level 3) → full refund, no offers, request type ESC/HR.
- **California:** one 35% offer, then honor the request. Requests go to #cs-ca-orders.
- **VIP:** submit a VIP cancellation on every return.
- **Fees:** MA $5 for 1 item, $4 per item for 2+ · VB processing fee per item + return label · TH and all XinYou brands $4 per item (kept, not shipped back). No fee on our error or miscarriage.
- **Refund timing:** exchange once the return is moving; refund once the return is received (unless no return is needed).

---

## 1. All brands

```mermaid
flowchart LR
  A[Return request] --> R{Reason given?}
  R -- No --> ASK[Ask for Reason]
  R -- Yes --> B[Brand section]
  ASK --> B
  B --> O{Outcome}
  O -- Keeps it, partial refund --> PR[Partial Refund Processed]
  O -- Keeps it, full refund --> NR[Refund – No Return Needed]
  O -- Return received --> FR[Full Refund Processed]
  B -.->|asks more than offer| F40[40% Final Offer]
```

#### AB | Returns – Ask for Reason
Used in: `*-RTN-01 S1` · Subject: `[Brand] Order [order number] - Return Request`

> Hi [Customer Name],
>
> Thank you for reaching out about returning your order [order number]. I'd be happy to help.
>
> Could you please let me know:
>
> - [If several items: Which item(s) you'd like to return]
> - What prompted the return, and whether there's an issue with the product
>
> Once I have this, I'll do my best to help.
>
> Kind regards,
> Customer Service Team

#### AB | Returns – 40% Final Offer
Used in: any offer step where the customer asks for more than offered · Subject: keep thread · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for your patience while I reviewed your request. I understand why you asked for [the % they asked for], so I looked at this carefully on our end.
>
> As a small business, we do our best to keep pricing fair while covering production, shipping and support costs. The highest refund we can offer is **40%**, which is [Refund Amount], and you can keep the product.
>
> If you'd like to go ahead, I'll process it right away.
>
> Kind regards,
> Customer Service Team

Asks for more than 40% → Agent Form in #cs-general (Goodwill Approval) before replying.

#### AB | Returns – Partial Refund Processed
Used in: after any partial refund offer is accepted · Subject: keep thread

> Hi [Customer Name],
>
> Thank you for confirming.
>
> I've processed your partial refund of [Refund Amount], and you can keep the product. You'll receive a separate confirmation email once it's completed. Refunds go back to your original payment method and usually take 3–5 business days to appear, depending on your bank.
>
> If there's anything else we can help with, just let us know.
>
> Kind regards,
> Customer Service Team

#### AB | Returns – Refund Processed – No Return Needed
Used in: full or partial refund where the customer keeps the item (e.g. XY keep-it-with-fee, MA Zendrop) · Subject: keep thread

> Hi [Customer Name],
>
> Thank you for confirming.
>
> We've processed your refund of [Refund Amount][, minus the processing fee of [fee]]. There's no need to send anything back: you can keep the item(s). Please allow 3–5 business days for it to appear on your original payment method.
>
> We appreciate your understanding and the chance to resolve this for you.
>
> Kind regards,
> Customer Service Team

#### AB | Returns – Full Refund Processed
Used in: after the return is received, or a full refund is approved · Subject: keep thread

> Hi [Customer Name],
>
> Thank you for your patience while we reviewed your order [order number].
>
> [Return received: We've received your return and] I've processed a full refund[ of [Refund Amount], minus the processing fee of [fee]]. You'll receive a separate confirmation email shortly. Refunds go back to your original payment method and usually take 3–5 business days to appear, depending on your bank.
>
> If you'd like to order again or need anything else, just let us know.
>
> Kind regards,
> Customer Service Team

#### AB | Returns – Return Follow-up – Return Within 7 Days
Used in: Day 4 Octo check-in, no update ([Returns monitoring](../../channels/returns-monitoring.md#follow-up-ticket-day-4-no-update)) · Gorgias macro: MF/VB Outbound | Return Follow-up — Return Within 7 Days · Subject: `Follow-up on Your Return` · Closes on send

> Hi [Customer Name],
>
> I'm following up on the return for your order [order number]. We haven't seen it on its way back to us yet.
>
> To complete your [refund / exchange], kindly send the item(s) back by **[DATE]**, the end of the 7-day return window from when we sent your return details:
>
> - **If we sent you a return label:** print it, pack the item(s) and drop the package off with the carrier.
> - **If you're using your own label:** once shipped, reply to this email with the tracking number or receipt.
>
> Already sent it? Just reply with the tracking number and we'll take it from there. If anything has changed, reply here and we'll help.
>
> Kind regards,
> Customer Service Team

#### AB | Refund – Not Received – Investigation Opened
Used in: `*-RTN` refund processed but not received after 5+ business days · Subject: keep thread · Snooze 1 day

> Hi [Customer Name],
>
> I understand you still haven't received the refund we processed, and I'm sorry for the trouble.
>
> I've opened an investigation with our internal team and will update you as soon as I hear back. In the meantime, let me know if you need anything else.
>
> Kind regards,
> Customer Service Team

#### AB | Refund – Not Received – Refund Reprocessed
Used in: after the investigation finds the refund didn't go through · Subject: keep thread

> Hi [Customer Name],
>
> Our internal team has finished looking into your refund. It didn't go through because of a connection issue between our order system and our payment processor: our system showed it as completed, but the funds were never released to your payment method. I'm very sorry for the inconvenience.
>
> The issue is fixed, and your refund of [Refund Amount] has now been reprocessed. You should see it within 3–5 business days. If it hasn't appeared after that, your bank may still be finalizing it, so please check with them.
>
> Thank you for your patience.
>
> Kind regards,
> Customer Service Team

> ⚠️ This text names one specific cause (processor connection issue). Use it only when the investigation confirms that cause.

#### AB | Refund – Discount Code Refund – WELCOME10
Used in: customer forgot to use WELCOME10 and asks for the 10% back · Subject: `[Brand] Order [order number] - Discount Refund`

> Hi [Customer Name],
>
> Thank you for confirming. I've processed a 10% refund to match the WELCOME10 discount.
>
> You'll receive a separate confirmation email once it's issued. Please allow 3–5 business days for it to appear, depending on your bank.
>
> Kind regards,
> Customer Service Team

---

## 2. Mamafique (MA)

**Comfort Guarantee:** a return or exchange is accepted for a **comfort, fit or wearability issue**, within **45 days of delivery**. No comfort issue (changed mind, no longer needed, gift) → not eligible. Sale items are final sale.

```mermaid
flowchart TD
  A[MA return request] --> E{Eligible?}
  E -- Over 45 days from delivery --> X1[Not Eligible – Outside 45 Days]
  E -- Sale item --> X2[Sale Item – Final Sale]
  E -- No comfort issue --> X3[Not Eligible – No Comfort Issue]
  E -- Miscarriage --> M[Miscarriage – No Fees]
  E -- Comfort / fit issue --> ED[1. Educate by reason]
  ED -->|still not right| EX[2. Free Exchange]
  EX -->|declines| P25[3. 25% Keep-It + Return Info by route]
  P25 -->|asks for more| F40[AB 40% Final Offer]
  P25 -->|declines| RET[4. Return: label or own courier]
  P25 & F40 -->|accepts| PR[AB Partial Refund Processed]
```

**Returns by route**

| Items | Return? | Fee |
|---|---|---|
| Leggings (ShiptQuick) | Physical return to ShiptQuick. USPS label (cost deducted) or own courier. Ship within 7 days | $5 for 1 item / $4 each for 2+ |
| Zendrop items | No return. Customer keeps them, refund minus fee | $5 / $4 each |
| Mixed order | Leggings back, Zendrop items kept | $5 / $4 each |
| Miscarriage | Leggings back with a free label; Zendrop kept | No fee, no shipping cost |

Log every return in the Returns Log. Close the ticket once the return is approved, the label or address is sent, and it's logged.

### 2a. Educate by reason (step 1)

Send the one that matches the reason. Each ends by offering help if it still isn't right.

#### MA | Returns – Educate – Too Large / Too Small
Used in: `MA-RTN-02 S1` · Subject: `Mamafique Order [order number] - Assistance`

> Hi [Customer Name],
>
> Thank you for sharing how the leggings fit.
>
> Our maternity leggings have a stretchy, adaptive waistband made to grow with your belly. If they feel too large, it's likely the extra room built in for your bump in the later months. If they feel too small, they may need a little time to stretch: the fabric softens and adapts with wear.
>
> We suggest trying them a few more times. If the fit still isn't right, we'd be happy to help with a size exchange.
>
> Kind regards,
> Customer Service Team

#### MA | Returns – Educate – Too Snug / Tight Waistband
Used in: `MA-RTN-02 S1` · Subject: `Mamafique Order [order number] - Assistance`

> Hi [Customer Name],
>
> Thank you for your feedback, and I'm sorry the leggings felt tighter than expected.
>
> They're designed with gentle compression to support your bump and keep the waistband from slipping or rolling down. It's common for the waistband to feel snug at first; it stretches and adapts as you wear it.
>
> Try gently stretching the waistband by hand before wearing, or wearing them for short periods at first. If they're still too tight, we'd be happy to exchange them for a larger size.
>
> Kind regards,
> Customer Service Team

#### MA | Returns – Educate – Too Long
Used in: `MA-RTN-02 S1` · Subject: `Mamafique Order [order number] - Assistance`

> Hi [Customer Name],
>
> Thank you for your feedback on the fit.
>
> Our leggings have a little extra length so they keep covering and supporting your belly as it grows. If they feel long, try pulling them up higher over your bump: it spreads the fabric evenly and stops bunching at the ankles.
>
> If the fit still isn't right after that, just let us know and we'll help.
>
> Kind regards,
> Customer Service Team

#### MA | Returns – Educate – Too Thin / See-Through
Used in: `MA-RTN-02 S1` · Subject: `Mamafique Order [order number] - Assistance`

> Hi [Customer Name],
>
> Thank you for reaching out, and I'm sorry about your concern with the leggings.
>
> They're made with a lightweight, breathable, high-stretch fabric that grows with you. When stretched a lot, it can look slightly see-through. A longer top or seamless, skin-tone underwear helps, and a size up can reduce the stretch.
>
> If it's still an issue, let us know and we'll work out the next best step with you.
>
> Kind regards,
> Customer Service Team

#### MA | Returns – Educate – Itchy
Used in: `MA-RTN-02 S1` · Subject: `Mamafique Order [order number] - Assistance`

> Hi [Customer Name],
>
> Thank you for your feedback, and I'm sorry the leggings felt uncomfortable on your skin.
>
> New fabric can feel a little stiff before its first wash. A gentle wash with fabric softener and air drying usually softens it, and most customers notice a big difference after a wash or two.
>
> Please give them another try after washing. If the irritation continues, let us know and we'll look at other options together.
>
> Kind regards,
> Customer Service Team

#### MA | Returns – Educate – Doesn't Like Material
Used in: `MA-RTN-02 S1` · Subject: `Mamafique Order [order number] - Assistance`

> Hi [Customer Name],
>
> Thank you for your feedback, and I'm sorry the material wasn't what you expected.
>
> Could you tell me a bit more about what you didn't like: the texture, thickness, stretch or overall feel? Our leggings use a soft, breathable blend that many customers find softens even more after the first wash or two.
>
> Once I know a little more, I'll see what we can do to make this right.
>
> Kind regards,
> Customer Service Team

#### MA | Returns – Educate – Sizing Accuracy
Used in: `MA-RTN-02 S1` when the customer says the size chart is wrong · Subject: `Mamafique Order [order number] - Assistance`

> Hi [Customer Name],
>
> Thank you for your feedback about the sizing. I understand how frustrating it is when something doesn't fit as expected.
>
> Our size chart uses standard maternity measurements, but bodies change differently during pregnancy, so two people with the same usual size can feel the fit differently. If you share your stage of pregnancy, your usual pre-pregnancy size and whether you prefer a more supportive or softer fit, I'll help you find a better size.
>
> We're happy to exchange them free of charge, for another size or any other piece from our [maternity collection](https://mamafique.com/collections/maternity).
>
> Kind regards,
> Customer Service Team

### 2b. Free exchange (step 2)

#### MA | Returns – Comfort Guarantee – Free Exchange
Used in: `MA-RTN-02 S2` (every valid comfort return) · Subject: keep thread

> Hi [Customer Name],
>
> Thank you for getting back to us, and I'm sorry the item didn't feel quite right. Pregnancy bodies change fast, and comfort can change week to week.
>
> Under our Comfort Guarantee, we're happy to offer a **one-time free exchange**. You're not limited to the same item or size: you can choose any maternity piece from our [collection](https://mamafique.com/collections/maternity) that feels better for you now, at no extra cost.
>
> [Single item: No need to send the original back. You're welcome to keep it or gift it to another mama.]
> [Several items: We'll send you the return steps for the extra piece(s), and we'll cover the shipping.]
>
> Just let me know the item, size and color you'd like, and I'll take care of the rest.
>
> Kind regards,
> Customer Service Team

Exchange accepted → [Exchanges (`EXC`)](exchange.md): submit in #cs-ma-exchanges.

### 2c. 25% keep-it offer + return info (step 3)

Pick by what's in the order. Snooze 1 day.

#### MA | Returns – 25% Keep-It – Leggings (US)
Used in: `MA-RTN-02 S3` · Subject: `Mamafique Order [order number] - Return Request` · Snooze 1 day

> Hi [Customer Name],
>
> Thanks for getting back to us. I'm really sorry the leggings didn't work out the way you hoped. Comfort during pregnancy is so personal, and I appreciate you giving them a try.
>
> Before we go ahead with a return, I checked with our team, and they approved a **25% refund while you keep the item(s)**. No return shipping, no processing fee, nothing to send back.
>
> If you'd still prefer to return them, we can do that. Returns have a processing fee of [$5 for 1 item / $4 per item], and return shipping is the customer's cost. We can send a USPS label and deduct its cost from your refund, or you can use your own courier. Items need to ship within 7 days. You can read our [refund policy here](https://mamafique.com/policies/refund-policy).
>
> Let me know which option you prefer, and I'll take care of the rest.
>
> Kind regards,
> Customer Service Team

#### MA | Returns – 25% Keep-It – Zendrop Items
Used in: `MA-RTN-02 S3` · Subject: `Mamafique Order [order number] - Return Request` · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for getting back to us. Comfort during pregnancy is so personal, and I appreciate you giving them a try.
>
> Before we go ahead with a return, I checked with our team, and they approved a **25% refund while you keep the item(s)**, with nothing to send back.
>
> If you'd prefer a full refund instead: these items shipped from our international warehouse, and sending them back would usually cost you $7–$12. To save you that, you can keep them and we'll refund your order minus a processing fee of [$5 for 1 item / $4 per item]. You can read our [refund policy here](https://mamafique.com/policies/refund-policy).
>
> Let me know which option you prefer, and I'll take care of it right away.
>
> Kind regards,
> Customer Service Team

#### MA | Returns – 25% Keep-It – Mixed Order
Used in: `MA-RTN-02 S3` · Subject: `Mamafique Order [order number] - Return Request` · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for getting back to us. Comfort during pregnancy is so personal, and I appreciate you giving them a try.
>
> Before we go ahead with a return, I checked with our team, and they approved a **25% refund while you keep the item(s)**, with nothing to send back.
>
> If you'd still prefer a return:
>
> - **Leggings** need to come back to us. We can send a USPS label and deduct its cost from your refund, or you can use your own courier. Please ship within 7 days.
> - **These items** shipped from our international warehouse, so you can keep them instead of paying $7–$12 to send them back:
>   [List Zendrop items]
>
> Returns have a processing fee of [$5 for 1 item / $4 per item]. You can read our [refund policy here](https://mamafique.com/policies/refund-policy).
>
> Let me know how you'd like to go ahead.
>
> Kind regards,
> Customer Service Team

Asks for more than 25% → **AB | Returns – 40% Final Offer**. Accepts → **AB | Returns – Partial Refund Processed**.

### 2d. Return logistics (step 4)

#### MA | Returns – Return Label Sent
Used in: `MA-RTN-02 S4` · Subject: keep thread · Close once logged (Octo follows up)

> Hi [Customer Name],
>
> Thank you for getting back to us. Your return shipping label is attached.
>
> [If the label cost is deducted: Label cost: [amount], deducted from your refund.]
>
> Please send the item(s) back within 7 days and reply with the tracking number or receipt so we can follow it. [Refund: We'll process your refund once it's received and checked at our warehouse.] [Exchange: We'll place your exchange order as soon as the tracking shows it's on its way back.]
>
> Kind regards,
> Customer Service Team

#### MA | Returns – Return Address – Own Courier
Used in: `MA-RTN-02 S4` · Subject: keep thread · Close once logged (Octo follows up)

> Hi [Customer Name],
>
> Thank you for letting us know you'll use your own courier. Please send your return to:
>
> **Mamafique – Order [order number]**
> ShiptQuick
> 102 E Bailie Street, Kentland, IN 47951
> +1 317-385-0215
>
> Please ship within 7 days and reply with the tracking number or receipt so we can follow it. We'll process your refund once it's received and checked at our warehouse.
>
> Kind regards,
> Customer Service Team

Not shipped after 4 days → **AB | Returns – Return Follow-up – Return Within 7 Days**.

### 2e. Not eligible

#### MA | Returns – Not Eligible – Outside 45 Days
Used in: `MA-RTN-03` · Subject: `Mamafique Order [order number] - Return Request`

> Hi [Customer Name],
>
> Thank you for reaching out about your return.
>
> I've reviewed your order, and it was delivered more than 45 days ago, which is outside our [return window](https://mamafique.com/policies/refund-policy). I'm sorry, but we're unable to approve a return or refund in this case.
>
> I know this isn't the answer you were hoping for, and I appreciate your understanding.
>
> Kind regards,
> Customer Service Team

#### MA | Returns – Not Eligible – No Comfort Issue
Used in: `MA-RTN-03` · Subject: `Mamafique Order [order number] - Return Request`

> Hi [Customer Name],
>
> Thank you for explaining your situation. I understand you'd like to return your order.
>
> Our [Comfort Guarantee](https://mamafique.com/policies/refund-policy) covers a physical comfort, fit or wearability issue with the item. Reasons like no longer needing it, buying it as a gift, a change in plans or deciding not to wear it aren't covered, even if the item is unused. This keeps the program fair for every customer.
>
> I'm sorry this isn't the outcome you were hoping for, and I appreciate your understanding.
>
> Kind regards,
> Customer Service Team

#### MA | Returns – Sale Item – Final Sale + 15% Code
Used in: `MA-RTN-03` · Subject: `Mamafique Order [order number] - Return Request`

> Hi [Customer Name],
>
> Thank you for reaching out. I understand you'd like to [return / exchange] your [item].
>
> Items bought during a sale or promotion are final sale, so they can't be returned or exchanged. You can read our [refund policy here](https://mamafique.com/policies/refund-policy).
>
> I'd still like to make this a good experience for you: I can give you a **15% discount code with free shipping** for your next order. Just let me know and I'll send it over.
>
> Kind regards,
> Customer Service Team

### 2f. Miscarriage (no offers, no fees)

#### MA | Returns – Miscarriage – No Fees
Used in: `MA-RTN-04` · Subject: `Mamafique Order [order number] - Return Request`

> Hi [Customer Name],
>
> Thank you for letting us know. I'm truly sorry for your loss. We know this is an incredibly difficult time.
>
> We'll process your return with no processing fees and no shipping costs.
>
> [Leggings only: We've requested a free return label for your leggings and will send it as soon as it's ready.]
> [Zendrop items only: I've submitted your refund. There's no need to send anything back.]
> [Mixed: We've requested a free return label for your leggings and will send it as soon as it's ready. Only the leggings need to come back; please keep the rest.]
>
> If you need more time or would prefer to pause, just let us know. We're here to support you in whatever way is easiest.
>
> Sending you care,
> Customer Service Team

---

## 3. VitalBloo (VB)

**Policy:** returns within **14 days of delivery**, unopened bags only, back within 7 days of approval. Customer pays return shipping (prepaid label $8–$12, deducted) plus the processing fee. **Money-back guarantee (MBG):** 60 days of consistent use, at least 2 bags fully consumed, with documentation. Policy: get.vitalbloo.com/policies/refund-policy

| Customer says | Go to |
|---|---|
| Not working / no results / MBG | [3a](#3a-not-effective--mbg) |
| Just wants to return, no issue | [3b](#3b-just-want-to-return) |
| Medical reason, not unwell (e.g. doctor said stop) | [3c](#3c-medical-contraindication) |
| Felt unwell after taking it | [3d](#3d-adverse-reaction) |
| Wants a COA / third-party test | [3e](#3e-coa--third-party-test) |

Return approved → **VB Standard Return Instructions** → customer picks label or own courier → **VB Preferred Courier Return Instructions** if own courier.

### 3a. Not effective / MBG

```mermaid
flowchart TD
  A[Not working] --> ED[Educate + ask usage, bags, photo]
  ED --> U{Usage}
  U -- Bought 1 bag --> FB[Free Bag Offer]
  U -- Early, under 60 days --> CU[Consistent-Use + 25%] -->|no| P35[35%] -->|asks more| F40[40% Final]
  U -- 60 days, 2+ bags consumed --> DOC[MBG Documentation Request]
  DOC -->|docs OK| CB[Consumed Refund + Unopened Return]
  DOC -->|no docs| N35[No Docs – 35%] -->|no| N40[No Docs – 40% Final]
```

#### VB | Returns – Not Effective – Educate + Usage Questions
Used in: `VB-RTN-02 S1` · Subject: `VitalBloo Order [order number] - Return Request`

> Hi [Customer Name],
>
> Thank you for reaching out. [INSERT PERSONALIZED ACKNOWLEDGEMENT].
>
> Here's some helpful context on how methylene blue works:
>
> - **It works at the cellular level.** Unlike stimulants you feel right away, methylene blue supports mitochondrial function, the energy-producing process in your cells, so effects are gradual and build over time.
> - **Results vary.** Metabolism, sleep, stress, hydration and overall health all play a part. Some people notice changes within a few weeks; others take longer.
> - **Consistency is key.** Most people who report results took it consistently for at least 4–6 weeks.
>
> To help us understand your experience:
>
> - How long have you been taking it, and how many bags have you fully finished?
> - How many bags are still unopened?
> - Could you send a clear photo of the bags you have now?
>
> We look forward to hearing more.
>
> Kind regards,
> Customer Service Team

#### VB | Returns – Not Effective – One Bag – Free Bag Offer
Used in: `VB-RTN-02 S2` when only 1 bag was bought · Subject: keep thread

> Hi [Customer Name],
>
> Thank you for the details. [Same 3-point methylene blue context as above, if not already sent.]
>
> I noticed you bought one bag, which may not be enough time to fully assess the product. So you can continue through the recommended period, we'd be happy to send you **one more bag at no cost**.
>
> Let us know if you'd like it, and we'll submit the request.
>
> Kind regards,
> Customer Service Team

#### VB | Returns – Not Effective – Consistent Use + 25%
Used in: `VB-RTN-02 S2` when still early · Subject: keep thread · Snooze 1 day

> Hi [Customer Name],
>
> [INSERT PERSONALIZED ACKNOWLEDGEMENT].
>
> Based on what you shared, we recommend giving it more time to complete the recommended period of consistent use before deciding whether it works for you.
>
> To support you while you do, we can offer a **25% refund** on your order. You keep the product, and no return is needed.
>
> Let us know if you'd like to accept, and we'll submit the refund right away.
>
> Kind regards,
> Customer Service Team

#### VB | Returns – Not Effective – 35% Refund Offer
Used in: `VB-RTN-02 S3` · Subject: keep thread · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for getting back to us. I understand the 25% refund doesn't fully address your concern.
>
> We want to make sure you have a fair path forward, so we've increased our offer to a **35% refund** on your entire order. You keep the remaining product, and no return is needed.
>
> We look forward to your confirmation.
>
> Kind regards,
> Customer Service Team

#### VB | Returns – MBG – Documentation Request
Used in: `VB-RTN-02 S4` (60 days, 2+ bags consumed) · Subject: keep thread · Snooze 1 day

> Hi [Customer Name],
>
> [INSERT PERSONALIZED ACKNOWLEDGEMENT].
>
> Our money-back guarantee lets customers assess the product over **60 days of consistent daily use**, since results are gradual and vary from person to person. To qualify, we need documentation confirming consistent use over the full 60 days:
>
> - Timestamped photos of the product on Day 0, 15, 30, 45 and 60
> - Short, timestamped notes from those same days on any changes you noticed
> - Any other supporting records you have (photos, video logs, notes on energy, focus, mood or performance)
>
> Without this, we can't verify eligibility under the guarantee. This isn't because we doubt your experience; it's what the guarantee terms require. You can read our [refund policy here](https://get.vitalbloo.com/policies/refund-policy).
>
> Once we receive it, we'll review it with your order and let you know whether your request qualifies.
>
> Kind regards,
> Customer Service Team

#### VB | Returns – MBG – Consumed Bags Refund + Unopened Bags Return
Used in: `VB-RTN-02 S5` when the MBG applies · Subject: keep thread

> Hi [Customer Name],
>
> [INSERT PERSONALIZED ACKNOWLEDGEMENT].
>
> Our money-back guarantee applies when the product was taken consistently for the full 60 days and at least two bags were fully consumed. It covers the bags consumed in that period.
>
> Based on your confirmed usage, we'll refund the **consumed bags**. Any **unopened bags** follow our standard return policy:
>
> - Returned in the condition received, with no signs of use, within 7 days of approval.
> - Return shipping is your cost. You can ask for a prepaid label (usually $8–$12, deducted from your refund) or use your own courier.
> - A processing fee of [fee per item] is deducted from the refund.
>
> You can read our [refund policy here](https://get.vitalbloo.com/policies/refund-policy). Let us know which return method you prefer and we'll send the instructions.
>
> Kind regards,
> Customer Service Team

#### VB | Returns – MBG – No Documentation – 35% Refund Offer
Used in: `VB-RTN-02 S5` when fully consumed but no documentation · Subject: keep thread · Snooze 1 day

> Hi [Customer Name],
>
> [INSERT PERSONALIZED ACKNOWLEDGEMENT].
>
> We can't approve a full refund under the money-back guarantee without the required documentation, but we still want to give you a fair resolution based on your experience. We can offer a **35% refund** on your entire order.
>
> If that works for you, let us know and we'll submit it.
>
> Kind regards,
> Customer Service Team

#### VB | Returns – MBG – No Documentation – 40% Final Offer
Used in: `VB-RTN-02 S6` · Subject: keep thread

> Hi [Customer Name],
>
> We completely understand your concern and want to make sure we've explored every option. We've increased the refund offer from 35% to **40% of your entire order**. This is the highest refund we can provide while covering the costs of producing, shipping and supporting our products.
>
> If you'd like to go ahead, let us know and we'll submit the 40% refund right away.
>
> Kind regards,
> Customer Service Team

### 3b. Just want to return

#### VB | Returns – No Issue – Ask Reason
Used in: `VB-RTN-03 S1` · Subject: `VitalBloo Order [order number] - Return Request`

> Hi [Customer Name],
>
> Thank you for reaching out. Could you let us know what prompted your return request, and whether there's an issue with the product? It helps us support you the right way.
>
> Kind regards,
> Customer Service Team

#### VB | Returns – No Issue – 25% Retention Offer
Used in: `VB-RTN-03 S2` · Subject: keep thread · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for sharing more about your return request. [Acknowledge their reason.]
>
> Since there's no issue with the product itself, the order doesn't meet the conditions for a return under our policy. We'd still like to offer a fair option and let you try the product at a lower cost: a **25% refund**, with no return needed.
>
> Let me know if you'd like to accept, and I'll process it right away.
>
> Kind regards,
> Customer Service Team

#### VB | Returns – No Issue – 35% Retention Offer
Used in: `VB-RTN-03 S3` · Subject: keep thread · Snooze 1 day

> Hi [Customer Name],
>
> I understand the 25% refund doesn't fully address your concern. While we can't approve a return for the reason given, we've increased our offer to a **35% refund** of your order total.
>
> We look forward to your confirmation.
>
> Kind regards,
> Customer Service Team

Still declines → **VB Standard Return Instructions** (within 14 days of delivery).

#### VB | Returns – Outside 14-Day Window
Used in: `VB-RTN-03` when over 14 days from delivery · Subject: keep thread

> Hi [Customer Name],
>
> We've reviewed your return request and your order's delivery details. Return requests must be made within 14 days of delivery, and since yours came after that, we're unable to approve the return.
>
> We understand this isn't the outcome you hoped for, and we appreciate your understanding.
>
> Kind regards,
> Customer Service Team

#### VB | Returns – Outside 14-Day Window – 15% Goodwill
Used in: `VB-RTN-03` after the customer pushes back · Subject: keep thread

> Hi [Customer Name],
>
> Thank you for getting back to us. [INSERT PERSONALIZED ACKNOWLEDGEMENT].
>
> While we can't approve the return outside our 14-day window, we'd like to offer a **15% refund** on your order as a goodwill gesture. Let us know if you'd like to accept, and we'll submit it right away.
>
> Kind regards,
> Customer Service Team

### 3c. Medical contraindication

#### VB | Returns – Medical Contraindication – Policy
Used in: `VB-RTN-04 S1` · Subject: `VitalBloo Order [order number] - Return Request`

> Hi [Customer Name],
>
> Thank you for letting us know. [INSERT PERSONALIZED ACKNOWLEDGEMENT].
>
> As our website notes, we always recommend checking with a healthcare professional before buying or starting any new supplement. Medical contraindications vary from person to person and aren't a product defect, so they aren't covered by our return or performance guarantee.
>
> Kind regards,
> Customer Service Team

#### VB | Returns – Medical Contraindication – 15% Courtesy Refund
Used in: `VB-RTN-04 S2` · Subject: keep thread

> Hi [Customer Name],
>
> Thank you for getting back to us. I understand where you're coming from.
>
> Medical contraindications aren't covered by our return or performance guarantee, but I asked our internal team whether we could make an exception. I've been authorized to offer a **one-time 15% courtesy refund**.
>
> This is our best offer for this situation, as we can't approve a full refund on consumable products for medical contraindications. Let us know if you'd like to go ahead.
>
> Kind regards,
> Customer Service Team

Declines and wants to return unopened bags → **VB Standard Return Instructions**.

### 3d. Adverse reaction

Stop-use advice first. Then decide by what the customer is asking:

| The customer | Do |
|---|---|
| Mentions a mild or unclear reaction, asks for nothing | [Reaction – Mentioned Only](#ab--returns--reaction--mentioned-only): stop use, see a doctor, close |
| Mild or unclear, asks for a refund | Batch / lot number + photo ([Information Request](#vb--returns--adverse-reaction--information-request)) → [Mild Reaction – Unopened Bags Back](#vb--returns--mild-reaction--unopened-bags-back): refund **unopened** bags minus $4 per item once they're back |
| Severe or clear reaction | Details to the quality partners via #cs-vb-lf → [Full Refund After Return](#vb--returns--adverse-reaction--full-refund-after-return) |

Log the lot number: repeat complaints on the same lot are reported to the supplier.

#### AB | Returns – Reaction – Mentioned Only
Used in: `VB-RTN-05`, `TH-RTN-04`, XinYou brands when the customer mentions a mild or unclear reaction but asks for nothing · Subject: keep thread · Close

> Hi [Customer Name],
>
> Thank you for letting us know, and I'm sorry you didn't feel your best after taking it. Your health comes first.
>
> As a precaution, please stop using the product and check in with your healthcare provider, especially if you're taking other supplements or medications. They can best advise whether it's right for you.
>
> If anything changes, or there's anything else we can do, just reply here.
>
> Kind regards,
> Customer Service Team

#### VB | Returns – Adverse Reaction – Information Request
Used in: `VB-RTN-05 S1` · Subject: `VitalBloo Order [order number] - Product Concern`

> Hi [Customer Name],
>
> Thank you for letting us know. [INSERT PERSONALIZED ACKNOWLEDGEMENT].
>
> As a precaution, we recommend stopping use of the product and following your healthcare provider's advice. We can't give medical advice, but we want to document your experience properly and review it with the right team. Could you share:
>
> - How many gummies you took, and roughly when
> - Whether you were taking other supplements or medications at the same time
> - When the symptoms started and what you experienced
> - How many bags are opened and how many are unopened
> - A clear photo of all the bags you have, with the batch or lot code on the back visible
>
> Once we have this, we'll send it to our quality and manufacturing partners for review.
>
> Kind regards,
> Customer Service Team

#### VB | Returns – Adverse Reaction – Full Refund After Return
Used in: `VB-RTN-05 S2` · Subject: keep thread · Close once logged (Octo follows up)

> Hi [Customer Name],
>
> Thank you for your patience while we reviewed your information with our quality and manufacturing partners. [They found no quality issue with the product or batch; the symptoms were most likely an individual reaction, as sensitivity varies from person to person.]
>
> Given your experience, we'll give you a **full refund**. We just need any **unopened bags** sent back first, and I've attached a **free prepaid return label**, so there's no cost to you.
>
> Please ship them within 7 days and let us know once they're on the way. We'll process your full refund as soon as they arrive.
>
> Kind regards,
> Customer Service Team

Return received → [AB | Returns – Full Refund Processed](#ab--returns--full-refund-processed).

#### VB | Returns – Mild Reaction – Unopened Bags Back
Used in: `VB-RTN-05` (mild or unclear reaction, refund asked, after the lot number and photo) · Subject: keep thread · Close once logged (Octo follows up)

> Hi [Customer Name],
>
> Thank you for sending the lot number and photo. I've logged them with our quality team so they can keep an eye on that batch.
>
> Since you'd prefer not to continue, we'll refund the **unopened bags**. Please send them back, either with the prepaid label I've attached or with your own courier to: [return address]. Once they arrive, we'll refund $[amount], which is the price of the [number] unopened bag(s) minus a $4 processing fee per item.
>
> Let me know once they're on the way, and I'll keep an eye out for them.
>
> Kind regards,
> Customer Service Team

Return received → [AB | Returns – Partial Refund Processed](#ab--returns--partial-refund-processed).

### 3e. COA / third-party test

#### VB | Returns – COA Request – Explanation
Used in: `VB-RTN-06 S1` · Subject: `VitalBloo Order [order number] - Product Question`

> Hi [Customer Name],
>
> Thank you for reaching out. [INSERT PERSONALIZED ACKNOWLEDGEMENT].
>
> In the US, dietary supplements are regulated by the FDA under current Good Manufacturing Practice (cGMP) rules. Manufacturers must set specifications for identity, purity, strength, composition and contaminant limits, and test or examine products to confirm they're met.
>
> Federal law doesn't generally require independent third-party testing of every batch, or a public Certificate of Analysis (COA) for each batch. Compliance is based on meeting cGMP requirements: documented specifications, quality-control review, testing and supplier verification.
>
> Our products are made by established partners who follow these quality-control processes. We don't routinely provide third-party COAs for every batch, but we understand some customers value extra documentation, and we're looking at ways to improve transparency as we grow.
>
> Kind regards,
> Customer Service Team

#### VB | Returns – COA Request – 25% Retention Offer
Used in: `VB-RTN-06 S2` · Subject: keep thread · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for getting back to us. I understand why this documentation matters to you.
>
> We're working on getting a batch-specific third-party COA for this product, but we can't provide it yet. Since you'd prefer to see it before continuing, we'd like to offer a **25% refund** as a courtesy, and you keep the product.
>
> Let me know if you'd like to accept, and I'll process it right away.
>
> Kind regards,
> Customer Service Team

#### VB | Returns – COA Request – 35% Retention Offer
Used in: `VB-RTN-06 S3` · Subject: keep thread · Snooze 1 day

> Hi [Customer Name],
>
> We understand your concern. While we can't provide a batch-specific third-party COA, we'd like to increase our courtesy offer to a **35% refund** for you to keep the product.
>
> If you'd still prefer to return the unopened bags, we can guide you through our standard return process.
>
> Kind regards,
> Customer Service Team

> ✏️ Removed "This is the highest partial refund we can offer": the 40% rule applies if the customer asks for more.

### 3f. Return instructions (shared)

#### VB | Returns – Standard Return Instructions
Used in: every VB return that's approved · Subject: keep thread

> Hi [Customer Name],
>
> We respect your decision and will go ahead with your return under our standard return policy:
>
> - [Each product / The unopened bag(s)] must be returned in the condition received, with no signs of use, within 7 days of approval.
> - Return shipping is your cost. You can ask for a prepaid return label (usually $8–$12, deducted from your refund) or use your own courier.
> - A processing fee of [fee per item] is deducted from the refund.
>
> You can read our [refund policy here](https://get.vitalbloo.com/policies/refund-policy). Let us know which return method you prefer, and we'll send the instructions.
>
> Kind regards,
> Customer Service Team

#### VB | Returns – Preferred Courier Return Instructions
Used in: after the customer chooses their own courier · Subject: keep thread · Close once logged (Octo follows up)

> Hi [Customer Name],
>
> Thank you for confirming you'll use your own courier. Please send the [unopened bag(s) / return] to:
>
> **VitalBloo – Order [order number]**
> Launch Fulfillment
> 1710 W 1000 N STE 101 – 103, Springville, UT 84663
> +1-801-876-6541
>
> Pack it securely and ship within 7 days of approval with a tracked service. Once shipped, reply with the courier name and tracking number so we can follow it. VitalBloo isn't responsible for damage or loss in transit when you use your own courier.
>
> Kind regards,
> Customer Service Team

---

## 4. TrueHealthic (TH)

**Policy:** TH ships from an international warehouse, so **we don't ask for products back**. Instead of a return, the customer keeps the item and we refund it minus the **processing fee: $5 per item, $4 each for 2 or more**. Full refund with nothing deducted only when it's our fault (see [DMG / WRG](README.md)). **Money-back guarantee (MBG):** within 60 days of delivery, and it covers **only the bags they finished** (60 days ≈ 2 bags). Unopened bags are always refunded minus $4 each, kept. Policy: truehealthic.com/policies/refund-policy

> ⚠️ Never name the supplier or the country. Say "international warehouse" only if the customer asks where it shipped from.

| Customer says | Go to |
|---|---|
| Not working / MBG | [4a](#4a-not-effective--mbg) |
| Medical reason (e.g. doctor said stop) | [4b](#4b-medical-contraindication) |
| Wants a COA / third-party test | [4c](#4c-coa--third-party-test) |
| Upset it shipped from abroad | Use [XY \| Delivery – In Transit – International](delivery.md) → then the ladder in 4a |
| Felt unwell after taking it | [4e](#4e-adverse-reaction) |
| Last step, any reason | [4d Keep With Processing Fee](#4d-last-step--keep-with-processing-fee) |

### 4a. Not effective / MBG

```mermaid
flowchart TD
  A[Not working / MBG] --> ED[Educate + ask usage + photo of all bags]
  ED --> U{Photo shows}
  U -- Part used, under ~2 bags --> P25[25%] -->|no| P35[35%] -->|asks more| F40[AB 40% Final Offer] -->|no| UO[Partly Used – Unopened Refund Less Fee]
  P35 -->|no| UO
  U -- About 2 bags or more finished --> FB[MBG – Free Bag Offer]
  FB -->|declines, wants refund| CB[MBG – Consumed Refund + Unopened Less Fee]
```

#### TH | Returns – Not Effective – Educate + Usage Questions
Used in: `XY-RTN-03 TH1` · Subject: `TrueHealthic Order [order number] - Return Request`

> Hi [Customer Name],
>
> Thank you for reaching out. [INSERT PERSONALIZED ACKNOWLEDGEMENT].
>
> Here's some helpful context on how methylene blue works:
>
> - **It works at the cellular level.** Unlike stimulants you feel right away, methylene blue supports mitochondrial function, the energy-producing process in your cells, so effects are gradual and build over time.
> - **Results vary.** Metabolism, sleep, stress, hydration and overall health all play a part. Some people notice changes within a few weeks; others take longer.
> - **Consistency is key.** Most people who report results took it consistently for at least 4–6 weeks.
>
> To help us understand your experience:
>
> - How long have you been taking it, and how many [bags/bottles] have you fully finished?
> - How many are still unopened?
> - Could you send a clear photo of the products you have now?
>
> We look forward to hearing more.
>
> Kind regards,
> Customer Service Team

#### TH | Returns – Request Photo
Used in: `XY-RTN-03 TH1` when no photo came back · Subject: keep thread

> Hi [Customer Name],
>
> Thank you for sharing more about your concern. I want to help in any way I can within our guidelines.
>
> To move forward, could you send a clear photo of all the [bags/bottles] you have, finished and unopened? Once we receive it, we'll review your request and update you.
>
> Kind regards,
> Customer Service Team

#### WE | Returns – Not Working – Acknowledge + 25%
Used in: `XY-RTN-03 WE1` · Subject: `Wellvi Order [order number] - Return Request` · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for letting us know, and I'm sorry it hasn't worked the way you hoped. [INSERT PERSONALIZED ACKNOWLEDGEMENT].
>
> Supplements work differently for everyone. Many of our customers notice a difference, but routine, sleep, diet and overall health all play a part, and results can take time to build. That it hasn't worked for you yet doesn't mean anything is wrong with the product.
>
> Could you tell me how long you've been taking it, and how many [items] you've finished and still have unopened?
>
> In the meantime, we'd like to offer a **25% refund** on your order. You keep the product, and nothing needs to be sent back.
>
> Let me know if you'd like to go ahead, and I'll request it right away.
>
> Kind regards,
> Customer Service Team

#### WE | Returns – Partly Used – Unopened Refund Less Fee
Used in: `XY-RTN-03 WE3` (part used, offers declined) · Subject: keep thread

> Hi [Customer Name],
>
> I understand it hasn't worked the way you hoped, and I'm sorry about that.
>
> You don't need to send anything back: you can keep the bottles. We'll refund the **[number] unopened bottle(s)** minus a **processing fee of $4 per item**. Opened bottles aren't refunded.
>
> Let me know if you'd like to go ahead, and I'll request it right away.
>
> Kind regards,
> Customer Service Team
#### TH | Returns – Not Effective – 25% Refund Offer
Used in: `XY-RTN-03 TH2` (part used) · Subject: keep thread · Snooze 1 day

> Hi [Customer Name],
>
> [INSERT PERSONALIZED ACKNOWLEDGEMENT].
>
> Based on what you shared, we recommend giving it more time to complete the recommended period of consistent use before deciding whether it works for you.
>
> To support you while you do, we can offer a **25% refund** on your order. You keep the product, and nothing needs to be sent back.
>
> Let us know if you'd like to accept, and we'll submit the refund right away.
>
> Kind regards,
> Customer Service Team

#### TH | Returns – Not Effective – 35% Refund Offer
Used in: `XY-RTN-03 TH2` (part used, 25% declined) · Subject: keep thread · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for getting back to us. I understand the 25% refund doesn't fully address your concern.
>
> I checked with our internal team, and we've been approved to increase our offer to a **35% refund** on your entire order. You keep the product, and nothing needs to be sent back.
>
> Let me know, and I'll request it right away.
>
> Kind regards,
> Customer Service Team

Declined → [Partly Used – Unopened Refund Less Fee](#th--returns--partly-used--unopened-refund-less-fee). Asks for more first → [AB | Returns – 40% Final Offer](#ab--returns--40-final-offer).

#### TH | Returns – Partly Used – Unopened Refund Less Fee
Used in: `XY-RTN-03 TH3` (part used, offers declined) · Subject: keep thread

> Hi [Customer Name],
>
> I understand it hasn't worked the way you hoped. From what you shared, you haven't had the full time with it yet: results build over about 60 days of daily use, roughly 2 [bags/bottles].
>
> We'd normally ask for unopened items to be sent back, but to save you the hassle, you can keep them. We'll refund the **[number] unopened [bags/bottles]** minus a **processing fee of $5 per item ($4 each for 2 or more)**. Opened [bags/bottles] aren't covered, since the money-back guarantee applies to product used over the full period.
>
> Let me know if you'd like to go ahead, and I'll request it right away.
>
> Kind regards,
> Customer Service Team

#### TH | Returns – MBG – Free Bag Offer
Used in: `XY-RTN-03 TH4` (about 2 bags or more finished) · Subject: keep thread · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for the photos, and for giving it a real try. I'm sorry it hasn't made the difference you hoped for.
>
> Results vary from person to person: metabolism, sleep, stress and overall health all play a part, and some people need a little longer before they notice a change. If you'd like to keep going, we'd be happy to send you **one more [bag/bottle] free of charge**.
>
> Let me know if you'd like it, and I'll arrange it.
>
> Kind regards,
> Customer Service Team

#### TH | Returns – MBG – Consumed Refund + Unopened Keep With Fee
Used in: `XY-RTN-03 TH5` (free bag declined, still wants a refund) · Subject: keep thread

> Hi [Customer Name],
>
> I understand, and I'm sorry it didn't work for you.
>
> Our money-back guarantee covers the product you used, since it's there to take the risk out of trying it. We'll go ahead and request a **full refund for the [number] [bags/bottles] you finished**.
>
> [Unopened items: For the unopened [bags/bottles], you don't need to send anything back. We'll refund them minus a processing fee of $5 per item ($4 each for 2 or more), and you can keep them.]
>
> We'll send a confirmation once it's completed.
>
> Kind regards,
> Customer Service Team

> ✏️ No "overseas warehouse" or return postage: TH items aren't shipped back.

### 4b. Medical contraindication

#### TH | Returns – Medical Contraindication – Policy
Used in: `TH-RTN-02 S1` · Subject: `TrueHealthic Order [order number] - Return Request`

> Hi [Customer Name],
>
> Thank you for letting us know. Your health and safety come first, and I completely understand wanting to be cautious after medical advice.
>
> As our website notes, we always recommend checking with a healthcare professional before buying or starting any new supplement. Medical contraindications vary from person to person and aren't a product defect, so they aren't covered by our return or performance guarantee.
>
> I understand this may not be the outcome you hoped for. If you have any other questions, I'm here to help.
>
> Kind regards,
> Customer Service Team

#### TH | Returns – Medical Contraindication – 15% Courtesy Refund
Used in: `TH-RTN-02 S2` · Subject: keep thread

> Hi [Customer Name],
>
> I understand your frustration, and we never want this to feel dismissive, especially where health is involved.
>
> Medical contraindications aren't covered by our return or performance guarantee, but I asked our internal team whether we could make an exception. I've been authorized to offer a **one-time 15% courtesy refund**.
>
> This is our best offer for this situation, as we can't approve a full refund on consumable products for medical reasons. Let me know if you'd like to go ahead.
>
> Kind regards,
> Customer Service Team

### 4c. COA / third-party test

#### TH | Returns – COA Request – 25% Refund Offer
Used in: `TH-RTN-03 S1` · Subject: `TrueHealthic Order [order number] - Product Question`

> Hi [Customer Name],
>
> Thank you for sharing your concerns. When it's something you're putting in your body, you want to feel fully confident.
>
> Dietary supplements in the US are regulated differently from pharmaceutical drugs, and independent third-party batch COAs aren't a regulatory requirement. Our products are made in facilities that follow FDA dietary supplement Good Manufacturing Practice standards, with quality checks before release.
>
> We can't provide a batch-specific third-party COA for this product right now, and we respect that you may prefer that paperwork before continuing. As a courtesy, we'd like to offer a **25% refund**, and you keep the product.
>
> Let us know how you'd like to proceed.
>
> Kind regards,
> Customer Service Team

#### TH | Returns – COA Request – 35% or Keep With Fee
Used in: `TH-RTN-03 S2` · Subject: keep thread · Snooze 1 day

> Hi [Customer Name],
>
> [INSERT PERSONALIZED ACKNOWLEDGEMENT]. I completely understand not feeling confident about the product.
>
> We'd like to make this easy for you, so here are two options:
>
> - **Option 1:** Keep the items and we'll increase your courtesy refund to **35%** of your order total.
> - **Option 2:** We refund the items minus our processing fee ($5 per item, $4 each for 2 or more), as in our [refund policy](https://truehealthic.com/policies/refund-policy). You don't need to send anything back.
>
> Just let us know which feels right, and we'll take care of it promptly.
>
> Kind regards,
> Customer Service Team

#### TH | Returns – COA Request – 40% Final or Keep With Fee
Used in: `TH-RTN-03 S3` when the customer asks for a full refund · Subject: keep thread

> Hi [Customer Name],
>
> [INSERT PERSONALIZED ACKNOWLEDGEMENT]. I understand you're asking for a full refund.
>
> Since there isn't a defect or issue with the product itself, we can't process a full refund outside our return policy. As a small business, we balance production, shipping and support costs to keep prices fair, so we apply our policies consistently.
>
> As our final offer, we can process a **40% refund** and you keep the product. Or, under our standard policy, we refund the items minus the processing fee ($5 per item, $4 each for 2 or more), and you don't need to send anything back.
>
> Let me know which option works best for you, and I'll take care of it right away.
>
> Kind regards,
> Customer Service Team

### 4e. Adverse reaction

Stop-use advice first. **Report to the supplier first** (TH ticket in #cs-xy-requests with the details and batch photo), then decide.

#### TH | Returns – Adverse Reaction – Information Request
Used in: `TH-RTN-04 S1` · Subject: `TrueHealthic Order [order number] - Product Concern` · Snooze 1 day

> Hi [Customer Name],
>
> I'm really sorry you felt unwell after taking the product, and thank you for letting us know. Your health and safety come first.
>
> As a precaution, please stop using the product and follow your healthcare provider's advice. We can't give medical advice, but we want to document your experience properly and review it with the right team. Could you share:
>
> - How many [gummies / drops] you took, and roughly when
> - Whether you were taking other supplements or medications at the same time
> - When the symptoms started and what you experienced
> - How many items are opened and how many are unopened
> - A clear photo of the batch or lot code on the back of the packaging
>
> Once we have this, we'll pass it to our quality and manufacturing partners for review.
>
> Kind regards,
> Customer Service Team

#### TH | Returns – Adverse Reaction – Full Refund
Used in: `TH-RTN-04 S2` (strong reaction, after the supplier report) · Subject: keep thread

> Hi [Customer Name],
>
> Thank you for your patience while we reviewed your information with our quality and manufacturing partners.
>
> Given your experience, we've processed a **full refund** for your order. You don't need to send anything back; please dispose of any remaining product.
>
> The refund usually shows on our end within 2–3 business days, and your bank may take a few more days.
>
> Kind regards,
> Customer Service Team

#### TH | Returns – Mild Reaction – Unopened Keep With Fee
Used in: `TH-RTN-04` and Wellvi (mild or unclear reaction, refund asked, after the lot number and photo) · Subject: keep thread

> Hi [Customer Name],
>
> Thank you for sending the lot number and photo. I've logged them with our quality team so they can review that batch.
>
> Since you'd prefer not to continue, we'll refund the **unopened** items, and you don't need to send anything back. I've processed $[amount], which is the price of the [number] unopened item(s) minus a processing fee of $5 per item ($4 each for 2 or more). It usually shows within 3–5 business days, depending on your bank.
>
> I hope you feel better soon. If there's anything else we can do, just reply here.
>
> Kind regards,
> Customer Service Team

> **By what the customer asks:** mentions a mild or unclear reaction only → [Reaction – Mentioned Only](#ab--returns--reaction--mentioned-only). Mild or unclear and asks for a refund → lot number + photo → **Mild Reaction – Unopened Keep With Fee** (consumed items aren't refunded). Severe or clear → supplier report → **Adverse Reaction – Full Refund**.

### 4d. Last step – keep with processing fee

#### TH | Returns – Keep With Processing Fee
Used in: last step of any TH return ladder · Subject: keep thread

> Hi [Customer Name],
>
> We respect your decision. Under our [refund policy](https://truehealthic.com/policies/refund-policy), we'll refund your order minus a **processing fee of $5 per item ($4 each for 2 or more)**. You don't need to send anything back, and you can keep or dispose of the product.
>
> Once processed, the refund usually takes 2–3 business days to show on our end, and your bank may take a few more days.
>
> Kind regards,
> Customer Service Team

Then **AB | Returns – Refund Processed – No Return Needed** once it's done.

---

## 5. XinYou brands (XY)

Hematos (HT), Hemaros (HR), Hemaris (HI), Karmi (KA) and Wellvi (WE). TrueHealthic uses section 4 for its supplement templates, with the same paths. **No ship-back on any path:** the customer always keeps the item. Decide by **why** they want a refund:

| Why | Path |
|---|---|
| **A. Not as advertised** (not magnetic, "fake", not what the ad showed) | Educate → 25% (apology for the confusion) → 35% (new angle) → **full refund, keep it, no fee**, no approval |
| **B. Preference** (size, doesn't like it, changed mind, Karmi "no luck", supplement not working yet) | 25% → 35% → 40% if they ask for more → **keep it, refund minus $4 per item** (TrueHealthic: $5 for 1 item, $4 each for 2+) |
| **C. Cites the refund policy or money-back guarantee within the window** | **Full refund, keep it, no fee** |
| **D. High risk** (Level 3) | Full refund, no offers ([Escalation](escalation.md)) |
| Bracelet skin reaction | Refund minus $4 per item, keep it |
| Damaged, wrong or missing | Not a return: `DMG` / `WRG` |

**Windows from delivery:** HT / HR / HI 99 days · KA 90 days · TH 60 days · WE (Wellvi) 30 days. Past the window: path B only.

**Fee:** $4 per item, every item, including free and bundle items. Complains about the fee → ask in #cs-general to waive 1–2 fees (e.g. the free item in Buy 2 Get 1).

**Refunds:** submit the CS Order Request; request it from XinYou in the supplier thread when the case is one XinYou covers. **California:** start at 35%.

**Never say** the supplier or the country. Never claim a medical, physical or financial result (no testosterone, circulation, "brings money").

### 5a. Not as advertised (path A)

#### HT | Returns – Not As Advertised – Educate + 25%
Used in: `XY-RTN-01 S1` (Hematos, Hemaros, Hemaris: "not magnetic", "fake", old ads) · Subject: `[Brand] Order [order number] - Your Bracelet` · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for reaching out, and I understand why you have questions, especially if you ordered after seeing our earlier ads showing magnetic demonstrations.
>
> I want to be upfront with you. Those earlier ads featured a previous version of the bracelet. We've since moved to **natural hematite**, which is non-magnetic, so it won't attract objects like spoons or paperclips, and the magnetic demonstrations in older ads no longer apply to the bracelet we ship today.
>
> Our current bracelet is designed as an everyday accessory. Hematite has long been associated with strength, grounding, confidence and resilience.
>
> I'm sorry for the confusion our earlier ads caused. As an apology, I'd like to refund **25%** of your order, $[amount], back to your original payment method, and you keep the bracelet.
>
> Just reply to confirm, and I'll process it right away.
>
> Kind regards,
> Customer Service Team

#### HT | Returns – Not As Advertised – 35%
Used in: `XY-RTN-01 S2` · Subject: keep thread · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for getting back to me. I understand your disappointment, and I'm sorry the bracelet isn't what you expected from the earlier ads.
>
> You bought it based on what you saw, and that matters to us. To make this right, I'd like to increase your refund to **35%**, $[amount], and you keep the bracelet.
>
> Please let me know if that works for you. If it doesn't, tell me what would feel fair, and I'll do my best to find a solution.
>
> Kind regards,
> Customer Service Team

Declined or still insisting → **Not As Advertised – Full Refund**.

#### XY | Returns – Not As Advertised – Full Refund
Used in: `XY-RTN-01 S3` (path A after 35%), and path C (guarantee within the window; not TrueHealthic) · Subject: keep thread · Close

> Hi [Customer Name],
>
> Thank you for your patience, and I'm sorry again that your order wasn't what you expected.
>
> [Path A: Since the product didn't match what you saw when you ordered,] [Path C: As you're within our [99 / 90 / 60 / 30]-day guarantee,] I've processed a **full refund** of $[amount] to your original payment method. You don't need to send anything back; please keep the [bracelet / item].
>
> It usually shows within 3–5 business days, depending on your bank. [VIP: I've also canceled your membership, so there will be no further charges.]
>
> Kind regards,
> Customer Service Team

### 5b. Preference (path B)

#### KA | Returns – Results Concern – Educate + 25%
Used in: `XY-RTN-02 S1` (Karmi: "didn't bring me money / luck") · Subject: `Karmi Order [order number] - Your Bracelet` · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for reaching out, and for being honest with us about your experience. I completely understand: when you buy something with hope, it's disappointing when you don't see the change you were looking for.
>
> The Abundance Bracelet is designed as a daily intention piece. Citrine, green aventurine and African turquoise have long been associated with abundance, luck and protection, and many of our customers wear it as a reminder to stay open to new opportunities. Everyone's experience is personal, though, and it isn't meant to guarantee a specific financial result. I'm sorry if that wasn't clear when you ordered.
>
> We'd love for you to keep it, so I'd like to offer a **25% refund**, $[amount], back to your original payment method. You don't need to send anything back.
>
> Just reply to confirm, and I'll process it right away.
>
> Kind regards,
> Customer Service Team

#### WE | Returns – Sale Item – Policy Decline
Used in: `XY-RTN-02 WS1` (Wellvi sale, promotional or free item, changed their mind) · Subject: keep thread · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for reaching out, and I understand this isn't the answer you were hoping for.
>
> Your order was a [sale / promotional] purchase, and under our [refund policy](https://get.trywellvi.com/policies/refund-policy), sale, promotional and free items aren't eligible for a return or refund. That's part of what lets us offer those prices.
>
> If there's anything about the product itself that isn't right, let me know and I'll look into it right away.
>
> Kind regards,
> Customer Service Team

#### XY | Returns – Preference – 25% Keep-It Offer
Used in: `XY-RTN-02 S1` (size, doesn't like it, changed mind, supplement not working yet) · Subject: `[Brand] Order [order number] - Return Request` · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for reaching out. [Acknowledge their reason in their words.]
>
> [One short paragraph that answers the reason: e.g. size: the bracelet is a stretch band made to fit most wrists from 7.5 to 8.5 inches; supplement: most customers notice a difference after [X] weeks of daily use.]
>
> Returning it to our international warehouse would cost you more in shipping than it's worth, so I'd like to offer an easier option: keep it, and I'll refund **25%**, $[amount], to your original payment method.
>
> Just reply to confirm, and I'll process it right away.
>
> Kind regards,
> Customer Service Team

#### XY | Returns – Preference – 35% Keep-It Offer
Used in: `XY-RTN-02 S2` (all XY brands, Karmi included) · Subject: keep thread · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for getting back to me, and I appreciate you giving us the chance to make this right.
>
> I've looked at your order again, and I'd like to increase the refund to **35%**, $[amount], while you keep the [item]. There's nothing to send back and nothing else you need to do.
>
> Please let me know if that works for you.
>
> Kind regards,
> Customer Service Team

Asks for more → [40% Final Offer](#ab--returns--40-final-offer). Declined → **Keep It – Refund Less Processing Fee**.

#### XY | Returns – Keep It – Refund Less Processing Fee
Used in: `XY-RTN-02` last step · Subject: keep thread

> Hi [Customer Name],
>
> Thank you for letting me know, and I'm happy to help with your return.
>
> To save you the trouble and cost of shipping it back, there's no need to return anything. You're welcome to keep the [item], and we'll refund your order minus a processing fee of $4 per item, so $[amount] back to your original payment method.
>
> Once you confirm, I'll process it. It usually shows within 3–5 business days, depending on your bank.
>
> Kind regards,
> Customer Service Team

### 5c. Bracelet skin reaction

#### XY | Returns – Bracelet Skin Reaction – Refund Less Fee
Used in: `XY-RTN` (Hematos, Hemaros, Hemaris, Karmi: skin irritation from wearing) · Subject: keep thread

> Hi [Customer Name],
>
> I'm sorry to hear the bracelet irritated your skin, and thank you for letting us know. Please stop wearing it, and if the irritation doesn't settle, check with a healthcare provider.
>
> We'll take care of this for you. There's no need to send it back: I've processed a refund of $[amount], which is your order minus a $4 processing fee per item. It usually shows within 3–5 business days, depending on your bank.
>
> I hope your skin feels better soon.
>
> Kind regards,
> Customer Service Team

