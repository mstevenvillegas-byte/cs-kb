# VitalBloo: Returns & refunds (`VB-RTN`)

Damaged, expired, off-quality or missing items aren't returns: [Damaged, expired or quality issue](product-issue.md) / [Missing or wrong item](wrong-missing.md).

> **Start here**
> 1. Open the order in Shopify (`SPY`). Note the **delivery date** and the number of bags. Check Gorgias for earlier return or free-bag tickets (`GRS`).
> 2. California? (order note or Gorgias notice; check shipping **and** billing address). Use the CA lines on each path.
> 3. No reason given → [No Issue – Ask Reason](../../toolkit/templates/returns.md#vb--returns--no-issue--ask-reason) (`VB-RTN-01`).
> 4. Pick the path:
>
> | Customer says | Path |
> |---|---|
> | Not working / no results / money-back guarantee | [VB-RTN-02](#not-effective-or-mbg) |
> | Just wants to return, no issue (incl. dislikes the taste) | [VB-RTN-03](#just-wants-to-return) |
> | Can't take it for a medical reason, not unwell | [VB-RTN-04](#medical-contraindication) |
> | Felt unwell after taking it | [VB-RTN-05](#adverse-reaction) |
> | Wants a COA / third-party test / compliance proof | [VB-RTN-06](#coa-or-compliance) |
> | Asks about a return or refund already in progress | [VB-RTN-07](#return-or-refund-status) |

## Rules on every path

| Rule | What to do |
|---|---|
| Window | **14 calendar days** from delivery. CA: 30 days. MBG and adverse reaction have their own rules. |
| Retention first | One offer at a time; never start at the top. |
| Asks for more than the current offer | **40% Final Offer** (all-brand rule). Above 40% → Agent Form in #cs-general. |
| RNA (no offers) | Adverse reaction, medical emergency, our verified error. Medical contraindication is deny-first (see `-04`), not RNA. |
| VIP | Submit the VIP cancellation on **every** return discussion, whatever the outcome ([VIP playbook](../../vip-subscription/README.md)). |
| Return terms | Unopened bags only, back within 7 days of approval. Prepaid label cost and processing fee are deducted. Won't pay shipping → free label (fee stays). Won't pay the fee → fee waived, own courier. |
| Refund timing | Submit the refund once tracking shows the return **delivered** to LF. Not at approval. |
| Where to submit | Standard: Returns Log in #cs-returns. CA: #cs-ca-orders. MBG refund for fully consumed bags: #cs-order-requests. |
| No reply | One follow-up, then close with the offer or return option left open. |
| Escalation | Threats alone don't escalate. Filed dispute or legal action, bank contact, serious reaction → [Escalation](../../toolkit/templates/escalation.md) / #cs-general. |

### Return follow-up (any path)

| Step | Do | Customer |
|---|---|---|
| R1 | Customer agrees to the terms → ask which method. Don't submit a refund yet. | [Standard Return Instructions](../../toolkit/templates/returns.md#vb--returns--standard-return-instructions) |
| R2 | **Prepaid label:** Returns Log (Need RL? = Yes – @processor). Send the label once the processor posts it. Back within 7 days. Close the ticket; Octo follows up ([Returns monitoring](../../channels/returns-monitoring.md)). | |
| R3 | **Own courier:** Returns Log (Need RL? = No – Customer will use their own). Give the address; they send the tracking within 7 days. Close the ticket; Octo follows up. | [Preferred Courier Return Instructions](../../toolkit/templates/returns.md#vb--returns--preferred-courier-return-instructions) |
| R4 | On its way (tracking moving, or accepted / scanned at the facility) → react :truck: in the thread. The processor refunds, minus the agreed deductions. | [Partial Refund Processed](../../toolkit/templates/returns.md#ab--returns--partial-refund-processed) / [Full Refund Processed](../../toolkit/templates/returns.md#ab--returns--full-refund-processed) |

---

## Not effective or MBG
Code: `VB-RTN-02`

MBG = 60 days of consistent daily use **and** at least 2 bags fully consumed. Days since delivery alone don't count.

| Step | Do | Customer |
|---|---|---|
| S1 | **One bag bought:** offer one free bag (only offer). Accepted → CS Order Request (free bag, same address). Declined → full refund. Close. | [One Bag – Free Bag Offer](../../toolkit/templates/returns.md#vb--returns--not-effective--one-bag--free-bag-offer) |
| S2 | **More than one bag:** educate, ask how long, bags consumed, bags unopened, photo of bags on hand (don't re-ask what they gave). Snooze 1 day. | [Educate + Usage Questions](../../toolkit/templates/returns.md#vb--returns--not-effective--educate--usage-questions) |
| S3 | **MBG not met:** encourage consistent use (never agree it doesn't work). Wants a refund → 25%. | [Consistent Use + 25%](../../toolkit/templates/returns.md#vb--returns--not-effective--consistent-use--25) |
| S4 | Declined → 35%. Asks for more → 40%. Otherwise → refund consumed bags, return unopened bags (Return follow-up). | [35% Refund Offer](../../toolkit/templates/returns.md#vb--returns--not-effective--35-refund-offer) · [40% Final Offer](../../toolkit/templates/returns.md#ab--returns--40-final-offer) |
| S5 | **MBG met, all bags consumed:** ask for the MBG documentation. Verified → refund consumed bags, **no fee** (#cs-order-requests). | [MBG – Documentation Request](../../toolkit/templates/returns.md#vb--returns--mbg--documentation-request) |
| S6 | No documentation → 35% of the order → 40% final → #cs-general. | [No Documentation – 35%](../../toolkit/templates/returns.md#vb--returns--mbg--no-documentation--35-refund-offer) · [No Documentation – 40%](../../toolkit/templates/returns.md#vb--returns--mbg--no-documentation--40-final-offer) |
| S7 | **MBG met, some bags unopened:** refund consumed bags (no fee), return the unopened ones (Return follow-up). | [Consumed Bags Refund + Unopened Bags Return](../../toolkit/templates/returns.md#vb--returns--mbg--consumed-bags-refund--unopened-bags-return) |

**California:** same steps; requests in #cs-ca-orders.

---

## Just wants to return
Code: `VB-RTN-03`

| Step | Do | Customer |
|---|---|---|
| S1 | Don't agree to the return yet. Ask the reason. A real product issue → that path. | [No Issue – Ask Reason](../../toolkit/templates/returns.md#vb--returns--no-issue--ask-reason) |
| S2 | **Within 14 days:** offer 25%. Snooze 1 day. | [No Issue – 25%](../../toolkit/templates/returns.md#vb--returns--no-issue--25-retention-offer) |
| S3 | Declined → 35%. Asks for more → 40%. Otherwise → photo of all products on hand → approve the return (Return follow-up). Opened or used bags aren't refunded. | [No Issue – 35%](../../toolkit/templates/returns.md#vb--returns--no-issue--35-retention-offer) |
| S4 | **Over 14 days:** explain the window. Frustrated → 15% goodwill. Still insists → Agent Form in #cs-general to allow the return. | [Outside 14-Day Window](../../toolkit/templates/returns.md#vb--returns--outside-14-day-window) · [15% Goodwill](../../toolkit/templates/returns.md#vb--returns--outside-14-day-window--15-goodwill) |

**California (up to 30 days):** one 35% offer → (40% if asked) → photo → return. Over 30 days → outside the window.

---

## Medical contraindication
Code: `VB-RTN-04`

| Step | Do | Customer |
|---|---|---|
| S1 | Deny first: a contraindication isn't a defect and isn't covered. Don't question their doctor. | [Medical Contraindication – Policy](../../toolkit/templates/returns.md#vb--returns--medical-contraindication--policy) |
| S2 | Insists → 15% courtesy refund, best and final. | [15% Courtesy Refund](../../toolkit/templates/returns.md#vb--returns--medical-contraindication--15-courtesy-refund) |
| S3 | Declined → photo of bags on hand → return unopened bags (Return follow-up). | |

**California:** offer the 15% in the first reply, then the return.

---

## Adverse reaction
Code: `VB-RTN-05`

No offers. This is a documentation flow first. Decide by what the customer asks.

| Step | Do | Customer |
|---|---|---|
| S0 | **Mild or unclear, mentioned only, no refund asked:** stop use, see a doctor if it continues. Close. | [Reaction – Mentioned Only](../../toolkit/templates/returns.md#ab--returns--reaction--mentioned-only) |
| S1 | Tell them to stop using it. Ask for: gummies taken and when, other supplements or medication, symptoms and when they started, opened and unopened bags, photo of all bags with the **batch / lot code** visible. Don't go on without the lot photo. | [Adverse Reaction – Information Request](../../toolkit/templates/returns.md#vb--returns--adverse-reaction--information-request) |
| S2 | Share the details for quality review (see the template section note). | |
| S3 | **Mild or unclear, refund asked:** after the lot number and photo, refund the **unopened** bags minus $4 per item once they're back. | [Mild Reaction – Unopened Bags Back](../../toolkit/templates/returns.md#vb--returns--mild-reaction--unopened-bags-back) |
| S4 | **Severe or clear:** details to the quality partners via #cs-vb-lf → full refund of the order once the unopened bags are back. | [Full Refund After Return](../../toolkit/templates/returns.md#vb--returns--adverse-reaction--full-refund-after-return) |
| S5 | **Serious, medical attention or hospital:** Agent Form in #cs-general at once. | [Escalation – Forwarded to Management](../../toolkit/templates/escalation.md#ab--escalation--forwarded-to-management) |

**California:** full refund whatever the severity, unopened bags returned.

---

## COA or compliance
Code: `VB-RTN-06`

| Step | Do | Customer |
|---|---|---|
| S1 | Explain supplement rules, quality control and what documents are available. | [COA Request – Explanation](../../toolkit/templates/returns.md#vb--returns--coa-request--explanation) |
| S2 | Insists on a refund → 25% → 35%. Asks for more → 40%. Otherwise → photo → return (Return follow-up). | [COA – 25%](../../toolkit/templates/returns.md#vb--returns--coa-request--25-retention-offer) · [COA – 35%](../../toolkit/templates/returns.md#vb--returns--coa-request--35-retention-offer) |

**California:** follows the CA no-issue ladder (one 35% offer).

---

## Return or refund status
Code: `VB-RTN-07`

- LF processes returns in about **3 business days** after arrival (SLA up to 7). Check the Customer Return linked to the SO in Deposco (`VB-LF`) for the receipt date and condition.
- Refund sent but not received: under 5 business days → ask them to wait (3–5 business days); 5+ → [Investigation Opened](../../toolkit/templates/returns.md#ab--refund--not-received--investigation-opened).

---

## Internal note

```
CA Customer? No
Concern/s: Not effective, 3 bags, 5 weeks of use
Action Taken / Path: VB-RTN-02 S4 (25% and 35% declined) → return approved, 1 unopened bag
Checked: SPY, GRS, VB-LF
Slack/Reign Link: [#cs-returns thread]
Status: Snoozed (waiting for return tracking)
```

