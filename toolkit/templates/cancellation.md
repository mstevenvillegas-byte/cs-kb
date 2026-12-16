# Cancellation templates (`CXL`)

> **Start here:** check the order status, then jump to that section.
>
> | Order status | Go to |
> |---|---|
> | Not shipped yet | [1. Unfulfilled](#1-unfulfilled) |
> | **VB only:** SO – New / Released in Deposco | [2. VB – SO New / Released](#2-vb-only--so-new--released) |
> | Shipped, in transit (label or tracking exists; VB: SO – Complete) | [3. Shipped](#3-shipped) |
> | Already delivered | Not a cancellation: use [Returns](returns.md) |
>
> Templates used at any status (ask for reason, 40% counter-offer, offer accepted) are in [4. Any status](#4-any-status).

**Rules on every offer**
- **Understand first.** No reason given yet? Send **Ask for Reason** ([section 4](#4-any-status)). Check earlier offers on the ticket before making a new one.
- **Each offer is a new angle.** Tie it to the customer's reason; don't just repeat a bigger number ([Tone guide](TONE.md#offering)).
- **Not shipped:** 25% → 35% → cancel. **Duplicate or ordered by mistake:** start at 35%.
- **Shipped, in transit (all brands):** can't cancel or intercept → 25% → 35% → 40% if they ask for more → **50% final** (no approval) → refuse delivery or return.
- **40% rule:** the customer asks for **more than the current offer** → **40% Counter-Offer**. A plain "no" moves to the next step. Not shipped and above 40%: Agent Form in #cs-general (Goodwill Approval).
- **No offers:** medical reason or miscarriage → straight to cancel.
- **High risk, by level** (see [Escalation](escalation.md)):
  - **Level 1, keep handling:** threatens a bad review on social media → offers as normal.
  - **Level 2, ask:** vague threat ("I'll post this online") → post in #cs-general for a decision.
  - **Level 3, full refund:** bank dispute or chargeback (threatened or filed), BBB, regulator, lawyer, false-advertising report → full refund, no offers, no approval. Request type **ESC/HR**.
- **California:** one 35% offer only.
- **Snooze 1 day after every offer.** One follow-up. Still no reply: **not shipped → honor the cancel**; shipped → close with the offer left open.
- **Amounts:** per item for add-ons, order total for whole order and duplicates. Always show dollars.

**What "unfulfilled" and "shipped" mean per route**

| Route | Unfulfilled | Shipped |
|---|---|---|
| MA leggings (ShiptQuick) | Unfulfilled in Shopify and ShipHero | Fulfilled / tracking |
| MA Zendrop items | Not yet processed in Zendrop | Fulfilled / tracking |
| VB (Launch Fulfillment) | Unfulfilled, or CO – Review / Sourced | SO – Complete |
| XinYou brands | Unfulfilled, supplier hasn't shipped | Fulfilled / tracking |

---

## 1. Unfulfilled

```mermaid
flowchart LR
  A{What to cancel?} -- Whole order --> W25[25%] -->|no| W35[35%] -->|no| C[Cancelled]
  A -- Add-on items --> A25[25%] -->|no| A35[35%] -->|no| AC[Add-on Cancelled]
  A -- Duplicate / mistake --> D35[35%] -->|no| C
  W25 & W35 & A25 & A35 & D35 -->|yes| ACC[Retention Accepted]
```

**Needs the fulfillment team to confirm?** (MA Zendrop paid in the app or with tracking → /ZD Ticket · XinYou → supplier) Send **Request Sent to Fulfillment Team** first, then the Cancelled template once they confirm.

### 1a. Whole order

#### AB | Cancellation – Whole Order – Unfulfilled – 25% Retention Offer
Used in: `*-CXL-01 S2` · Subject: `[Brand] Order [order number] - Cancellation Request` · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for reaching out about your order [order number]. [Acknowledge their reason in their words, e.g. "I understand you're not sure the [product] is the right fit for you yet."]
>
> Your order hasn't shipped yet, so I can still cancel it for you. Before I do, I'd like to offer another option: if you'd like to give it a try, I can take **25% off** your order. You would pay [Discounted Order Total] instead of [Original Order Total], and it would ship out as planned.
>
> There's no obligation. Just let me know which you'd prefer, and I'll take care of it right away.
>
> Kind regards,
> Customer Service Team

#### AB | Cancellation – Whole Order – Unfulfilled – 35% Retention Offer
Used in: `*-CXL-01 S3` · Subject: keep thread · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for getting back to us, and I appreciate you letting me know.
>
> [Answer anything new they raised, e.g. a product question, in one short paragraph.]
>
> Before I go ahead with the cancellation, I'd like to make it a little easier to try. I can increase the discount to **35%**, which brings your order to [Discounted Order Total], a refund of [Refund Amount]. [Optional, one line on why it's worth trying: what most customers notice, or how it fits their reason.]
>
> If you'd still prefer to cancel, that's completely fine. Just reply and I'll process it and confirm the refund.
>
> Kind regards,
> Customer Service Team

#### AB | Cancellation – Whole Order – Cancelled
Used in: `*-CXL-01` and `*-CXL-05` last step · Subject: keep thread

> Hi [Customer Name],
>
> Thank you for confirming. [One line acknowledging their decision or follow-up.]
>
> Here's what I've done:
> - Canceled [your order / order [order number]]
> - Refunded [Refund Amount] to your original payment method
>
> Depending on your bank, it can take 3–5 business days to show in your account.
>
> If there's anything else I can help with, just reply to this email.
>
> Kind regards,
> Customer Service Team

### 1b. Add-on items

#### AB | Cancellation – Add-on – Unfulfilled – 25% Retention Offer
Used in: `*-CXL-04 S2` · Subject: `[Brand] Order [order number] - Add-on Items` · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for reaching out. I understand you'd like to remove the following item(s) from your order:
>
> [Item Name] × [Quantity]
>
> I can see why they came as a surprise. These were optional add-ons selected at checkout as part of a bundle offer, at a lower price than buying them separately, and add-ons don't show on the order confirmation email.
>
> The item(s) haven't shipped yet, so I can still remove them. If you'd like to keep them instead, I can take **25% off**, so you'd pay [Discounted Amount per Item] per item instead of [Original Amount per Item].
>
> Just let me know which you'd prefer, and I'll take care of it right away.
>
> Kind regards,
> Customer Service Team

#### AB | Cancellation – Add-on – Unfulfilled – 35% Retention Offer
Used in: `*-CXL-04 S3` · Subject: keep thread · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for getting back to us.
>
> Before I remove the item(s), I'd like to offer one more option. Since they're already packed with your order at the bundle price, I can increase the discount to **35%** if you'd like to keep them. That's a refund of [Refund Amount].
>
> If you'd still prefer to remove them, just reply and I'll update your order and process the refund.
>
> Kind regards,
> Customer Service Team

#### AB | Cancellation – Add-on – Cancelled
Used in: `*-CXL-04` last step · Subject: keep thread

> Hi [Customer Name],
>
> Thank you for confirming. Here's what I've done:
> - Removed [Item Name] × [Quantity] from your order
> - Refunded [Refund Amount] to your original payment method
>
> Depending on your bank, it can take 3–5 business days to show in your account.
>
> The rest of your order has been released for processing, and you'll receive a shipping confirmation email with tracking once it ships.
>
> Kind regards,
> Customer Service Team

### 1c. Duplicate order / ordered by mistake (start at 35%)

#### AB | Cancellation – Duplicate – Unfulfilled – 35% Retention Offer
Used in: `*-CXL-05 S2` · Subject: `[Brand] Order [order number] - Cancellation Request` · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for letting us know. I can see the second order [order number], and I understand it wasn't intended.
>
> It hasn't shipped yet, so I can cancel it for you. Before I do: if a second supply would be useful, [e.g. to keep using it without a gap / as a gift], I can take **35% off** this order. You would pay [Discounted Order Total] instead of [Original Order Total].
>
> Just let me know which you'd prefer, and I'll take care of it right away.
>
> Kind regards,
> Customer Service Team

Declined → **Whole Order – Cancelled**.

### 1d. Fulfillment team must confirm

#### AB | Cancellation – Request Sent to Fulfillment Team
Used in: unfulfilled cancel on MA Zendrop or XinYou routes · Subject: keep thread

> Hi [Customer Name],
>
> Thank you for confirming. I've sent your cancellation request for [your order / the item(s)] to our warehouse team, and I'm keeping an eye on it.
>
> I'll update you as soon as they confirm, along with your refund details.
>
> Kind regards,
> Customer Service Team

Confirmed → **Whole Order – Cancelled** or **Add-on – Cancelled**.

---

## 2. VB only – SO New / Released

The order is in Deposco and being prepared. It can only be canceled if Launch Fulfillment stops it. Request the stop in #cs-vb-lf.

```mermaid
flowchart LR
  A[SO New / Released] --> R[Stop Request Sent] --> L{LF stopped it?}
  L -- Yes --> U[Go to 1. Unfulfilled]
  L -- No, shipped --> S[Go to 3. Shipped]
```

#### VB | Cancellation – SO New / Released – Stop Request Sent
Used in: `VB-CXL-02 S1` (whole, add-on or duplicate) · Subject: `VitalBloo Order [order number] - Cancellation Request`

> Hi [Customer Name],
>
> Thank you for reaching out. [Acknowledge their reason.]
>
> [Add-on only: I understand you'd like to remove the following item(s) from your order: [Item Name] × [Quantity].]
>
> I've checked your order, and our warehouse has already started preparing it. I want to be upfront: at this stage I can't guarantee the cancellation. I've sent an urgent stop request to the warehouse team, and I'll update you as soon as they reply.
>
> [If no reason was given: While I wait for their answer, may I ask what prompted your request? If there's something we can help with, I'd like to know.]
>
> Kind regards,
> Customer Service Team

---

## 3. Shipped

**The process (all brands, order in transit)**
1. **Explain:** apologize, say it **can't be canceled or intercepted** once shipped, give the tracking link and the delivery timeline, and say we're coordinating with the shipping team and monitoring it.
2. **Offer 25%** to keep it → **35%** → **40%** if they ask for more → **50% final** (no approval). Duplicate: start at 35%.
3. **Still declines:** they can **refuse delivery or return it**.
4. **Our fault** (wrong item, damaged, late past the delivery window, our error) → no offers, refund. Use the matching topic (`DMG`, `WRG`, `DLV`). Only complaining about the shipping fee → refund the shipping fee ([Delivery](delivery.md)).

**Delivery timeline to quote:** use the table in [Delivery](delivery.md#7-shipping-times) (e.g. VB 5–7 business days, XinYou brands 8–13 business days after shipping).

> **XinYou brands:** we don't physically accept returns, but still mention return in step 3. When the customer asks to return, the Returns flow (`RTN`) asks them to keep the item with a processing fee instead. Our fault → refund.

```mermaid
flowchart LR
  A[Shipped, in transit] --> F{Our fault?}
  F -- Yes --> R[Refund via DMG / WRG / DLV]
  F -- No --> O25[Can't cancel + 25%] -->|no| O35[35%] -->|asks for more| O40[40%]
  O35 -->|no| O50[50% final]
  O40 -->|no| O50 -->|no| RR[Refuse or Return]
  O25 & O35 & O40 & O50 -->|yes| ACC[Retention Accepted]
```

### 3a. Whole order

#### AB | Cancellation – Whole Order – Shipped – 25% Retention Offer
Used in: `*-CXL-03 S1` · Subject: `[Brand] Order [order number] - Cancellation Request` · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for reaching out. [Acknowledge their reason in their words.]
>
> I'm sorry, but your order has already shipped, so it can no longer be canceled or intercepted. Once a package is with the carrier, we're not able to stop it. You can follow it here: [Tracking Link]. It should arrive within [delivery timeline].
>
> I'm coordinating with our shipping team and will keep an eye on the tracking for you.
>
> Since you wanted to cancel, I'd like to offer another option: if you're open to keeping the order, I can refund **25%**, so you'd pay [Discounted Order Total] instead of [Original Order Total].
>
> Please let me know if that works for you, and I'll process it right away.
>
> Kind regards,
> Customer Service Team

#### AB | Cancellation – Whole Order – Shipped – 35% Retention Offer
Used in: `*-CXL-03 S2` · Subject: keep thread · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for getting back to us. I understand this isn't the answer you were hoping for.
>
> Since your order is already on its way, keeping it saves you the trouble of refusing the package or arranging a return. To make that easier, I can increase your refund to **35%**, which is [Refund Amount] back, and you keep the full order.
>
> If you'd prefer that, just reply and I'll process it right away.
>
> Kind regards,
> Customer Service Team

#### AB | Cancellation – Shipped – 50% Final Offer
Used in: `*-CXL-03`, `*-CXL-04`, `*-CXL-05` (shipped), after 35% or 40% is declined · Subject: keep thread · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for your patience with this, and I appreciate you sticking with the conversation.
>
> I've looked at what more we can do. Since the order can't be stopped and is already on its way to you, I'd like to offer **50% back**, which is [Refund Amount], and you keep [the full order / the item(s)]. This is the best offer we can make, and it saves you the time of refusing or returning the package.
>
> If you'd still prefer not to keep it, I completely understand, and I'll explain your options for refusing the delivery or returning it.
>
> Please let me know how you'd like to proceed.
>
> Kind regards,
> Customer Service Team

### 3b. Add-on items

#### AB | Cancellation – Add-on – Shipped – 25% Retention Offer
Used in: `*-CXL-04` (shipped) S1 · Subject: `[Brand] Order [order number] - Add-on Items` · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for reaching out. I understand you'd like to remove the following item(s) from your order:
>
> [Item Name] × [Quantity]
>
> These were optional add-ons selected at checkout as part of a bundle offer, which is why they didn't show on your confirmation email. I'm sorry for the surprise.
>
> Your order has already shipped, so the item(s) can no longer be removed or intercepted. You can follow it here: [Tracking Link]. It should arrive within [delivery timeline].
>
> If you're open to keeping them, I can refund **25%**, so you'd pay [Discounted Amount per Item] per item instead of [Original Amount per Item].
>
> Please let me know if that works for you, and I'll process it right away.
>
> Kind regards,
> Customer Service Team

#### AB | Cancellation – Add-on – Shipped – 35% Retention Offer
Used in: `*-CXL-04` (shipped) S2 · Subject: keep thread · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for getting back to us.
>
> Since the item(s) are already in the same package as the rest of your order, keeping them saves you from returning part of a shipment. To make that easier, I can increase your refund to **35%**, which is [Refund Amount] back.
>
> If you'd prefer that, just reply and I'll process it right away.
>
> Kind regards,
> Customer Service Team

Declined → **Shipped – 50% Final Offer**.

### 3c. Duplicate order (start at 35%)

#### AB | Cancellation – Duplicate – Shipped – 35% Retention Offer
Used in: `*-CXL-05` (shipped) · Subject: `[Brand] Order [order number] - Cancellation Request` · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for letting us know. I can see the second order [order number], and I understand it wasn't intended. I'm sorry for the trouble.
>
> This order has already shipped, so it can no longer be canceled or intercepted. You can follow it here: [Tracking Link].
>
> If a second supply would be useful, I can refund **35%** so you'd pay [Discounted Order Total] instead of [Original Order Total], and you'd avoid having to refuse or return the package.
>
> Please let me know if that works for you, and I'll process it right away.
>
> Kind regards,
> Customer Service Team

Declined → **Shipped – 50% Final Offer** (40% first if they ask for more).

### 3d. All offers declined

#### AB | Cancellation – Shipped – Refuse Delivery or Return
Used in: `*-CXL-03`, `*-CXL-04`, `*-CXL-05` (shipped) last step · Subject: keep thread · Snooze 5–7 business days

> Hi [Customer Name],
>
> I understand, and thank you for letting me know. Since your order is already on its way, here are your two options:
>
> - **Refuse the package** when it's delivered, and it will be sent back to us.
> - **Accept it and request a return** under our return policy.
>
> [Add-on only: Some couriers don't accept refusing part of a package. If you have to accept it, we'll handle the item(s) through our return process.]
>
> Once you've refused or received the package, just reply here and I'll help with the next steps.
>
> Kind regards,
> Customer Service Team

---

## 4. Any status

#### AB | Cancellation – Ask for Reason
Used in: `*-CXL-01`, `-03`, `-04`, `-05` S1 when no reason is given · Subject: `[Brand] Order [order number] - Cancellation Request`

> Hi [Customer Name],
>
> Thank you for reaching out about your order [order number]. I'm sorry to hear you'd like to cancel.
>
> So I can help in the best way, could you share what made you change your mind? Whether it's the timing, a question about the product or something else, there may be something I can do.
>
> Kind regards,
> Customer Service Team

#### AB | Cancellation – 40% Counter-Offer
Used in: any offer step where the customer asks for more than offered · Subject: keep thread · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for getting back to us, and for telling me what would work for you.
>
> I'm not able to do [the % they asked for], but I don't want to leave it there. I can offer **40% off** your [order / item(s)], which is a refund of [Refund Amount], and you keep [it / them].
>
> If that works for you, just reply and I'll process it right away.
>
> Kind regards,
> Customer Service Team

Not shipped and they ask for more than 40% → Agent Form in #cs-general (Goodwill Approval) before replying. Shipped → **Shipped – 50% Final Offer**.

#### AB | Cancellation – Retention Accepted
Used in: every offer step · Subject: keep thread

> Hi [Customer Name],
>
> Thank you for confirming, and I'm glad we could find an option that works for you.
>
> I've processed your **[25% / 35% / 40% / 50%]** refund of [Refund Amount]. Depending on your bank, it can take 3–5 business days to show in your account.
>
> [Unfulfilled: Your order has been released for processing, and you'll receive a shipping confirmation email with tracking once it ships.]
> [Shipped: You can keep following your order here: [Tracking Link]. I'll keep an eye on it too.]
>
> If there's anything else I can help with, just reply to this email.
>
> Kind regards,
> Customer Service Team

---

## XinYou brands only (`XY`)

#### XY | Cancellation – Destination Not Serviceable
Used in: `XY-CXL` (outbound, supplier can't ship there). Text kept as live in Gorgias. Reviewed with the Address batch.

---

