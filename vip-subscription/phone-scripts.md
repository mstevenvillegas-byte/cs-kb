# VIP Subscription phone scripts (`VIP`)

> **Start here:** open the caller in Reign while they talk, then follow the call flow below. The [Path Finder](README.md) (📞 Phone) gives the exact lines for your caller.

**Same ruling as email, more room on the call:**
- Same order of offers: SRO once (L1 only) → credit (L1 Standard / Already discounted, refund asked) → refund all CZ (cancel only too) → SZ ladder only if they bring up older charges. L2: no SRO, refund all CZ straight away.
- **One offer per step.** Pause and let them answer. Never repeat an offer.
- **Push-back after the credit or the 50% offer:** you may go straight to the full refund for that zone instead of the next offer. The SRO is never skipped for a caller who gets one.
- Insisting, getting angrier or asking for a supervisor is not L3, but it's a good moment to use that room. Real threats (bank, dispute, BBB, lawyer, reviews) → full refund straight away.
- **Processing:** ⏳ pending. **Until decided:** submit every cancellation, refund, rate change and credit in #cs-vip-requests while the caller is on the line (search the order # first), then confirm. The lines below say "I've submitted", which is true either way.
- After the call: a comment on the **Shopify order timeline**: what they asked, which charges, what was done.

## Call flow

| # | Step | Script |
|---|---|---|
| 1 | Open as the brand of the line that rang | [AB \| Phone – Opening](../toolkit/phone-scripts/phone-basics.md#ab--phone--opening) |
| 2 | Listen, then verify | [AB \| Phone – Verify the Customer](../toolkit/phone-scripts/phone-basics.md#ab--phone--verify-the-customer) |
| 3 | Check Reign: charges, zones, flags, notes ([Reign how-tos](reign.md)) | [AB \| Phone – Hold](../toolkit/phone-scripts/phone-basics.md#ab--phone--hold) |
| 4 | Level, type, request, charges → [VIP Subscription: paths](paths.md) | — |
| 5 | Explain the charge and the value | [Explain Charge](#ab--phone--vip--explain-charge) |
| 6 | Offer once | [SRO Offer](#ab--phone--vip--sro-offer) |
| 7 | Resolve | sections 2–4 below |
| 8 | Confirm, then close | [Confirm Before Ending](#ab--phone--vip--confirm-before-ending) |
| 9 | Shopify order timeline comment | — |

---

## 1. Explain and offer

#### AB | Phone – VIP – Explain Charge
Used in: `AB-VIP-01 S3`, `AB-VIP-02 S3`, `AB-VIP-03 S3` · Can finish on the call? ✅

> Thank you for waiting. I can see the charge is for the [Brand] VIP membership, and I'm sorry that wasn't clear. When you placed your order on [date], the membership was included, and after a [14]-day free trial it renews every 28 days. As a VIP member you get member-only pricing on all our products, free shipping on your orders, and early access to new products and sales. A lot of our customers use it to save on their regular orders.

Fit the value to the caller: a gift or one-time buyer → member pricing and free shipping on the next gift or occasional order.

#### AB | Phone – VIP – Not on My Order
Used in: any path, when they say there was no email or no line on the order

> You're right, and I'm sorry about that. The membership was included with your order, but I understand it wasn't clear. Let me take care of it for you.

#### AB | Phone – VIP – Upset – Acknowledge
Used in: L2, before the explanation. No SRO at L2

> I completely understand why you're frustrated, and I'm sorry about this. Let me explain what happened and take care of it for you.

#### AB | Phone – VIP – Already Discounted
Used in: DSC, instead of the SRO

> I can see your VIP membership is already at our discounted member rate of $17.50 every 28 days [Mamafique: $13.99], with member pricing, free shipping and early access included.

#### AB | Phone – VIP – SRO Offer
Used in: `AB-VIP-01 S3`, `AB-VIP-02 S3`, `AB-VIP-03 S3` · L1 only, Standard / California / Gift-Giver · Once

> Since you're already a member, what I can do for you today is keep your membership at 65% off. That means instead of $49.99, you'd only pay $17.50 every 28 days, and you keep all the member benefits: the member pricing, free shipping and early access. Would you like me to keep it active at that rate for you?

Mamafique: "$13.99 instead of $39.99". Skip for L2, RNA, Already discounted, L3, a portal cancel attempt, and Gift-Giver cancel only.

#### AB | Phone – VIP – SRO Accepted
Used in: `AB-VIP-01 S4a`, `AB-VIP-02 S4a`, `AB-VIP-03 S3a`

> Wonderful. I've submitted the change, so your membership will renew at $17.50 every 28 days from your next charge, and you keep all your benefits.

---

## 2. Cancel and refund

#### AB | Phone – VIP – Cancel Only
Used in: `AB-VIP-02 S4b`, `S4c` · Cancel only, and Reign shows no CZ charges

> No problem at all. I've submitted the cancellation of your VIP membership effective today, so you won't be charged again.

CZ charges to refund (the usual case): use [Refund All CZ](#ab--phone--vip--refund-all-cz) instead (cancel + refund every CZ charge, and say so).

#### AB | Phone – VIP – Credit Offer
Used in: `AB-VIP-03 S4a` · L1 Standard or Already discounted, wants a refund, SRO declined

> I understand. I've submitted the cancellation, so you won't be charged again. For the charges from [months], instead of a refund I can send you [3] items of your choice for each charge, that's [total items] items, or give you $[total] in store credit to use whenever you like. Would either of those work for you?

Declines → [Refund All CZ](#ab--phone--vip--refund-all-cz). Pushes back hard → same, straight away.

#### AB | Phone – VIP – Credit Accepted
Used in: `AB-VIP-03 S5a`, `AB-VIP-04 S3a`

> Great. Which items would you like? … And can I confirm your full shipping address? … Thank you. I've submitted that for you, and you'll get a shipping confirmation by email once they're on the way.

Store credit instead of items: "I've noted $[total] in store credit on your account. Whenever you want to use it, just call or email us." Note it in the order's #cs-vip-requests thread (`VIP-SC`).

#### AB | Phone – VIP – Refund All CZ
Used in: `AB-VIP-02 S4b`, `S4c`, `AB-VIP-03 S5` · Cancel only too · Every charge from the last 120 days, mentioned or not (GR-1). Don't mention older charges (GR-2)

> I understand. I've submitted the cancellation, so there won't be any more charges. I've also submitted a full refund for your membership charges from [months], [number] charges for a total of $[amount]. You'll see it back on your card within 3 to 5 business days, depending on your bank.

---

## 3. Older charges (SZ)

Only if the caller brings up charges older than 120 days. Do it right after the CZ refund.

#### AB | Phone – VIP – Older Charges – Ask Since When
Used in: `AB-VIP-04 S2`

> I want to make sure I look at the right charges for you. Since when have you been seeing these charges, or which ones are you asking about?

#### AB | Phone – VIP – Older Charges – 50% or Credit
Used in: `AB-VIP-04 S3` · Standard / Already discounted. Not California or Gift-Giver

> Unfortunately, I'm not able to refund the earlier charges from [months] in full, because the membership benefits were active and available to you during those months. What I can do is refund 50% of those charges, which is $[amount], or send you [3] items per charge, or give you $[total] in store credit. Which would you prefer?

Pushes back → you may go straight to [Full Refund](#ab--phone--vip--full-refund), or offer 65%.

#### AB | Phone – VIP – Older Charges – 65%
Used in: `AB-VIP-04 S4` · Step 2. California / Gift-Giver: first and only offer

> I understand. Let me see what else I can do. … I checked with my supervisor, and I'm able to refund 65% of those earlier charges, which is $[amount]. Would you like me to go ahead with that?

The 65% is approved in advance, so the supervisor line is allowed. California / Gift-Giver: skip "let me see what else I can do".

#### AB | Phone – VIP – Full Refund
Used in: `AB-VIP-04 S5`, `AB-VIP-05 S4` · Still insists after the last offer, or an L3 threat. Don't push back

> I completely understand, and I'm sorry for the frustration. I don't want you to have to deal with this any further, so I've submitted the cancellation of your membership and a full refund of $[total]. It will be back on your card within 3 to 5 business days, and you won't be charged again.

---

## 4. No offers

#### AB | Phone – VIP – Supervisor Hold
Used in: any path, when the caller asks for a supervisor or manager · No transfer needed

> I understand. Let me speak with my supervisor quickly. May I place you on a brief hold?

Hold 1–2 minutes; message your team lead if you need to. Then:

> Thank you so much for holding. I spoke with my supervisor, and there's no need to transfer you; I'm able to take care of this for you right now. [The outcome for their path, e.g. "I've submitted the cancellation and a full refund of $[total]."] It will be back on your card within 3 to 5 business days.

A supervisor request is not L3 by itself: give the next step of their path, or the full refund for that zone if they've already pushed back.

#### AB | Phone – VIP – RNA – Cancel + Refund
Used in: `AB-VIP-06 S3`, `AB-VIP-05 S4` (pregnancy loss) · No offers

> I'm so sorry to hear that. Let me take care of this for you right away. … I've submitted the cancellation of your membership, so you won't be charged again, and a full refund of $[total] for [number] charges. It will be back on your card within 3 to 5 business days. Please take care.

#### AB | Phone – VIP – Missed Cancellation
Used in: `AB-VIP-07 S3`

> I'm very sorry about this. Your membership should have been cancelled when your order was [cancelled / returned] on [date]. I've submitted the cancellation now, and a full refund of $[total] for every membership charge since then. It will be back on your card within 3 to 5 business days.

---

## 5. Other calls

#### AB | Phone – VIP – Free Trial
Used in: `VIP-TRL` · L1: explain and offer once. RNA, L2, L3: cancel straight away

> Your membership is still in its free trial, so you haven't been charged for it. The trial ends on [date]. [L1: Before it ends, I can keep it at 65% off for you, $17.50 every 28 days instead of $49.99. Would you like that?] [Declined or no offer: I've submitted the cancellation, so no charge will be made.]

#### AB | Phone – VIP – Declined Charge
Used in: `VIP-DEC`, `VIP-RTY`

> That charge didn't go through, so you weren't charged for it. [The other lines are attempts that also didn't complete.] Any pending amount will be released by your bank, usually within 3 to 7 business days. I've also submitted the cancellation of your membership, so there won't be any more attempts.

#### AB | Phone – VIP – Caller Not Account Holder
Used in: `VIP-AUT`

> I can help with that. Could I have the account holder's full name, and the order number or the email used on the order? … Thank you. Any refund goes back to the original card.

Can't verify: "For the account holder's security, could they call us back or email [support email]?"

#### AB | Phone – VIP – Wants It in Writing
Used in: any path, after the outcome

> Of course. If you'd like a written confirmation, please email [support email] with your order number, and the team will reply to you.

#### AB | Phone – VIP – Cancel It Yourself
Used in: when they ask how to cancel in future

> You can manage or cancel your membership anytime at cancel.[brand].com.

#### AB | Phone – VIP – Confirm Before Ending
Used in: every VIP call

> Just to confirm: your VIP membership is [cancelled / now at $17.50 every 28 days], and [a refund of $[amount] will be back on your card within 3 to 5 business days / [number] items are on the way / $[amount] in store credit is noted on your account / no refund was needed]. Do you have any questions about that?

Then close with [AB | Phone – Confirm and Close](../toolkit/phone-scripts/phone-basics.md#ab--phone--confirm-and-close).

---

