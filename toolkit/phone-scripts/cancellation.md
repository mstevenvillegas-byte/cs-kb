# Cancellation scripts (`CXL`)

> **Start here:** check the order status while the caller is on the line, then jump to that section.
>
> | Order status | Go to |
> |---|---|
> | Not shipped yet | [1. Unfulfilled](#1-unfulfilled) |
> | **VB only:** SO – New / Released | [2. VB – SO New / Released](#2-vb-only--so-new--released) |
> | Shipped, in transit | [3. Shipped](#3-shipped) |
> | Already delivered | Not a cancellation: [Returns](returns.md) |
>
> Lines for any status (asking the reason, 40% counter, offer accepted) are in [4. Any status](#4-any-status).

**On every call:** open → acknowledge the reason → explain → offer → confirm. Say amounts in dollars, then pause and let the caller answer.

Same rules as the templates:
- **Not shipped:** 25% → 35% → cancel. Duplicate starts at 35%.
- **Shipped, in transit (all brands):** 25% → 35% → 40% if they ask for more → **50% final** (no approval) → refuse or return.
- No offers for medical reasons or miscarriage. California gets one 35% offer.
- **High risk Level 3** (bank dispute or chargeback, BBB, regulator, lawyer, false-advertising report) → full refund, no offers, request type **ESC/HR**. A social-media review threat (Level 1) → keep going with the offers. A vague "I'll post this online" (Level 2) → handoff, asked in #cs-general.

---

## 1. Unfulfilled

#### AB | Phone – Cancellation – Unfulfilled – Whole Order
Used in: `*-CXL-01` · Can finish on the call? ✅ Yes (↪️ handoff if MA Zendrop or XinYou must confirm)

**Acknowledge:** "Thanks for letting me know. [Repeat their reason back, e.g. 'So you're not sure it's the right fit yet.']"

**Explain + offer:** "Good news: your order hasn't shipped yet, so I can still cancel it. Before I do, if you'd like to give it a try, I can take **25% off**. That brings it to $[discounted total]. Would that work for you?"
- *No:* "I understand. I'd still love for you to try it, so I can make it **35% off** instead. That's $[refund amount] back, and it ships as planned. Would you like that?"
- *No again:* "No problem at all. I'll cancel it now. The refund of $[amount] goes back to your original payment method, usually within 3–5 business days, and you'll get an email confirmation."
- *MA Zendrop or XinYou:* "I've sent the cancellation to our warehouse team. Our email team will confirm it with your refund details within 24 hours." → handoff.

#### AB | Phone – Cancellation – Unfulfilled – Add-on Items
Used in: `*-CXL-04` · Can finish on the call? ✅ Yes

**Explain:** "I can see why those were a surprise. They were optional add-ons from the checkout bundle, at a lower price than buying them separately, and add-ons don't show on the confirmation email."

**Offer:** "They haven't shipped, so I can remove them. If you'd like to keep them, I can take **25% off**, which is $[amount] back. Would you like that?"
- *No:* "Since they're already packed with your order at the bundle price, I can make it **35%**, which is $[amount] back. Would that work?"
- *No again:* "No problem. I'll remove them now and refund $[amount]. You'll see it in 3–5 business days, and the rest of your order ships as planned."

#### AB | Phone – Cancellation – Unfulfilled – Duplicate Order
Used in: `*-CXL-05` · Can finish on the call? ✅ Yes

**Say:** "I can see the second order, and I understand it wasn't intended. It hasn't shipped, so I can cancel it. Or, if a second supply would be useful, I can take **35% off**, which brings it to $[discounted total]. Which would you prefer?"

---

## 2. VB only – SO New / Released

#### VB | Phone – Cancellation – SO New / Released
Used in: `VB-CXL-02` · Can finish on the call? ↪️ Handoff

**Say:** "I've checked your order, and our warehouse has already started preparing it. I want to be upfront: I can't guarantee the cancellation at this stage, but I've sent an urgent request to stop it. Our email team will update you within 24 hours."
→ Stop request in #cs-vb-lf, handoff in #cs-phone-ho.

---

## 3. Shipped

#### AB | Phone – Cancellation – Shipped
Used in: `*-CXL-03`, `-04`, `-05` (shipped) · Can finish on the call? ✅ Offers yes · ↪️ refuse/return is a handoff

**Our fault** (wrong item, damaged, late past the delivery window, our error)? Don't make offers: go to that topic's script. Only upset about the shipping fee → refund the shipping fee.

**Acknowledge + explain:** "I'm sorry, I know this isn't what you wanted to hear. Your order has already shipped, so it can no longer be canceled or intercepted; once it's with the carrier, we can't stop it. It should arrive within [delivery timeline], and you can follow it with the tracking link in your shipping email. I'm also making a note to keep an eye on it."

**Offers** (duplicate: start at 35%):
1. **25%:** "Since you wanted to cancel, I'd like to offer another option. If you keep the order, I can refund **25%**, which is $[amount] back. Would that work?"
2. **35%:** "Keeping it also saves you the trouble of refusing the package or arranging a return. I can make it **35%**, which is $[amount] back. How does that sound?"
3. **40%**, only if they ask for more: see [40% Counter](#ab--phone--cancellation--40-counter).
4. **50% final:** "I've looked at what more we can do. Since it's already on its way, I can refund **50%**, which is $[amount], and you keep everything. That's the best offer we can make. Would you like to go with that?"
- *Yes, at any step:* see [Offer Accepted](#ab--phone--cancellation--offer-accepted).
- *Still wants to cancel:* "I understand, and that's completely fine. You can refuse the package when it arrives and it will come back to us, or accept it and request a return. Our email team will send you the details within 24 hours." → handoff.

---

## 4. Any status

#### AB | Phone – Cancellation – Ask for Reason
**Say:** "I can help with that. May I ask what made you decide to cancel? If it's something I can fix, I'd like to try."

#### AB | Phone – Cancellation – 40% Counter
**When:** they ask for more than the current offer.
**Say:** "I can't do [their %], but I don't want to leave it there. I can offer **40% off**, which is $[amount] back, and you keep it. Would that work for you?"
- *Not shipped, asks for more than 40%* → handoff (needs approval).
- *Shipped, declines* → 50% final (section 3).

#### AB | Phone – Cancellation – Offer Accepted
**Say:** "Great, I'm glad we found something that works. I've applied the [25% / 35% / 40% / 50%] refund, $[amount]. It shows in 3–5 business days, and you'll get an email confirmation. Is there anything else I can help with today?"

---

