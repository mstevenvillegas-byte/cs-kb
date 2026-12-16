# VIP Subscription playbook (`AB-VIP`)

VIP is its own playbook, separate from the brand pages. A customer can raise an order issue and a VIP charge in the same ticket or call: handle the order on its brand page and the VIP charge here.

| Page | What's in it |
|---|---|
| This page | How VIP works, brands, terms, levels, customer types, ground rules, who does what |
| [Paths](paths.md) | Step by step for every request (`AB-VIP-01` to `AB-VIP-07`), email and 📞 phone |
| [Scenarios](scenarios.md) | Special cases (`VIP-MVC`, `VIP-DSP`, `VIP-TRL`…) |
| [Reign how-tos](reign.md) | Find the customer, read the charges, check disputes, cancel, refund, change the rate |
| [Email templates](email-templates.md) | Every VIP reply |
| [Phone scripts](phone-scripts.md) | Every VIP call line |

The CS Hub has a **Path Finder** for this page: pick the channel, level, type, request and charges, and it shows the steps, the path code and the template or script to use.

---

## How a customer gets VIP

1. The customer orders on one of our brand sites and is enrolled in VIP with that order.
2. The checkout page says so, says they can cancel anytime, and links to the cancel portal.
3. After the free trial (10, 14 or 21 days, by brand), VIP is charged **every 28 days** until cancelled.
4. There is **no confirmation email** and **no line on the order** for VIP. Most customers first notice it on their bank statement. That's why they write or call surprised, and why we never argue.

**Never say:** "It was on the checkout page." · "You agreed to this." · "You should have read the terms." It only pushes them to the bank.

**Say instead:** "I'm sorry this wasn't clear. Let me explain what this charge is and take care of it for you."

## Brands

Say "every 28 days", never "per month". Reply and answer as the **membership's** brand, even if they wrote to or called another one of our brands.

| Brand | Code | VIP rate | SRO rate (65% off) | Free trial | Phone line | Support email | Member portal |
|---|---|---|---|---|---|---|---|
| Mamafique | `MA` | $39.99 | $13.99 | 14 days | (786) 767-7202 | support@mamafique.com | members.mamafique.com |
| TrueHealthic | `TH` | $49.99 | $17.50 | 14 days | (786) 460-4782 | support@truehealthic.com | member.truehealthic.com |
| VitalBloo | `VB` | $49.99 | $17.50 | 10 days | (786) 371-2519 · (786) 432-6557 | support@vitalbloo.com | members.vitalbloo.com |
| Wellvi | `WE` | $49.99 | $17.50 | 21 days | (754) 465-0232 | support@trywellvi.com | members.trywellvi.com |
| Hematos | `HT` | $49.99 | $17.50 | 21 days | (786) 755-3177 | support@myhematos.com | members.myhematos.com |
| Hemaros | `HR` | $49.99 | $17.50 | 21 days | (754) 231-8007 | support@myhemaros.com | members.myhemaros.com |
| Hemaris | `HI` | $49.99 | $17.50 | 21 days | (786) 957-8866 | support@myhemaris.com | members.myhemaris.com |
| Karmi | `KA` | $49.99 | $17.50 | 21 days | (786) 839-4405 | support@mykarmi.com | No portal yet |

- Hematos, Hemaros and Hemaris are three separate brands selling the same items. Hemaros replaced PureVitalic: a customer who says PureVitalic means Hemaros.
- Self-cancel link for customers: `cancel.[brand].com`.
- Items offered instead of money: any 3 items per charge from that brand's store.
- Older VIP pages write Wellvi as `WV`. In notes use `WE`, as on every other page.

---

## Terms

Use these codes in internal notes and Slack so everyone sees the path you took. Email and phone use the same terms.

### Charges (zone each charge by its own processed date in Reign)

| Code | What it means | What you do |
|---|---|---|
| `CZ` | **Critical Zone**: a VIP charge processed 0–120 days ago. The customer can still dispute it with the bank. | Once they decline the offers and want a refund, refund **every** CZ charge, mentioned or not. Name the months and total. |
| `SZ` | **Safe Zone**: processed 121+ days ago. No longer disputable. | Never bring it up. Only if the customer mentions it: the SZ ladder. |
| `UNC` | **Unclear**: "all of them", "for months". | Ask since when, then treat those as SZ (L3: refund every VIP charge). |

Count the days for each charge; don't guess from the month. A charge from Aug 10 is 116 days old on Dec 4: still CZ.

### Offers

| Code | What it is | When |
|---|---|---|
| `VVR` | **VIP Value Recap**: what VIP is and what they get (member pricing, free shipping, early access). No discount. | Before any offer, every time. |
| `SRO` | **Subscription Retention Offer**: keep VIP at 65% off, $13.99 (MA) or $17.50 (others) every 28 days. | **Once**, L1 only, for Standard, California and Gift-Giver. |
| `CRD` | **Credit before refund**: store credit or 3 items per CZ charge instead of the money back. | L1 Standard or Already discounted only, after the SRO is declined (or skipped for DSC), before the CZ refund. |
| `RSO` | **Revenue Saving Offer**, the SZ ladder, on SZ charges the customer mentioned: ① 50% refund, or store credit / 3 items per charge → ② 65% refund (supervisor wording, approved in advance) → ③ full refund. | California and Gift-Giver start at ②. RNA and L3 get ③ straight away. |

The old 60% offer is gone. Don't use it.

### Request

| Code | What it means | Example |
|---|---|---|
| `CI` | Charge inquiry: only asks what the charge is | "What is this $39.99 from Mamafique?" |
| `CO` | Cancel only: wants it stopped, no money asked | "Please cancel this, I don't want it." |
| `CR` | Cancel + refund | "Cancel it and refund me." |

### Path code

**Level · Type · Request · Charges**, e.g. `L1·CA·CR·SZ` = calm California customer, cancel + refund, mentioned older charges. Put it in every Slack question and internal note next to the `AB-VIP` path.

---

## Levels

Pick the level from the first message or the first minute of the call, and re-check it on every reply. A customer can move up.

| Level | Sounds like | Signs | You do |
|---|---|---|---|
| **L1 · Calm or confused** | "What is this charge?" · "Is this a scam?" · "I never signed up for this." | Polite or neutral, doesn't know what VIP is, asks a question | Explain the charge (VVR) → SRO once → declined: cancel and refund **all CZ**, cancel only too (L1 Standard / Already discounted asking for a refund: credit offer first) → SZ mentioned: SZ ladder ([Paths](paths.md)) |
| **L2 · Upset** | "THIS IS THEFT!!!" · "I demand proof I agreed to this." · "I'll never buy from you again." | All caps, "!!!", swearing, a long formal letter, demands proof or interest, still pushing after an offer, asks for a supervisor, dispute flags in Reign they don't mention | **No SRO.** Acknowledge, explain (VVR) → cancel and refund **all CZ** in full, and say so → SZ mentioned: SZ ladder → still insists after 65%: full refund |
| **L3 · High-Risk** | "I'm reporting this to my bank." · "I'll file with the BBB." · "My lawyer will contact you." | **Threats only:** bank dispute, chargeback or fraud report to the bank · BBB, Attorney General, lawyer · reviews, Trustpilot, social media · a bank writing or calling for them. **Also L3: pregnancy loss.** | No offers, no approval. Cancel and refund all CZ + every SZ they mentioned, any age. Unclear → every VIP charge |

- "Scam" or "fraud" on its own is L1: they don't recognize the charge. "Fraud" plus bank or dispute is L3.
- Insisting, getting angrier or asking for a supervisor is **not** L3. Move to the next step of the path. On the phone you may go straight to the full refund instead.
- Can't tell L1 from L2? Choose L2.
- Reviews and social threats are L3 here, unlike order tickets ([Escalation](../toolkit/templates/escalation.md)): customers see a renewal they didn't notice as fraud.

## Customer types

Check RNA, DSC, CA and GG first. If none applies, the customer is Standard.

| Type | Who | What changes |
|---|---|---|
| `STD` Standard | Everyone else, including customers who meant to buy only once | The full path: SRO (L1) → credit (L1, refund asked) → CZ refund → SZ ladder |
| `CA` California | Shipping **or** billing address in California | SRO once at L1 like Standard. No credit step before the CZ refund. SZ: one 65% offer → full |
| `GG` Gift-Giver | **Mamafique only**: bought for someone else | Same as California. **Cancel only:** no offer, cancel now and refund all CZ |
| `RNA` Retention not appropriate | Order cancelled or returned, product issue, medical reason, bereavement, family emergency | No offers. Be kind. Cancel and refund all CZ, and mentioned SZ in full. Pregnancy loss is L3 |
| `DSC` Already discounted | Already pays $17.50 / $13.99 | No SRO (they have it). Otherwise Standard, credit step included at L1 |

---

## Ground rules

| # | Rule | In short |
|---|---|---|
| GR-1 | **CZ: offer, then refund them all** | Offer what the path allows, once. Once they decline and ask to cancel (cancel only too), or go silent, refund every CZ charge, mentioned or not. L2: straight away. Tell them the months and the total. Goal: they never need their bank. |
| GR-2 | **SZ: never bring them up** | Only if the customer mentions older charges ("since March"): the SZ ladder. Silence after an SZ offer → no SZ refund. |
| GR-3 | **L3: never push back** | No offers, no approval. Cancel + all CZ + mentioned SZ, any age; unclear → all VIP charges. In the same reply or on the call. |
| GR-4 | **Explain, never argue, answer as the membership's brand** | VVR before any offer. Never point to the checkout page. |
| GR-5 | **Nothing is done until it's requested** | Email: submit in #cs-vip-requests before you reply. Phone: see [Who does what](#who-does-what). A request that isn't submitted is a cancellation that never happens: they're charged again, come back angrier or go to the bank, and we refund every charge since (`VIP-MVC`). |
| GR-6 | **California and Gift-Giver: lighter path** | No credit step. SZ ladder starts at 65%. |
| GR-7 | **One offer per step, then do what they asked** | Email: snooze 1 day after an offer, one follow-up, snooze 1 day, then do what they **first** asked ([Paths](paths.md#silent-after-an-offer)). Phone: one offer per step on the call. |
| GR-8 | **Don't claim an approval that didn't happen** | The one exception is the 65% SZ step: approved in advance, so the supervisor wording is allowed. |

## Who does what

| | Email | 📞 Phone |
|---|---|---|
| Reign | **View-only.** You may update the customer's VIP email yourself. | ⏳ **Pending:** the phone agent processes in Reign, or requests through Slack like email. **Until decided:** request through #cs-vip-requests like email. |
| Requests | #cs-vip-requests, tag @processor. **Search the order # first; one thread per order.** Refund: charge dates and amounts. Store credit redemption: chosen items and full shipping address. | Same channel and format. |
| Processing time | @processor handles requests within 24 hours. Refunds reach the customer in 3–5 business days. | Same. |
| When to confirm | Right after you submit, never before. | On the call, once requested ("I've put in your cancellation and refund…"). |
| Record | Internal note on the ticket. | Comment on the **Shopify order timeline**: what they asked, which charges, what was done. No tracker form. |
| Hard case | Ask in the Slack Ask Help workflow with your path code. Steve approves. Holding reply + snooze while you wait. | Hold script, ask your team lead, or hand off in #cs-phone-ho. |

**Needs approval only when:** you still can't tell the level or the charges after asking · the customer wants more than the path gives (interest, extra compensation) · a bank's request doesn't match the account · the case isn't on these pages. Everything on the path (SRO, credit, CZ refunds, SZ ladder, L3 refunds) needs no approval.

## Worked example

Seven VIP charges of $49.99, the customer writes on **Dec 4**. 120 days back is **Aug 6**.

| # | Date | Zone |
|---|---|---|
| 1 | Jun 15 | SZ |
| 2 | Jul 13 | SZ |
| 3 | Aug 10 | CZ (116 days) |
| 4 | Sep 7 | CZ |
| 5 | Oct 5 | CZ |
| 6 | Nov 2 | CZ |
| 7 | Nov 30 | CZ |

An L1 Standard customer asks about Nov 30 and wants a refund:
1. VVR + SRO ($17.50 every 28 days). Declined.
2. Cancel. Offer store credit / 3 items per charge for the five CZ charges. Declined.
3. Refund charges 3 to 7: **$249.95**, not just Nov 30. Name the months and the total.
4. Charges 1 and 2 are SZ: don't mention them. Only if they write "I've been charged since June": 50% ($49.99) or 3 items per charge → 65% ($64.99) → full ($99.98).

California, same case: step 2 is skipped, and the SZ offer starts at 65%.

---

## Internal note

```
CA Customer? No
Concern/s: VIP charge, wants cancel + refund
Action Taken / Path: AB-VIP-03 S5 (L1·STD·CR·CZ; SRO and credit declined) → cancelled + refunded 5 CZ $249.95
Checked: RGN (7 charges, 5 CZ, no flags), GRS
Slack/Reign Link: [#cs-vip-requests thread]
Status: Closed
```

