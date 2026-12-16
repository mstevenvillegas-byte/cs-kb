# Delivery scripts (`DLV`)

> **Start here:** open the tracking while the caller is on the line, then go to the status it shows.
>
> | Tracking shows | Go to |
> |---|---|
> | Not shipped / label only | [1. Not moving yet](#1-not-moving-yet) |
> | Moving | [2. In transit](#2-in-transit) |
> | No scan for days / lost | [3. No movement or lost](#3-no-movement-or-lost) |
> | Failed attempt, pickup, returning | [4. Delivery problem](#4-delivery-problem) |
> | Delivered but not received | [5. DNR](#5-dnr) |

- **Refund asked instead of a reship** → free reship first, plus: MA leggings and VB → one free item or SPECIAL25, their choice; XinYou and MA Zendrop items → SPECIAL25 only. Declined → refund.
- **Late** = past the delivery window (XinYou: after the 13th business day). Goodwill only if they ask: shipping-fee refund, or $10 store credit if shipping was free.
- **Level 3 high risk** (bank, dispute, BBB, regulator, lawyer, false advertising) → full refund, no offers (see [Escalation](escalation.md)).

---

## 1. Not moving yet

#### AB | Phone – Delivery – Not Shipped / Label Only
Used in: `*-DLV-01`, `-02` · Can finish on the call? ✅ Yes (↪️ if past processing time or 48h+ with no scan)

**Say:** "Your order is [still being prepared / packed and waiting for the carrier to pick it up]. You'll get an email with tracking as soon as it moves, usually within [1–3 business days / 24–48 hours]."
- *Past that time:* "I'm going to check this with our fulfillment team. Our email team will update you within 24 hours." → handoff.

## 2. In transit

#### AB | Phone – Delivery – In Transit
Used in: `*-DLV-03` · Can finish on the call? ✅ Yes

**Say:** "Your package is with [courier]. The latest update shows [status] in [location] on [date]. Tracking doesn't update at every stop, so that's normal. You should see 'Out for Delivery' when it's close."
- *Late:* "I'm sorry it's taking longer than expected, and I understand that's frustrating. It's still moving, and I'm making a note for our team to keep an eye on it until it reaches you."
- *Asks for goodwill, or upset about the shipping fee:* "I completely understand. As a thank-you for your patience, I'll [refund your shipping fee of $[amount] / add a $10 store credit to your account for your next order]." *(Not offered up front.)*
- *MA, still unhappy:* "As a thank-you for your patience, here's 10% off your next order with code MAMA10." Still upset → "I've also added a $10 store credit to your account." (CS Order Request.)
- *XinYou, international:* "It shipped from our international warehouse, so tracking can be quiet until it clears customs. After that it usually arrives in 3–5 business days."
- *XinYou, charged customs duties:* "You shouldn't have to pay that, and I'm sorry for the surprise. Please email us a photo of the receipt, and we'll get it refunded once our shipping team confirms." → handoff.

## 3. No movement or lost

#### AB | Phone – Delivery – No Movement or Lost
Used in: `*-DLV-04` · Can finish on the call? ✅ 3–4 days / lost reship · ↪️ 5+ days check

**Say:**
- *3–4 days:* "There's no new scan for a few days, which happens between facilities. We're monitoring it."
- *5+ days:* "I'm asking our fulfillment team to check it with the carrier. Our email team will update you within 24 hours." → handoff.
- *Lost (10+ days, confirmed):* "I'm sorry, your package looks lost. We'll send a replacement free of charge. Is [address] still correct?"
- *Wants a refund:* "I understand. Before we go that route, I'd like to make it right: we'll send a free replacement, and [MA leggings / VB: you can choose a free [item / bag] with it, or a code for 25% off your next order] [XinYou / Zendrop: I'll add a code for 25% off your next order]. Would that work for you?" → declines → refund (handoff if the agent can't refund). *MA Zendrop / XinYou items:* "I've sent your refund request to our warehouse team; our email team will confirm it as soon as it's processed." → handoff (refund once the supplier refunds us).

## 4. Delivery problem

#### AB | Phone – Delivery – Failed, Pickup or Returning
Used in: `*-DLV-05` · Can finish on the call? ✅ Yes

**Say:**
- *Failed attempt:* "The courier tried to deliver but couldn't [reason]. Please call [courier] at [number] with tracking [number] to arrange redelivery, so it isn't sent back."
- *Pickup:* "It's waiting for you at [facility]. Bring a photo ID and your tracking number. They only hold it for a limited time."
- *Returning:* "It's on its way back to us. We'll resend it free of charge. Can I confirm the full address, including any unit number?"

## 5. DNR

#### AB | Phone – Delivery – Delivered Not Received
Used in: `*-DLV-06` · Can finish on the call? ✅ Stages 1–2 · ↪️ Stage 3 (claim copy comes by email)

**Check the proof of delivery and the address first.**

- *POD doesn't match the address:* "I'm sorry, the delivery photo isn't at your address, so this one's on the carrier. We'll send a free replacement. Is [address] still correct?"
- **Stage 1, POD matches:** "I'm sorry you haven't got it, I know that's worrying. Tracking shows it was delivered on [date] at [location]. Could you check around the door, with neighbors or your building manager, and your mailbox? If it doesn't turn up, please contact [courier], since only they can trace where it was left."
- **Stage 2, still missing and upset:** "I understand, and I'd like to make this right. As a one-time courtesy, we'll send a replacement at no cost. Is [address] still correct?" → CS Order Request (MA Zendrop: /ZD Ticket; XinYou: supplier ticket).
- **Stage 3, wants a refund:** "I can help with that. The next step is a missing-package claim with [courier]. Once you email us a copy or the claim number, we'll process your refund." → handoff.
- *California:* reship or refund, their choice, no claim needed.

---

