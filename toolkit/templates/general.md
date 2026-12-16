# General templates (`GEN`)

> **Start here**
>
> | Situation | Go to |
> |---|---|
> | Waiting on the customer: follow-up, closing | [1. Follow-up and closing](#1-follow-up-and-closing) |
> | Can't find the order / email doesn't match | [2. Verification](#2-verification) |
> | Order isn't ours (scam site, fake email) | [2. Verification](#2-verification) → Not Our Order |
> | Discount code: wants one / didn't work | [3. Discounts](#3-discounts) |
> | Charged for shipping on a free-shipping order | [3. Discounts](#3-discounts) → Free Shipping |
> | Can't pay / statement shows another name | [4. Payment](#4-payment) |
> | Just "hi", no question yet | [5. Openers](#5-openers) |

---

## 1. Follow-up and closing

**Rule:** one follow-up, 1 day after the last reply (snooze 1 day). Still no answer the next day → closing message, internal note, close.

#### AB | General – Follow-Up
Used in: every path, waiting on the customer · Subject: keep thread · Snooze 1 day

> Hi [Customer Name],
>
> I'm following up on my last message. [Restate what you need, e.g. Could you confirm the size for your exchange? / Could you send a photo of the item?]
>
> As soon as I hear back, I'll take care of the rest.
>
> Kind regards,
> Customer Service Team

> ✏️ Now restates what's needed (as the MA playbook follow-up does), instead of "check if you had the chance to review it".

#### AB | General – Unresponsive – Closing Ticket
Used in: every path, no reply after the follow-up · Subject: keep thread · Close

> Hi [Customer Name],
>
> We haven't heard back from you, so we've closed this ticket for now. You can reopen it anytime by replying to this email with [the information we asked for], and we'll pick up right where we left off.
>
> Kind regards,
> Customer Service Team

Internal note: "Customer unresponsive after follow-up. Closed."

## 2. Verification

#### AB | General – Order Verification
Used in: `*-GEN-07 S1` (order not found, or the email doesn't match checkout) · Subject: `[Brand] - Order Lookup` · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for reaching out. [INSERT PERSONALIZED ACKNOWLEDGEMENT]. I couldn't find an order with the details you sent, [and the email you're writing from doesn't match the one used at checkout,] so I'd like to look into it properly. Could you send:
>
> - Your full name, as it appears on the shipping or billing details
> - The shipping or billing address
> - The phone number used at checkout
> - Any other email you might have used (for example a work email)
> - The order number, if you have it
> - The last 4 digits of the card used
> - A screenshot of the charge on your statement (feel free to crop or black out anything unrelated)
>
> Once we have these, we'll find your order and take the next step.
>
> Kind regards,
> Customer Service Team

> ✏️ Merges "General | Order Verification" and "Customer Verification" with the VB version.

#### AB | General – Not Our Order
Used in: `*-GEN-07 S2` (still no match after verification, or a screenshot from another site) · Subject: keep thread · Close

> Hi [Customer Name],
>
> Thank you for the extra details. After a careful review, we couldn't find any order with your details in our system.
>
> [Screenshot provided: The website in your screenshot isn't affiliated with [Brand] and may be fraudulent.]
>
> If your confirmation email came from any address other than our official one, it wasn't sent by us. Our official contacts are:
>
> - Email: **[support@brand.com]**
> - Website: **[brand website]**
>
> Since we couldn't verify the order, we strongly recommend contacting your bank or card provider as soon as possible to report the charge and file a dispute. They can investigate and protect your account.
>
> We're sorry this happened to you.
>
> Kind regards,
> Customer Service Team

## 3. Discounts

| Brand | Welcome code |
|---|---|
| Mamafique | `MAMA10` (10% off) |
| TrueHealthic, VitalBloo | `WELCOME10` (10% off) |
| Other brands | Check the brand page before sending |

#### AB | General – Discount Code Request
Used in: `*-GEN-08` · Subject: `[Brand] - Discount Code` · Close

> Hi [Customer Name],
>
> Thank you for reaching out! You can use the code **[code]** at checkout for **10% off** your order. Enter it in the discount field before you pay.
>
> If you have any trouble applying it, just reply and we'll help.
>
> Kind regards,
> Customer Service Team

> ✏️ Merges "General | Discount Code Request" and "10% Disount".

#### AB | General – Discount Code Not Working
Used in: `*-GEN-08` · Subject: `[Brand] - Discount Code` · Snooze 1 day (if not ordered yet)

> Hi [Customer Name],
>
> Thank you for letting us know about the discount code.
>
> [Not ordered yet: Please go ahead and place your order as usual. Once it's done, reply with your order number and we'll refund the 10% to honor the discount.]
> [Already ordered: To honor the discount that didn't apply at checkout, I've submitted a **10% refund** on your order. It usually shows within 3–5 business days, depending on your bank.]
>
> Kind regards,
> Customer Service Team

Order placed afterwards → refund 10% → [AB | Refund – Discount Code Refund – WELCOME10](returns.md).

#### AB | General – Free Shipping Charged
Used in: `*-GEN-08` (order qualified for free shipping but was charged) · Subject: keep thread · Close

> Hi [Customer Name],
>
> Thank you for pointing this out. I've checked your order, and it does qualify for free shipping, so I've submitted a refund of the shipping charge. It usually shows within 3–5 business days, depending on your bank.
>
> Kind regards,
> Customer Service Team

## 4. Payment

#### AB | General – Payment Not Going Through
Used in: `*-GEN-09` · Subject: `[Brand] - Payment Help` · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for letting us know. We accept most major cards, plus Google Pay and Apple Pay, and there are no known issues with our checkout right now.
>
> We suggest checking with your bank or card provider in case something is blocking the payment. If it still doesn't work, reply with the details below and we'll send you an invoice to pay instead:
>
> - Full name
> - Shipping address
> - Email address
> - Phone number
> - The items and quantities you'd like
>
> Kind regards,
> Customer Service Team

#### TH | General – Statement Shows Mamafique
Used in: outbound, when TH orders are billed under Mamafique · Subject: `Quick Update About Your Recent TrueHealthic Order`

> Hi [Customer Name],
>
> Steve here from the TrueHealthic team. Thank you so much for your recent order; we're already getting it ready for you!
>
> We wanted to let you know that the charge on your bank or card statement may show **Mamafique** instead of TrueHealthic. Both brands are part of the same company, and some order batches are billed through a shared payment system.
>
> Your order is 100% valid and nothing has changed with what you bought. We'll send your tracking number once it ships.
>
> If you have any questions, just reply to this email and we'll take care of you.
>
> Warmly,
> Steve
> The TrueHealthic Team

Customer asks about the charge later → same explanation, in the thread.

## 5. Openers

#### AB | General – How Can I Help
Used in: message with no question (e.g. "hi") · Subject: keep thread · Snooze 1 day

> Hi [Customer Name]!
>
> Thanks for reaching out. How can I help you today? If it's about an order, please include your order number so I can look it up right away.
>
> Kind regards,
> Customer Service Team

Holding replies ("I'm checking and will get back to you shortly") are the **QR – 1 / 2 / 3** quick responses. Keep them for live chat and SMS; on email, reply with the answer instead.

---

