# VIP Subscription: scenarios (`VIP-`)

| Code | Scenario | Code | Scenario |
|---|---|---|---|
| [`VIP-MVC`](#vip-mvc-missed-cancellation) | Missed cancellation | [`VIP-DSP`](#vip-dsp-disputed-or-flagged-charges) | Disputed or flagged charges |
| [`VIP-DEC`](#vip-dec-declined-charge) | Declined charge | [`VIP-RTY`](#vip-rty-several-lines-on-the-bank-statement) | Several lines on the statement |
| [`VIP-PTL`](#vip-ptl-tried-to-cancel-in-the-portal) | Tried to cancel in the portal | [`VIP-TRL`](#vip-trl-still-in-the-free-trial) | Still in the free trial |
| [`VIP-2AC`](#vip-2ac-second-account-cant-be-verified) | Second account can't be verified | [`VIP-3PB`](#vip-3pb-bank-writing-for-the-customer) | Bank writing or calling for the customer |
| [`VIP-XBR`](#vip-xbr-wrote-to-the-wrong-brand) | Wrote to or called the wrong brand | [`VIP-ACC`](#vip-acc-email-or-card-change) | Email or card change |
| [`VIP-SC`](#vip-sc-store-credit-and-items) | Store credit and items | [`VIP-FAM`](#vip-fam-account-not-found) | Account not found |
| [`VIP-PRF`](#vip-prf-demands-proof-of-consent) | Demands proof of consent | [`VIP-HST`](#vip-hst-how-far-back-has-this-gone) | "How far back has this gone?" |
| [`VIP-INT`](#vip-int-asks-for-interest) | Asks for interest | [`VIP-PHN`](#vip-phn-already-handled-on-another-channel) | Already handled on another channel |
| [`VIP-REV`](#vip-rev-review-after-a-closed-ticket) | Review after a closed ticket | [`VIP-AUT`](#vip-aut-caller-isnt-the-account-holder) | 📞 Caller isn't the account holder |
| [`VIP-DRP`](#vip-drp-call-drops) | 📞 Call drops | | |

---

### VIP-MVC: Missed cancellation
- VIP should have stopped after a confirmed whole-order cancellation or return, and kept charging.
- Find the confirmed date (earlier tickets, Shopify order timeline, Reign notes).
- Refund **every** VIP charge after that date in full: CZ or SZ, mentioned or not. No offers. Path [`AB-VIP-07`](paths.md#missed-cancellation).
- To prevent it: every whole-order cancel or return discussion submits the VIP cancellation (brand cancellation and returns pages).

### VIP-DSP: Disputed or flagged charges
- We never contest a dispute: fees and our dispute ratio cost more than the refund.
- Flags to look for on each charge: Chargeback, RDR, CDRN, Ethoca, NMI / NMI Webhook ([Reign how-tos](reign.md#check-for-disputes)).
- Flag **and** Refunded → nothing to refund; tell them the bank is handling it.
- Flag, **not** Refunded → include it in the refund request.
- Flags in Reign but the customer doesn't mention a dispute → **at least L2**.
- The customer mentions or threatens a dispute → **L3** ([`AB-VIP-05`](paths.md#high-risk-l3)).
- Other undisputed charges they ask about → follow their path. Template: [Disputed Charge](email-templates.md#ab--vip--disputed-charge).

### VIP-DEC: Declined charge
- A red / declined charge didn't go through. Any pending amount is released by the bank in 3–7 business days.
- VIP still active → cancel right away, no SRO. Already cancelled → just explain ([red charge after a cancel](reign.md#read-the-charges-and-the-history)).
- Earlier charges they want refunded → follow their level. Template: [Declined Charge](email-templates.md#ab--vip--declined-charge).

### VIP-RTY: Several lines on the bank statement
- Usually declined retries, not separate charges. Check each in Reign.
- Explain they didn't complete and will be released. Same template as `VIP-DEC`.

### VIP-PTL: Tried to cancel in the portal
- Includes "the code never arrived" and "I cancelled before".
- Cancel **without** an SRO: the portal already showed one.
- Request reason: "Portal – code not sent".
- Refund asked → follow their level, minus the SRO (L1 Standard / DSC still get the credit step). Template: [Portal Cancel – Cancelled](email-templates.md#ab--vip--portal-cancel--cancelled).
- Already cancelled in the portal and they ask about a product they expected → offer the 3 items per charge first.

### VIP-TRL: Still in the free trial
- Not charged yet.
- L1 → VVR + SRO once ([Free Trial – SRO](email-templates.md#ab--vip--free-trial--sro)). Declined, or silent after the follow-up → cancel.
- RNA, L2 or L3 → cancel right away ([Free Trial – Cancelled](email-templates.md#ab--vip--free-trial--cancelled)).
- Confirm no charge will be applied.

### VIP-2AC: Second account can't be verified
- The customer can't verify a second VIP account.
- Silent cancel: request the cancellation of the second account and don't mention it in the reply.
- L3 → [`AB-VIP-05`](paths.md#high-risk-l3).

### VIP-3PB: Bank writing for the customer
- Verify first: cardholder name, last 4 digits, charge dates and amounts.
- Everything matches → L3: full refund ([`AB-VIP-05`](paths.md#high-risk-l3)).
- Doesn't match → ask for the details ([Bank Request – More Details](email-templates.md#ab--vip--bank-request--more-details)); 📞 ask them to email the brand's support address. Still unclear → tag Steve (approval needed).

### VIP-XBR: Wrote to the wrong brand
- Reply from the membership's brand email; on the phone, help them and record it under the membership's brand.
- A repeat request (they already asked the other brand): act on it without another offer.

### VIP-ACC: Email or card change
- Email typo or no access → email agents update the email in Reign themselves. 📞 Give the brand's support email.
- The card can't be changed. A new order with the new card creates a new Reign account; cancel the old membership. Template: [Email Updated](email-templates.md#ab--vip--email-updated).

### VIP-SC: Store credit and items
- Store credit and items count as a refund: **never processed in Reign**.
- Note it in the order's #cs-vip-requests thread: amount or items owed, and the date.
- When they choose items, request the shipment in the same thread: the items and the full shipping address. 📞 The phone agent can place the item order for them on the call.
- When they come back, find the note before offering anything.

### VIP-FAM: Account not found
- Check the Reign filters first ([Reign how-tos](reign.md#before-you-start-set-the-filters)).
- Ask, neutrally, whether a family member may have ordered with their card. Don't suggest they placed the order themselves. Template: [Account Not Found](email-templates.md#ab--vip--account-not-found).

### VIP-PRF: Demands proof of consent
- At least L2. Don't argue.
- One line on how VIP was added, then focus on the cancellation and refund for their path, with the amount. Template: [Proof of Consent](email-templates.md#ab--vip--proof-of-consent).
- 📞 Wants it in writing → [Wants It in Writing](phone-scripts.md#ab--phone--vip--wants-it-in-writing).

### VIP-HST: "How far back has this gone?"
- Tell them when the charges started.
- By asking, they've mentioned the older charges: CZ follows their path, SZ gets the [SZ ladder](paths.md#older-charges-sz-ladder).

### VIP-INT: Asks for interest
- We can't pay interest. Decline politely and confirm the full refund. [Interest Request](email-templates.md#ab--vip--interest-request).

### VIP-PHN: Already handled on another channel
- The phone team (or another agent) already cancelled: check the Shopify order timeline, Reign notes and #cs-vip-requests.
- Cancelled with no refund note, and a refund was asked → follow their path from the refund step.
- Still log it in the order's #cs-vip-requests thread (GR-5).

### VIP-REV: Review after a closed ticket
- A review posted after a closed cancel-only ticket → no further action.
- A review threat inside an open ticket is still L3.

### VIP-AUT: Caller isn't the account holder
- 📞 A spouse or family member can cancel if they give the account holder's full name and the order number or email.
- Refunds always go back to the original card.
- Can't verify → the account holder calls back or emails the brand's support address. [Caller Not Account Holder](phone-scripts.md#ab--phone--vip--caller-not-account-holder).

### VIP-DRP: Call drops
- 📞 An outcome already agreed → submit it and record it exactly as agreed.
- Nothing agreed → nothing to submit. Call back once if you have the number.

