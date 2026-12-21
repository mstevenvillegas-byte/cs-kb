# Wrong or missing item templates (`WRG`)

> **Start here:** what happened?
>
> | Customer says | Go to |
> |---|---|
> | Got a different item, size or color than ordered | [1. Wrong item](#1-wrong-item) |
> | Package arrived but something's missing | [2. Missing item](#2-missing-item) |
> | Free / bundle item missing (Buy 2 Get 1, BOGO) | [2. Missing item](#2-missing-item) → Bundle Not Applied |
> | MA: leggings arrived, the rest hasn't | [2. Missing item](#2-missing-item) → Ships Separately |
> | Whole package never arrived | [Delivery → DNR](delivery.md) |

**Rules**
- **No proof, no action.** No photos after the follow-up → internal note "Wrong/missing item claimed, no proof provided. No action taken." → close.
- **Check the order** before deciding: was the item really ordered (a line item), and did it ship separately?
- **Our fault:** no fee, no offers. The customer **keeps** the wrong item, except **MA 2+ wrong leggings**: free return label (RL request in the Returns Log, #cs-returns); send the correct item once the return shows in transit.
- **Always report a wrong item to the shipper or supplier** so they send the correct one and fix the cause: VB → LF Ticket Form in #cs-vb-lf; XinYou → supplier ticket in #cs-xy-requests; MA leggings → #cs-sq-issues; MA Zendrop → /ZD Ticket.
- **Replacement first.** Refund asked instead → replacement plus one free item or SPECIAL25 (US-based: MA leggings, VB) or SPECIAL25 only (China-based: XinYou, Zendrop); declined → refund ([Refund Asked – Replacement Offer](damage.md#ab--damaged-wrong-or-missing--refund-asked--replacement-offer)).
- Snooze 2 days while waiting for photos.

**Where to send it (by route)**

| Route | Replacement | Refund (only if the customer asks) |
|---|---|---|
| MA leggings (ShiptQuick) | CS Order Request. Wrong or missing item: also log it in #cs-sq-issues | Process it directly |
| MA Zendrop items | Send a /ZD Ticket with proof in #mamafique_zendrop → Zendrop reships once confirmed | Report it with a /ZD Ticket first → refund once Zendrop confirms. Customer escalates over the wait → tag Steve |
| VB (Launch Fulfillment) | **LF Ticket Form** in #cs-vb-lf (report) + CS Order Request in #cs-order-requests (reship) | Process it directly |
| XinYou brands (TH, WE, HT, HR, HI, KA) | Supplier ticket in #cs-xy-requests (tag Susan and Lucy) | Supplier ticket first → refund once XinYou confirms. Customer escalates over the wait → tag Steve |

> Never name the supplier or the country to the customer. Say "our warehouse team".

---

## 1. Wrong item

#### AB | Wrong Item – Request Photos
Used in: `*-WRG-01 S1` · Subject: `[Brand] Order [order number] - Wrong Item` · Snooze 2 days

> Hi [Customer Name],
>
> Thank you for letting us know, and I'm sorry you received the wrong item. To make this right quickly, could you send:
>
> - A photo of the item you received
> - A photo of the product label and the shipping label on the package
>
> Once we have these, we'll review them right away and send the correct item.
>
> Kind regards,
> Customer Service Team

#### AB | Wrong Item – Correct Item Arranged
Used in: `*-WRG-01 S2` · Subject: keep thread

> Hi [Customer Name],
>
> Thank you for the photos. I've confirmed you received the wrong item, and I'm sorry for the mix-up.
>
> [Zendrop / XinYou: I've sent a request to our warehouse team to ship the correct item. I'll send the tracking once it's approved.]
> [Leggings / VB: The correct item will be sent at no cost, and I'll share the tracking once it ships.]
>
> You're welcome to keep the item you received; there's no need to send it back.
>
> Kind regards,
> Customer Service Team

#### MA | Wrong Item – 2+ Leggings – Return Label
Used in: `MA-WRG-01 S2` (2 or more wrong leggings) · Subject: keep thread · Close once logged (Octo follows up)

> Hi [Customer Name],
>
> Thank you for the photos, and I'm sorry for the mix-up. Since several items were sent by mistake, we'll need them back. I've attached a **free prepaid return label**, so there's no cost to you.
>
> You don't have to wait for them to arrive: as soon as the return shows as on its way, we'll ship your correct items.
>
> Kind regards,
> Customer Service Team

## 2. Missing item

#### AB | Missing Item – Request Photos
Used in: `*-WRG-02 S1` · Subject: `[Brand] Order [order number] - Missing Item` · Snooze 2 days

> Hi [Customer Name],
>
> I'm so sorry your order arrived with something missing. To look into this, could you send:
>
> - Which item(s) are missing
> - A photo of everything you received
> - A photo of the packing slip or shipping label
> - A photo of the outer packaging, showing whether it arrived intact
>
> Once we have these, we'll review your case right away.
>
> Kind regards,
> Customer Service Team

#### AB | Missing Item – Missing Item Arranged
Used in: `*-WRG-02 S2` · Subject: keep thread

> Hi [Customer Name],
>
> Thank you for the details. I've confirmed your package didn't include everything you ordered, and I'm sorry for the oversight. We've reported it to our fulfillment team.
>
> [Zendrop / XinYou: I've sent a request to our warehouse team to ship the missing item(s). I'll send the tracking once it's approved.]
> [Leggings / VB: We'll send the missing item(s) at no cost, and you'll get a tracking email once it ships.]
>
> Kind regards,
> Customer Service Team

#### AB | Missing Item – Bundle Not Applied – One-Time Courtesy
Used in: `*-WRG-03` when the free/bundle item isn't a line item on the order · Subject: keep thread

> Hi [Customer Name],
>
> Thank you for reaching out. I've checked your order, and the [Buy 2 Get 1 / bundle] option wasn't selected at checkout. The promotion only applies when that bundle is chosen; raising the quantity of a single item doesn't add the free item automatically.
>
> As a **one-time courtesy**, I've arranged for the [free item] to be sent at no cost. You'll get a tracking email once it ships. Please note the courtesy item isn't eligible for return or refund.
>
> Kind regards,
> Customer Service Team

Add an internal note: "Bundle not applied at checkout. Courtesy item sent as a one-time exception."

#### MA | Missing Item – Ships Separately
Used in: `MA-WRG-02` (mixed order, leggings arrived first) · Subject: keep thread

> Hi [Customer Name],
>
> Good news: nothing is missing. Your order shipped in two parts. Your leggings came from our US warehouse, and your [other item(s)] are coming separately from our international warehouse, with their own tracking:
>
> [Tracking link]
>
> They usually arrive 3–10 business days after they ship.
>
> Kind regards,
> Customer Service Team

Zendrop tracking stuck → ask Zendrop with a /ZD Ticket in #mamafique_zendrop. Shows delivered → [DNR](delivery.md).

#### HT | Missing Item – Vitality Guide (Ebook)
Used in: `XY-WRG-02` when the Hematos Men's Vitality Guide is missing · Subject: keep thread · Close

> Hi [Customer Name],
>
> Thank you for reaching out. The Men's Vitality Guide is a digital ebook, so it doesn't come in the package. You can download it here: [Men's Vitality Guide](https://drive.google.com/file/d/1Gug0rcrW20zsZHNkSR5YER13d30yqtRQ/view?usp=sharing)
>
> Let me know if you have any trouble opening it.
>
> Kind regards,
> Customer Service Team

## 3. Refund instead

Customer asks for money back instead of a replacement → [Refund Asked – Replacement Offer](damage.md#ab--damaged-wrong-or-missing--refund-asked--replacement-offer) → declined → [Refund Requested Instead](damage.md#ab--damaged-wrong-or-missing--refund-requested-instead).

---

