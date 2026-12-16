# VIP Subscription: paths (`AB-VIP`)

## Start here

1. **Open the customer in Reign** ([Reign how-tos](reign.md)): every VIP charge, its processed date and zone (CZ 0–120 days, SZ 121+), dispute flags, and the Notes tab (an earlier offer, cancel attempt or refund: continue from there, never repeat it).
2. **Level, type, request, charges.** That's your path code, e.g. `L1·STD·CR·CZ`.
3. **Special case?** Check [Scenarios](scenarios.md) first (dispute flags, missed cancellation, free trial, portal attempt, bank writing…).

| Customer says / you see | Path |
|---|---|
| "What is this charge?" (no cancel asked) | [Charge inquiry](#charge-inquiry) `AB-VIP-01` |
| "Please cancel it." | [Cancel only](#cancel-only) `AB-VIP-02` |
| "Cancel and refund me." | [Cancel + refund](#cancel--refund) `AB-VIP-03` |
| "I've been charged since March" (older than 120 days) | [Older charges](#older-charges-sz-ladder) `AB-VIP-04`, after `AB-VIP-03` |
| Bank, dispute, chargeback, BBB, AG, lawyer, reviews or social media · a bank writes for them · pregnancy loss | [High-Risk](#high-risk-l3) `AB-VIP-05` |
| Order cancelled or returned, product issue, medical, bereavement, family emergency | [Retention not appropriate](#retention-not-appropriate) `AB-VIP-06` |
| VIP should have stopped when the order was cancelled or returned | [Missed cancellation](#missed-cancellation) `AB-VIP-07` |

## Rules on every path

| Rule | What to do |
|---|---|
| Who gets the SRO | **Once**, L1 only, for Standard, California and Gift-Giver. Never for L2, Already discounted, RNA, L3, a portal cancel attempt (`VIP-PTL`), a cancelled membership, or Gift-Giver cancel only |
| Credit before a CZ refund | L1 Standard and L1 Already discounted only: after the SRO (DSC: no SRO), cancel and offer store credit or 3 items per CZ charge. Not for California, Gift-Giver or L2 |
| CZ refunds | Once they want a refund: **every** CZ charge, mentioned or not. Name the months, number of charges and total (GR-1) |
| SZ charges | Never mention them. Only if the customer does: [SZ ladder](#older-charges-sz-ladder) (GR-2) |
| Requests | Email: submit in #cs-vip-requests (tag @processor, search the order # first, one thread per order), **then** reply. Phone: same, while the caller is on the line (phone processing is still pending; until decided, request it like email) |
| Offers | One per step. Email: snooze 1 day, one follow-up, snooze 1 day, then [silent rule](#silent-after-an-offer). Phone: may go to the full refund for that zone on push-back after the credit or the 50% offer |
| Level change | Re-check the level on every reply. An L3 trigger at any point → [High-Risk](#high-risk-l3) |
| Brand | Reply or answer as the membership's brand, with its rate and trial |

**California:** check shipping **and** billing address. SRO once at L1 like Standard; no credit step; SZ starts at 65%. **Gift-Giver** (Mamafique only) follows California, and a cancel-only request gets no offer.

---

## Charge inquiry
Code: `AB-VIP-01`

| Step | Do | Customer |
|---|---|---|
| S1 | Check Reign: charges, zones, flags, notes. | — |
| S2 | Set level and type. L3 → [High-Risk](#high-risk-l3). RNA → [RNA](#retention-not-appropriate). | — |
| S3 | Explain the charge and the value (VVR). L1 Standard, California, Gift-Giver: SRO once. L2: acknowledge first, no SRO. DSC: explain their rate, no SRO. | [Explain Charge – SRO](email-templates.md#ab--vip--explain-charge--sro) · L2: [Upset – Acknowledge](email-templates.md#ab--vip--upset--acknowledge) + the refund template · DSC: [Already Discounted – Explain](email-templates.md#ab--vip--already-discounted--explain) |
| S4a | Accepts → submit the rate change in #cs-vip-requests, confirm. | [SRO Accepted](email-templates.md#ab--vip--sro-accepted) |
| S4b | Declines, doesn't ask to cancel → membership stays. Close. | — |
| S4c | Now asks to cancel → [Cancel only](#cancel-only) from S4. Asks for a refund → [Cancel + refund](#cancel--refund) from S4. No second SRO. | — |
| S5 | Silent after the follow-up → close. Nothing changes. | [Follow-Up After Offer](email-templates.md#ab--vip--follow-up-after-offer) |

📞 **Phone:** ✅ finishes on the call. [Explain Charge](phone-scripts.md#ab--phone--vip--explain-charge) → [SRO Offer](phone-scripts.md#ab--phone--vip--sro-offer).

---

## Cancel only
Code: `AB-VIP-02`

| Step | Do | Customer |
|---|---|---|
| S1 | Check Reign. Already cancelled → confirm it, close. Tried the portal → [`VIP-PTL`](scenarios.md#vip-ptl-tried-to-cancel-in-the-portal). Still in the trial → [`VIP-TRL`](scenarios.md#vip-trl-still-in-the-free-trial). | — |
| S2 | L3 → [High-Risk](#high-risk-l3). RNA → [RNA](#retention-not-appropriate). **Gift-Giver** (any level below L3) → no offer: cancel and refund every CZ charge, go to S5. | GG: [Cancel + Proactive CZ Refund](email-templates.md#ab--vip--cancel--proactive-cz-refund) |
| S3 | VVR, then the SRO once (L1 Standard, California). L2: acknowledge, no SRO, go to S4c. DSC: no SRO. | [Explain Charge – SRO](email-templates.md#ab--vip--explain-charge--sro) · L2: [Upset – Acknowledge](email-templates.md#ab--vip--upset--acknowledge) + the refund template · DSC: [Already Discounted – Explain](email-templates.md#ab--vip--already-discounted--explain) |
| S4a | Accepts → submit the rate change, confirm. | [SRO Accepted](email-templates.md#ab--vip--sro-accepted) |
| S4b | **L1** declines, or silent after the follow-up → cancel **and** refund every CZ charge; tell them the months and total. No CZ charges → cancel only. | [Cancel + Proactive CZ Refund](email-templates.md#ab--vip--cancel--proactive-cz-refund) · no CZ: [Cancel Only – Confirmed](email-templates.md#ab--vip--cancel-only--confirmed) |
| S4c | **L2** → straight away: cancel **and** refund every CZ charge in full; tell them. No CZ charges → cancel only. | [Cancel + Proactive CZ Refund](email-templates.md#ab--vip--cancel--proactive-cz-refund) |
| S5 | Submit in #cs-vip-requests, then send the reply. | — |
| S6 | They come back asking for a refund → [Cancel + refund](#cancel--refund) from S4. No second SRO. | — |

📞 **Phone:** ✅ finishes on the call. [Refund All CZ](phone-scripts.md#ab--phone--vip--refund-all-cz) (no CZ charges: [Cancel Only](phone-scripts.md#ab--phone--vip--cancel-only)). L2: [Upset – Acknowledge](phone-scripts.md#ab--phone--vip--upset--acknowledge) first.

---

## Cancel + refund
Code: `AB-VIP-03`

| Step | Do | Customer |
|---|---|---|
| S1 | Check Reign: zone each charge; flags (`VIP-DSP`); notes. | — |
| S2 | L3 → [High-Risk](#high-risk-l3). RNA → [RNA](#retention-not-appropriate). Missed cancellation → [`AB-VIP-07`](#missed-cancellation). Portal attempt → no SRO, go to S4. | — |
| S3 | VVR, then the SRO once (L1 Standard, California, Gift-Giver). L2: acknowledge, no SRO, go to S4. DSC: explain their rate, no SRO. | [Explain Charge – SRO](email-templates.md#ab--vip--explain-charge--sro) · L2: [Upset – Acknowledge](email-templates.md#ab--vip--upset--acknowledge) + the refund template · DSC: [Already Discounted – Explain](email-templates.md#ab--vip--already-discounted--explain) |
| S3a | Accepts → submit the rate change, confirm. No refund. | [SRO Accepted](email-templates.md#ab--vip--sro-accepted) |
| S4 | Declined → submit the cancellation. Then: | — |
| S4a | **L1 Standard or Already discounted** → in the same reply, offer store credit or 3 items per CZ charge instead of the refund. | [Cancelled – Store Credit Offer](email-templates.md#ab--vip--cancelled--store-credit-offer) |
| S4b | **California, Gift-Giver or L2** → no credit step, go to S5. | — |
| S5 | Credit declined, S4b, or silent after the follow-up → refund **every** CZ charge in full. Name the months and total. | [Cancel + Refund All CZ](email-templates.md#ab--vip--cancel--refund-all-cz) |
| S5a | Credit accepted → note it in the order's #cs-vip-requests thread (`VIP-SC`). No refund. | [Store Credit Accepted](email-templates.md#ab--vip--store-credit-accepted) |
| S6 | They mentioned older charges → [Older charges](#older-charges-sz-ladder), in the same reply. Otherwise close. | — |

📞 **Phone:** ✅ finishes on the call. [SRO Offer](phone-scripts.md#ab--phone--vip--sro-offer) → L1 Standard / DSC: [Credit Offer](phone-scripts.md#ab--phone--vip--credit-offer) → [Refund All CZ](phone-scripts.md#ab--phone--vip--refund-all-cz). Pushes back on the credit → refund straight away.

---

## Older charges (SZ ladder)
Code: `AB-VIP-04`

Only for SZ charges (121+ days) the **customer** mentioned. CZ charges are handled first ([`AB-VIP-03`](#cancel--refund)).

| Step | Do | Customer |
|---|---|---|
| S1 | CZ charges done (refunded or credited). Older charges they mean are clear? | — |
| S2 | Unclear ("all of them", "for months") → ask since when. | [Older Charges – Ask Since When](email-templates.md#ab--vip--older-charges--ask-since-when) |
| S3 | **Standard / Already discounted:** ① 50% refund, or store credit / 3 items per charge. | [Older Charges – 50% or Credit](email-templates.md#ab--vip--older-charges--50-or-credit) |
| S3a | Credit or items accepted → note it (`VIP-SC`). | [Store Credit Accepted](email-templates.md#ab--vip--store-credit-accepted) |
| S4 | Declined or upset → ② 65% (supervisor wording, approved in advance). **California / Gift-Giver start here**, one offer. | [Older Charges – 65% Supervisor](email-templates.md#ab--vip--older-charges--65-supervisor) |
| S5 | Still insists after 65% → ③ full refund of those SZ charges. | [Older Charges – Full Refund](email-templates.md#ab--vip--older-charges--full-refund) |

- An L3 trigger at any step → full refund now ([High-Risk](#high-risk-l3)). RNA → full refund, no ladder.
- Silent after any SZ offer and the follow-up → close. No SZ refund.

📞 **Phone:** ✅ finishes on the call. [50% or Credit](phone-scripts.md#ab--phone--vip--older-charges--50-or-credit) → [65%](phone-scripts.md#ab--phone--vip--older-charges--65) → [Full Refund](phone-scripts.md#ab--phone--vip--full-refund). Push-back after ① → you may go straight to ③.

---

## High-Risk (L3)
Code: `AB-VIP-05`

| Step | Do | Customer |
|---|---|---|
| S1 | Check Reign: all VIP charges, flags. | — |
| S2 | A bank writing or calling for them → verify first ([`VIP-3PB`](scenarios.md#vip-3pb-bank-writing-for-the-customer)). | — |
| S3 | No offers, no approval. Refund every CZ charge + every SZ charge they mentioned, any age. Older charges unclear → every VIP charge. Flagged and already Refunded → not again; flagged, not Refunded → include. | — |
| S4 | Submit the cancellation and refunds, then confirm everything in one reply. | [High-Risk – Full Refund](email-templates.md#ab--vip--high-risk--full-refund) · Pregnancy loss: [Pregnancy Loss – Cancel + Full Refund](email-templates.md#ab--vip--pregnancy-loss--cancel--full-refund) |
| S5 | Close. Still threatening after the refund → tag Steve. | — |

📞 **Phone:** ✅ finishes on the call. [Full Refund](phone-scripts.md#ab--phone--vip--full-refund); pregnancy loss: [RNA – Cancel + Refund](phone-scripts.md#ab--phone--vip--rna--cancel--refund). Asked for a supervisor: [Supervisor Hold](phone-scripts.md#ab--phone--vip--supervisor-hold).

---

## Retention not appropriate
Code: `AB-VIP-06`

| Step | Do | Customer |
|---|---|---|
| S1 | Check Reign and the reason. The order was cancelled or returned **and VIP kept charging** → [Missed cancellation](#missed-cancellation). Pregnancy loss → [High-Risk](#high-risk-l3). | — |
| S2 | Acknowledge their situation kindly. Explain the charge briefly. No offers. Charge inquiry only → ask if they'd like it cancelled. | — |
| S3 | Cancel and refund every CZ charge, plus every SZ charge they mention, in full. | [RNA – Cancel + Refund](email-templates.md#ab--vip--rna--cancel--refund) |

📞 **Phone:** ✅ finishes on the call. [RNA – Cancel + Refund](phone-scripts.md#ab--phone--vip--rna--cancel--refund).

---

## Missed cancellation
Code: `AB-VIP-07` · Scenario `VIP-MVC`

| Step | Do | Customer |
|---|---|---|
| S1 | Find the date VIP should have stopped: the confirmed whole-order cancellation or return (earlier tickets, Shopify order timeline, Reign notes). | — |
| S2 | Refund **every** VIP charge after that date in full, CZ or SZ, mentioned or not. No offers. | — |
| S3 | Submit, then confirm with an apology. | [Missed Cancellation – Refund](email-templates.md#ab--vip--missed-cancellation--refund) |

📞 **Phone:** ✅ finishes on the call. [Missed Cancellation](phone-scripts.md#ab--phone--vip--missed-cancellation).

---

## Silent after an offer

Email only. After any offer: snooze 1 day → [Follow-Up After Offer](email-templates.md#ab--vip--follow-up-after-offer) → snooze 1 day → still nothing: do what they **first** asked.

| They first asked | Silent after | Do |
|---|---|---|
| Charge inquiry | SRO | Close. Nothing changes |
| Cancel only | SRO | Cancel + refund every CZ charge, and say so ([Cancel + Proactive CZ Refund](email-templates.md#ab--vip--cancel--proactive-cz-refund)) |
| Cancel + refund | SRO or credit offer | Cancel + refund every CZ charge ([Cancel + Refund All CZ](email-templates.md#ab--vip--cancel--refund-all-cz)) |
| Anything | An SZ offer | Close. No SZ refund. If they come back, continue from the same step |

---

## Internal note examples

```
CA Customer? Yes
Concern/s: VIP charges, wants cancel + refund, mentions charges since April
Action Taken / Path: AB-VIP-03 S5 → AB-VIP-04 S4 (L1·CA·CR·SZ; SRO declined; 65% on 2 SZ offered)
Checked: RGN (3 CZ $149.97 refunded, 2 SZ $99.98)
Slack/Reign Link: [#cs-vip-requests thread]
Status: Snoozed 1 day
```

```
CA Customer? No
Concern/s: VIP charge, threatened chargeback
Action Taken / Path: AB-VIP-05 S4 (L3·STD·CR·CZ) → cancelled + refunded 4 CZ $199.96
Checked: RGN (no flags), GRS
Slack/Reign Link: [#cs-vip-requests thread]
Status: Closed
```

