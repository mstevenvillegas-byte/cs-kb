# Phone basics (`PHN`)

Every call uses the same frame. The topic scripts (cancellation, delivery, returns and so on) fill in the middle.

**Tools on every call**

| Tool | Use |
|---|---|
| **Quo** (formerly OpenPhone) | Calls, voicemail and callbacks. |
| **Gorgias** | Check the customer's contact history while on the call: open tickets, past answers, offers already made. |
| **Shopify order timeline** | The **main call note**: what they asked, what you did or promised, path code. Also for VIP subscription concerns. |
| **Slack** | Requests, as for email (CS Order Request, #cs-general, handoff in #cs-phone-ho). |

> ⏳ **Pending:** whether phone agents process refunds themselves or request them through Slack like email. Until decided: request through Slack.

```mermaid
flowchart LR
  A[1 Open] --> B[2 Listen] --> C[3 Verify] --> D[4 Resolve<br/>topic script]
  D -->|done on the call| E[6 Confirm + close]
  D -->|needs email team| F[5 Handoff line] --> E
```

---

## 1. Open the call

#### AB | Phone – Opening
Used in: every call (`AB-PHN-01`)

**Say:** "Thank you for calling [Brand] Customer Support. My name is [name], agent number [number]. How can I help you today?"

- Always greet as the brand of the line that rang. A generic greeting loses QA points.
- If the order is on a different one of our brands, help them anyway and log it under the order's brand.

---

## 2. Listen, then 3. Verify

#### AB | Phone – Verify the Customer
Used in: every call (`AB-PHN-02`)

Let the customer finish explaining first. Then:

**Say:** "I'd be happy to help you with that. May I have your full name, and your order number or the email address you used for your order?"

- **Verified** = full name + order number, or full name + order email.
- **Has neither:** ask for the phone number or shipping ZIP on the order and search by that. Confirm the name matches before you share anything.
- **Still can't find it:** use [AB | Phone – Not Our Order](general.md#ab--phone--not-our-order).
- Never read out card details or the full address. Ask the customer to say them and confirm.

---

## 4. Hold

#### AB | Phone – Hold
Used in: any call where you need to check something (`AB-PHN-03`)

**Say before:** "Let me check that for you. May I place you on a brief hold?"
**Say after:** "Thank you so much for holding. [result]."

- Keep holds to 1–2 minutes. If it will take longer, come back and say so: "I'm still checking. May I have another minute?"
- **Customer asks for a supervisor:** "I understand. Let me speak with my supervisor quickly. May I place you on a brief hold?" Check with your lead in Slack, then come back with the resolution. You don't transfer: you take care of it yourself, or use the handoff line.

---

## 5. Handoff to the email team

Use when the path needs something you can't finish on the call: a supplier request, an Agent Form approval, photos, an invoice, a return label, or anything the topic script marks ↪️.

#### AB | Phone – Handoff to Email Team
Used in: every ↪️ step (`AB-PHN-04`)

**Say:** "I've passed this to our email team with all the details from our call, so you won't need to explain it again. They'll follow up by email within 24 hours at [email]. Is that the best email to reach you?"

- Confirm the email address on the call.
- Promise only what the path allows. Say what happens next, not the outcome ("they'll confirm the replacement", not "you'll get a refund") unless the path already allows it.
- If they need to send photos or documents: "When you get their email, just reply with the photos."

**Do (after the call):**
- Submit **Phone → Email Handoff** in #cs-phone-ho: brand, order #, customer email, reason, what you promised and by when, urgency, call date and time.
- If you also submitted a request on the call (refund, cancel, address change), do both and answer "Request already submitted?" = Yes.
- Done on the call, no follow-up needed → request workflow only, no handoff.

---

## 6. Confirm and close

#### AB | Phone – Confirm and Close
Used in: every call (`AB-PHN-05`)

**Say:**
- *Confirm:* "Just to confirm: [what you did / what happens next], and [amount] will be back on your card within 3 to 5 business days." (Leave out the refund part when there isn't one.)
- *Pre-close:* "Is there anything else I can help you with today?"
- *Close:* "Thank you for calling [Brand], [customer name]. Have a wonderful day."

---

## 7. Voicemail and callbacks

**Callback time:** call back the **same business day**. No hour target. After-hours voicemails → the next business day.

Business hours (ET): Mon–Fri 9 AM – 9 PM, Sat 9 AM – 5 PM, Sun closed.

#### AB | Phone – Callback Opening
Used in: voicemail callbacks (`AB-PHN-06`)

**Say:** "Hi, this is [name] from [Brand] Customer Support, returning your call from [day/time]. Is this a good time to talk?" → then verify (section 3) before discussing the order.

#### AB | Phone – Callback Voicemail
Used in: callback not answered (`AB-PHN-07`)

**Say:** "Hi [name], this is [name] from [Brand] Customer Support returning your call. We'll also send you an email so you can reply whenever it suits you. Thank you."

- Don't leave order details or amounts in a voicemail.
- Then send [AB | Phone – Missed Callback](../templates/phone.md#ab--phone--missed-callback) if you have their email. No email on file → try once more the next business day.

---

## 8. Hard calls

| Situation | What you do |
|---|---|
| Customer is shouting or swearing | Stay calm, acknowledge once: "I understand this is frustrating, and I want to sort it out." If abuse continues after one warning: "I want to help, but I'll need to end the call if the language continues." Then end politely and hand off. |
| Mentions bank, dispute, lawyer, BBB, a regulator or false advertising | Level 3: full refund on the call, no offers, request type ESC/HR. See [Escalation](escalation.md). |
| Call drops | Call back once right away (callback opening). No answer → callback voicemail + email. |
| Caller isn't the customer | Help only after the customer on the order confirms, or the caller verifies with the order details. |

---

