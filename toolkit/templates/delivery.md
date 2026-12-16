# Delivery templates (`DLV`)

Covers "where is my order", delays, no tracking movement, lost, failed delivery, pickup, returned to sender (RTS) and delivered-not-received (DNR). Order alerts use the same templates (see the Shipping Issue Alert section of the Order Alerts playbook).

> **Start here:** open the tracking, then jump to the status it shows.
>
> | Tracking shows | Go to |
> |---|---|
> | Not shipped yet / no label | [1. Not shipped yet](#1-not-shipped-yet) |
> | Label created, no carrier scan | [2. Label created](#2-label-created-no-scan) |
> | Moving (in transit, customs, distribution center) | [3. In transit](#3-in-transit) |
> | No new scan for days | [4. No movement / lost](#4-no-movement--lost) |
> | Failed attempt, held for pickup, returning to sender | [5. Delivery problem](#5-delivery-problem) |
> | Delivered, but customer says they don't have it | [6. Delivered not received (DNR)](#6-delivered-not-received-dnr) |
>
> General "how long does shipping take?" (no order yet or no concern): [7. Shipping times](#7-shipping-times).

**Rules**
- **Delay goodwill, only if the customer asks** or complains about paying for shipping, never offered up front: refund the shipping fee, or a **$10 store credit** when shipping was free ([Delay – Shipping Fee Refund or Store Credit](#ab--delivery--delay--shipping-fee-refund-or-store-credit)). MA: MAMA10 first ([MA goodwill](#ma--delivery--in-transit--delayed--goodwill)).
- **Late means past the delivery window** in [section 7](#7-shipping-times) (XinYou brands: after the 13th business day from shipping). Before that, set the timeline.
- **Check tracking first** (local tracking link if there is one), then the route's system: MA leggings → ShipHero · MA Zendrop → Zendrop app · VB → Deposco · XinYou → supplier.
- **Refund requested instead of a reship** (lost, RTS, DNR mismatch): offer a **free reshipment** first, plus:
  - **US-based** (MA leggings, VB): the customer's choice of **one free item** or code **SPECIAL25** (25% off the next order).
  - **China-based** (XinYou brands, MA Zendrop items): **SPECIAL25** only. The supplier may still recover the original parcel, and a free item would ship separately.
  - Declined → refund. XinYou and Zendrop: the supplier confirms the refund first, then we refund ([Refund Submitted to Warehouse Team](#ab--delivery--refund-submitted-to-warehouse-team)). Customer escalates over the wait → tag Steve for an early refund.
- **Reshipments:** first one free; a second reship for the same order needs approval: Agent Form in #cs-general (Goodwill Approval).
- **Never confirm what a supplier hasn't confirmed.** Say you've asked and will update within 24–48 hours.
- **Supplier advice is information:** check a tracking number or "contact the carrier" advice works before passing it on.

**Who to ask when tracking is stuck**

| Route | Where |
|---|---|
| MA leggings (ShiptQuick) | Courier only. ShiptQuick has no control over the carrier, don't escalate to them |
| MA Zendrop items | /ZD Ticket in #mamafique_zendrop |
| VB (Launch Fulfillment) | #cs-vb-lf, **LF Ticket Form**. Lost or carrier-damaged parcel: **VB-Claims** form, plus a CS Order Request for the reship |
| XinYou brands | Supplier ticket (#cs-xy-requests, tag Susan and Lucy): no new scans, or stalled after customs clearance. Late but still moving: no ticket needed |

---

## 1. Not shipped yet

#### AB | Delivery – Order Still Processing
Used in: `*-DLV-01` · Subject: `[Brand] Order [order number] - Order Status`

> Hi [Customer Name],
>
> Thank you for reaching out. [INSERT PERSONALIZED ACKNOWLEDGEMENT].
>
> I've reviewed your order, and it's still being prepared for shipment. Our fulfillment team is preparing, packing and checking your order before dispatch to make sure everything is accurate.
>
> Processing usually takes [processing time, see section 7], though it can take a little longer during busy periods. Once your order ships, you'll receive a confirmation email with your tracking number so you can follow its progress.
>
> We appreciate your patience while we get your order ready.
>
> Kind regards,
> Customer Service Team

Past the processing time? Ask the route (table above) and send **Checking With Our Team** (section 4).

---

## 2. Label created, no scan

| Label created | Template |
|---|---|
| Under 48 hours | **Awaiting Carrier Pickup** |
| 48+ hours, still no scan | Ask the route, send **Checking With Our Team** (section 4) |

#### AB | Delivery – Awaiting Carrier Pickup
Used in: `*-DLV-02 S1` · Subject: `[Brand] Order [order number] - Order Status`

> Hi [Customer Name],
>
> Thank you for reaching out about your order [order number].
>
> Your order has been processed and packed, and it's now waiting to be picked up by the carrier. There can be a short gap between when the shipping label is created and when the first tracking scan appears.
>
> Please allow 24–48 hours for the tracking to update. Once the carrier picks up the package, you'll be able to follow it here: [Tracking Link]
>
> We'll keep an eye on it from our end too.
>
> Kind regards,
> Customer Service Team

---

## 3. In transit

| Situation | Template |
|---|---|
| Moving, within the delivery window | **In Transit – On Track** |
| Moving, but past the delivery window | **In Transit – Delayed** |
| XinYou international: not in the US yet, or in customs | **XY In Transit – International** |
| Customer asks for goodwill or complains about the shipping fee | **Delay – Shipping Fee Refund or Store Credit** (MA: MAMA10 first) |
| XinYou: customer was charged customs duties | **XY Customs Duty – Receipt Needed** |

#### AB | Delivery – In Transit – On Track
Used in: `*-DLV-03 S1` · Subject: `[Brand] Order [order number] - Order Status` · Close after sending

> Hi [Customer Name],
>
> Thank you for reaching out. [INSERT PERSONALIZED ACKNOWLEDGEMENT].
>
> Your package is with [Courier] and on its way to you. The latest tracking update shows [tracking status and location] as of [date]. Tracking may not update at every stop while the package moves between facilities.
>
> Once it's scheduled for final delivery, tracking will show "Out for Delivery", usually within the next few days.
>
> You can follow it here: [Tracking Link]
>
> [If shipped from our international warehouse: Your order was shipped from our international warehouse, so tracking can take a few days to refresh as it moves through customs and to the local courier. Everything is progressing normally.]
>
> If you have any other questions, we're always happy to help.
>
> Kind regards,
> Customer Service Team

#### AB | Delivery – In Transit – Delayed
Used in: `*-DLV-03 S2` · Subject: `[Brand] Order [order number] - Order Status`

> Hi [Customer Name],
>
> Thank you for reaching out, and I'm sorry your order is taking longer than expected.
>
> I've checked your order [order number] and it's still moving. The latest tracking update shows [tracking status and location] as of [date]. The delay is due to [reason, e.g. high carrier volume, customs processing, weather].
>
> You can follow it here: [Tracking Link]
>
> We're monitoring it closely and will make sure it reaches you. Since it's already on its way, it can no longer be canceled.
>
> Kind regards,
> Customer Service Team

#### AB | Delivery – Delay – Shipping Fee Refund or Store Credit
Used in: `*-DLV-03` when the customer asks for goodwill or complains about paying for shipping · Subject: keep thread

> Hi [Customer Name],
>
> Thank you for your patience, and I'm sorry the wait has been longer than it should be. I completely understand why that's frustrating.
>
> As a thank-you for bearing with us, [paid shipping: I've refunded your shipping fee of $[amount] to your original payment method. It usually shows within 3–5 business days.] [free shipping: I've added a **$10 store credit** to your account. It applies at checkout on your next order.]
>
> Your package is still on its way, and I'm keeping an eye on the tracking until it reaches you: [Tracking Link]
>
> Kind regards,
> Customer Service Team

#### MA | Delivery – In Transit – Delayed – Goodwill
Used in: `MA-DLV-03 S3` when the customer is unhappy about the delay · Subject: keep thread

> Hi [Customer Name],
>
> I completely understand, and I'm sorry for the wait. Your order is still moving and we're keeping an eye on it until it reaches you.
>
> As a thank-you for your patience, here's a code for 10% off your next order: **MAMA10**.
>
> [Still upset after the code: I've also added a $10 store credit to your account for the inconvenience. It'll be applied at checkout on your next order.]
>
> Kind regards,
> Customer Service Team

#### XY | Delivery – In Transit – International
Used in: `XY-DLV-03 S3` · Subject: `[Brand] Order [order number] - Order Status`

**Use only when needed:** the order is taking longer than expected, or the customer asks about delays, customs or where it ships from. For a plain "where is my order?", use **On Track** without the international line. Never name the supplier or the country of origin.

> Hi [Customer Name],
>
> Thank you for reaching out. [INSERT PERSONALIZED ACKNOWLEDGEMENT].
>
> Your order was shipped from our international warehouse, which takes a little longer than shipping within the US.
>
> [Not in the US yet: Tracking may look quiet for now. That's normal for international shipments: it updates in bigger jumps once the package reaches the next sorting facility and customs.]
> [In customs or cleared customs: Your package has [arrived in / cleared] US customs and is being transferred to the local courier. Once they receive it, tracking will update normally, and delivery usually follows within 3–5 business days.]
>
> Tracking: [Local Tracking Link]
>
> We're keeping an eye on it and will update you if anything changes.
>
> Kind regards,
> Customer Service Team

#### XY | Delivery – Customs Duty – Receipt Needed
Used in: `XY-DLV` when the customer was charged customs duties or import fees · Subject: keep thread · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for letting us know, and I'm sorry for the surprise. You shouldn't have to pay any customs or import fees on your order, so we'll make sure you're reimbursed.
>
> Could you reply with a copy or photo of the receipt showing the amount you paid? Once I have it, I'll submit it to our shipping team and refund that amount to you as soon as they confirm.
>
> Kind regards,
> Customer Service Team

Receipt received → supplier ticket in #cs-xy-requests with the receipt. XinYou confirms → refund the duty amount (CS Order Request) → **Refund Processed** (say "the customs fee of $[amount]").

---

## 4. No movement / lost

| No new scan for | Template |
|---|---|
| 3–4 days | **No Movement – Monitoring** |
| 5+ days (or "Info Received" for 48+ hours) | Ask the route, send **Checking With Our Team** |
| 10+ calendar days, route can't locate it | **Lost – Free Reshipment** |

```mermaid
flowchart LR
  L[Lost] --> R[Free Reshipment offer] -->|accepts| OK[Reship]
  R -->|wants refund| S[Reship + SPECIAL25] -->|accepts| OK
  S -->|declines| F[Refund Processed]
```

#### AB | Delivery – No Movement – Monitoring
Used in: `*-DLV-04 S1` · Subject: `[Brand] Order [order number] - Order Status`

> Hi [Customer Name],
>
> Thank you for reaching out. [INSERT PERSONALIZED ACKNOWLEDGEMENT].
>
> Your package is moving through [Courier]'s network toward your address. Tracking doesn't always update at every checkpoint at this stage, so a few quiet days are normal.
>
> We're monitoring your shipment and will update you if anything changes. You can follow it here: [Tracking Link]
>
> Kind regards,
> Customer Service Team

#### AB | Delivery – Checking With Our Team
Used in: `*-DLV-01`, `-02`, `-04 S2`, `-06` when the route must check · Subject: keep thread · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for reaching out. [INSERT PERSONALIZED ACKNOWLEDGEMENT].
>
> I've checked your order and the tracking hasn't shown any recent movement. I've reached out to our fulfillment team to check its status, and I'll get back to you within 24–48 hours.
>
> Thank you for your patience while we look into this.
>
> Kind regards,
> Customer Service Team

Internal: don't confirm anything to the customer until the route replies.

#### AB | Delivery – Lost – Free Reshipment
Used in: `*-DLV-04 S3` · Subject: `[Brand] Order [order number] - Lost in Transit` · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for your patience while we looked into your order [order number].
>
> Based on the latest information, your package [appears to have been / has been confirmed] lost in transit. I'm very sorry for the delay and inconvenience.
>
> To make this right, we'll reship your order at no additional cost. Please confirm we should send it to the same address:
>
> [Original Shipping Address]
>
> If anything has changed, reply with your complete address, including apartment or unit number and phone number. Once confirmed, we'll send the replacement and share the new tracking.
>
> Kind regards,
> Customer Service Team

#### AB | Delivery – Refund Request – Reshipment + SPECIAL25
Used in: `*-DLV-04`, `-05`, `-06` when the customer asks for a refund instead of a reship (lost, RTS, DNR mismatch); also `DMG` / `WRG` · Subject: keep thread · Snooze 1 day

> Hi [Customer Name],
>
> I completely understand your frustration, and I'm sorry this order hasn't reached you the way it should have.
>
> Before we go the refund route, I'd like the chance to make it right. We'll **reship your order free of charge**, and as a thank-you for your patience:
>
> [US-based (MA leggings, VB): you can choose either **one free [item / bag]** added to the reshipment, or code **SPECIAL25** for **25% off your next order**.]
> [China-based (XinYou brands, MA Zendrop items): I'd also like to give you code **SPECIAL25** for **25% off your next order**.]
>
> Would you like us to go ahead with the reshipment to [Shipping Address]? [US-based: Just let me know which option you'd prefer.] If you'd still rather have a refund, that's completely fine too; just reply and I'll take care of it.
>
> Kind regards,
> Customer Service Team

#### AB | Delivery – Refund Submitted to Warehouse Team
Used in: `MA-DLV` (Zendrop items) and `XY-DLV` when the reship + SPECIAL25 offer is declined · Subject: keep thread

> Hi [Customer Name],
>
> Understood, and thank you for letting me know. I've submitted your refund for [the order / the item(s)] to our warehouse team, and I'm following it closely. As soon as they confirm, I'll process your refund and let you know right away.
>
> Kind regards,
> Customer Service Team

Supplier refunds us → **Refund Processed**.

#### AB | Delivery – Refund Processed
Used in: last step after the reship + SPECIAL25 offer is declined · Subject: keep thread

> Hi [Customer Name],
>
> I'm sorry again for the trouble with this order. I've processed a full refund to your original payment method. You'll receive a separate confirmation email, and it usually takes 3–5 business days to appear, depending on your bank.
>
> If you'd like to order again, just let us know and we'll make sure it's looked after.
>
> Kind regards,
> Customer Service Team

---

## 5. Delivery problem

| Tracking shows | Template | Customer needs to act? |
|---|---|---|
| Failed attempt (no one home, access, more detail needed) | **Failed Delivery – Contact Courier** | ✅ Contact courier |
| Failed attempt – invalid address | **Failed Delivery – Contact Courier** (address reason) | ✅ Contact courier with correct address |
| Held at a facility for pickup | **Available for Pickup** | ✅ Collect it |
| Returning or returned to sender | **Returned to Sender – Free Reshipment** | ✅ Confirm address |

From an order alert: email only if the customer needs to act.

#### AB | Delivery – Failed Delivery – Contact Courier
Used in: `*-DLV-05 S1` · `OA-SHIP-02`, `OA-SHIP-03` · Subject: `[Brand] Order [order number] - Shipping Update`

> Hi [Customer Name],
>
> I'm reaching out about your [Brand] order [order number]. According to the latest tracking update, [Courier] tried to deliver your package but couldn't complete the delivery [due to reason from tracking, e.g. an address issue / no one available].
>
> To keep it from being returned to us, please contact [Courier] as soon as possible to [confirm the correct address / arrange redelivery or pickup]:
>
> - Contact: [Courier contact, see table below]
> - Tracking number: [Tracking Number]
> - Tracking link: [Tracking Link]
>
> If you need any help, just reply to this email.
>
> Kind regards,
> Customer Service Team

**Courier contacts**

| Courier | Phone | Email / web |
|---|---|---|
| USPS | 1-800-275-8777 · missing mail 1-800-222-1811 | usps.com/help/missing-mail.htm |
| SpeedX | +1-800-658-4192 | support.speedx.io/hc/en-us |
| UniUni | PT/MT 1-424-284-2432 · CT/ET 1-315-533-4690 | support@uniuni.com · uniuni.com/tracking |
| GOFO Express | +1 (949) 688-6032 | cs@mail.gofoexpress.com · gofoexpress.com |
| Easy Express | — | operation@easyexpress-global.com · easy-express-global.com |
| YanWen | — | service@yanwenexpress.com · yw56.com.cn |

#### AB | Delivery – Available for Pickup
Used in: `*-DLV-05 S2` · `OA-SHIP-01` · Subject: `[Brand] Order [order number] - Shipping Update`

> Hi [Customer Name],
>
> Your [Brand] order [order number] has arrived and is waiting for you at:
>
> [Facility name and address from tracking]
>
> We know it's frustrating when a package doesn't come straight to your door. Carriers usually hold a parcel for pickup when:
>
> - No one was available to receive it and it needed a signature
> - There was no safe place to leave it, or the building or mailbox couldn't be accessed
> - The address needed more detail, such as an apartment or unit number
> - Local carrier policy, a holiday or the weather kept them from finishing the delivery
>
> Please bring a valid photo ID and your tracking number ([Tracking Number]) when you collect it. Parcels are only held for a limited time [carrier's pickup deadline, if shown], then returned to us.
>
> Can't pick it up? Contact [Courier] at [contact] to ask for redelivery or whether someone else can collect it. You can check the details here: [Tracking Link]
>
> If you need any help, just reply to this email.
>
> Kind regards,
> Customer Service Team

#### AB | Delivery – Returned to Sender – Free Reshipment
Used in: `*-DLV-05 S3` · `OA-SHIP-04` · Subject: `[Brand] Order [order number] - Shipping Update` · Snooze 1 day

> Hi [Customer Name],
>
> I'm reaching out about your [Brand] order [order number]. The carrier was unable to deliver it, and the package [is being / has been] returned to us [reason from tracking, e.g. the address could not be found].
>
> Tracking: [Tracking Link]
>
> We'd be happy to send it again at no cost. Please reply to confirm your complete shipping address:
>
> - Street address
> - Apartment / unit (if applicable)
> - City, state and ZIP code
> - Phone number
> - [If the courier couldn't find the address: a nearby landmark or delivery instructions]
>
> Once we have it, we'll arrange the reshipment and send you the new tracking.
>
> Kind regards,
> Customer Service Team

Wants a refund instead → **Refund Request – Reshipment + SPECIAL25** (section 4).

---

## 6. Delivered not received (DNR)

**Check the proof of delivery (POD) and the address first** (QA checks this). Same flow for every brand.

| POD | Path |
|---|---|
| Doesn't match the address | **POD Mismatch – Free Reshipment** (report it to the route). Refund asked instead → **Refund Request – Reshipment + SPECIAL25** |
| Not available | **No POD Available**: ask the route, update in 24–48 hours |
| Matches the address | 1. **Stage 1:** help them look and contact the courier<br>2. Still missing and they complain → **Stage 2:** one-time reship at our cost<br>3. They ask for a refund → **Stage 3:** they file a claim with the courier; we refund once we have a copy. XinYou and Zendrop: send the claim to the supplier and request the refund too<br>**California:** reship or refund, their choice |

```mermaid
flowchart TD
  A[DNR] --> P{POD matches the address?}
  P -- No --> M[POD Mismatch – Free Reshipment]
  P -- No POD --> N[No POD – ask the route]
  P -- Yes --> S1[Stage 1: look + contact courier]
  S1 -->|still missing, complains| S2[Stage 2: one-time reship]
  S1 -->|asks for a refund| S3[Stage 3: claim copy → refund]
  S2 -->|asks for a refund instead| S3
```

#### AB | Delivery – DNR – Stage 1 – Initial Check
Used in: `*-DLV-06 S1` · Subject: `[Brand] Order [order number] - Delivery Issue`

> Hi [Customer Name],
>
> Thank you for reaching out, and I'm sorry you haven't received your package. I know how worrying that is.
>
> I've checked the tracking, and [Courier] marked it as delivered on [date]:
>
> - Delivery location: [location from POD, e.g. mailbox, front door, parcel locker]
> - Tracking link: [Tracking Link]
> - Tracking number: [Tracking Number]
>
> Packages marked delivered usually turn up after a quick check. Here's what helps most:
>
> - Look around the delivery location and nearby areas (front door, garage, main entrance, parcel lockers).
> - Ask household members, neighbors or your building manager if someone accepted it.
> - Check your mailbox and anywhere else you receive mail.
> - [If delivered in the last 48 hours: Allow up to 48 hours, as packages are sometimes marked delivered before they actually arrive.]
>
> If you still can't find it, please contact [Courier] directly, as they're the only ones who can trace where it was left: [USPS: 1-800-222-1811 or usps.com/help/missing-mail.htm / Courier contact].
>
> Please let me know how it goes. I'm here to help with the next step.
>
> Kind regards,
> Customer Service Team

#### AB | Delivery – DNR – Stage 2 – One-Time Reshipment
Used in: `*-DLV-06 S2` (POD matches, still missing, the customer complains) · Subject: keep thread · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for checking, and I'm sorry the package still hasn't turned up. I understand how frustrating this is, especially when tracking says it was delivered.
>
> Even though the carrier confirmed delivery, I'd like to make this right. As a **one-time courtesy**, we'll reship your order at no cost to you. Please confirm we should send it to the same address:
>
> [Original Shipping Address]
>
> If anything has changed, reply with the complete address, including apartment or unit number and phone number. Once confirmed, we'll send the replacement and share the new tracking.
>
> Kind regards,
> Customer Service Team

#### AB | Delivery – DNR – Stage 3 – Refund – Claim Copy Needed
Used in: `*-DLV-06 S3` (POD matches, the customer asks for a refund) · Subject: keep thread · Snooze 1 day

> Hi [Customer Name],
>
> I understand you'd prefer a refund, and I want to help with that.
>
> Since [Courier] confirmed the package as delivered, the next step is a claim with them, so they can investigate where it was left. Please file a missing-package claim: [USPS: usps.com/help/missing-mail.htm or 1-800-222-1811 / Courier contact].
>
> Once you have it, reply here with a copy or screenshot of the claim (the claim or case number is enough). As soon as I have it, I'll process your refund.
>
> Kind regards,
> Customer Service Team

> Claim received → CS Order Request (refund). XinYou: forward the claim in the supplier ticket and request the refund. Zendrop: send it in a /ZD Ticket. Then **Refund Processed**.
> California: skip the claim. Offer reship or refund, their choice.

#### AB | Delivery – DNR – POD Mismatch – Free Reshipment
Used in: `*-DLV-06` when the POD doesn't match the address · Subject: keep thread

> Hi [Customer Name],
>
> Thank you for reaching out, and I'm sorry for the trouble. I've checked the proof of delivery, and the location doesn't match your shipping address, so this one is on the carrier, not you. I've reported it to our fulfillment team.
>
> To make this right, we'll reship your order at no additional cost. Please confirm we should send it to the same address:
>
> [Original Shipping Address]
>
> Once you confirm, we'll send the replacement and share the new tracking.
>
> Kind regards,
> Customer Service Team

#### AB | Delivery – DNR – No POD Available
Used in: `*-DLV-06` when there's no proof of delivery · Subject: keep thread · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for reaching out, and I'm sorry you haven't received your package.
>
> Tracking shows [Courier] marked it as delivered on [date], but no proof of delivery is available yet. I've asked our fulfillment team to check with the carrier, and I'll update you within 24–48 hours.
>
> Tracking: [Tracking Link]
>
> Kind regards,
> Customer Service Team

#### VB | Delivery – DNR – Porch Pirate Protection
Used in: `VB-DLV-06` when the order has Porch Pirate Protection · Subject: keep thread

> Hi [Customer Name],
>
> Thank you for reaching out. [INSERT PERSONALIZED ACKNOWLEDGEMENT].
>
> Tracking shows [Courier] marked your package as delivered on [date] ([delivery location]).
>
> Your order is covered by **Porch Pirate Protection**, which covers a one-time reshipment for a missing or stolen package. Please confirm we should send it to the same address:
>
> [Original Shipping Address]
>
> Once you confirm, we'll send the replacement.
>
> Kind regards,
> Customer Service Team

---

## 7. Shipping times

#### AB | Delivery – Shipping Times
Used in: `*-GEN` pre-sale or general shipping question · Subject: `[Brand] - Processing & Shipping Times`

> Hi [Customer Name],
>
> Thank you for reaching out!
>
> Once your order is placed, it's processed within [processing time]. During that time we pack, check and hand it over to our shipping partner. After it ships, delivery usually takes [delivery time].
>
> [If the order can have several items: Orders with several items may arrive in separate packages, each with its own tracking number.]
>
> You'll receive a tracking link by email as soon as your order ships.
>
> Kind regards,
> Customer Service Team

| Brand / route | Processing | Delivery after shipping |
|---|---|---|
| MA maternity leggings (US warehouse) | 1–3 business days | 2–5 business days |
| MA other items (international warehouse) | 1–3 business days | 3–10 business days |
| VB | 1 business day | 5–7 business days |
| XinYou brands (TH etc.) | 1–3 business days | 8–13 business days (late after the 13th) |

---

## Decisions

| Question | Answer |
|---|---|
| Shipping fee refund on delays | Only if the customer asks or complains about paying shipping; never automatic |
| DNR – Chargeback Risk macro | Retire; Stage 2 + Reship + SPECIAL25 + Refund Processed cover it |
| VB delivery time after shipping (section 7) | About 5–7 business days |
| MA delay goodwill | MAMA10 first; still upset → $10 store credit (CS Order Request). Shipping refund only if asked |
| Lost / RTS / DNR refund on Zendrop or XinYou items | Report to the supplier first; refund once the supplier refunds us |
| Zendrop reships | Send a /ZD Ticket in #mamafique_zendrop |
| "Overseas warehouse" wording | Say "international warehouse"; no holiday or stock-shortage explanation |
| DNR, POD matches | All brands: look + contact courier → complains: one-time reship → asks for refund: claim copy, then refund (XY / Zendrop: claim to the supplier too). California: reship or refund, their choice |
| Refund asked instead of a reship | US-based (MA leggings, VB): reship + one free item or SPECIAL25. China-based (XY, Zendrop): reship + SPECIAL25 only. Declined → refund |
| XY late | Late after 13 business days. Late but moving: no supplier ticket. No new scans or stalled after customs: supplier ticket. Goodwill only if asked: shipping fee, or $10 credit if shipping was free |
| Customs duties | XinYou refunds them: receipt → supplier ticket → refund once confirmed |
| VB lost or carrier-damaged | VB-Claims form + CS Order Request for the reship |

---

