# Escalation templates (`ESC`)

> **Start here: path first.** If the topic's path already says what to do, **follow it**. No form, no approval. Then use the levels below for the risk in the customer's words.
>
> **Orders only.** These levels are for order tickets, where most disputes can be contested. **VIP subscriptions keep the VIP playbook's own levels**, where a review or social-media threat already counts as high risk: VIP charges renew automatically, customers often don't notice them and see the charge as fraud.
>
> | Level | When | What the agent does |
> |---|---|---|
> | 🟢 **Level 1: Handle it** | Frustration, "this is a scam", asking for a manager | Not high risk. Acknowledge calmly and keep following the path, offers included |
> | 🟡 **Level 2: Ask** | A threat of a bad review **on social media**, a **vague** threat where we can't tell where it goes ("I'll post this online": Trustpilot? the BBB?), or you need an approval (above 40% when not shipped, a second reship, an exception, an early refund before the supplier confirms) | Ask in **#cs-general** (Agent Form → Inquiry: **General Question**, **Goodwill Approval** or **Not SOP covered**). Send [Checking With Our Team](#ab--escalation--checking-with-our-team), snooze, keep the ticket, act on the answer |
> | 🔴 **Level 3: High risk** | The customer says they **will or did** contact the bank or file a dispute / chargeback, go to the **BBB** or a regulator (e.g. Attorney General), get a **lawyer**, or report **false advertising**. A dispute or chargeback is **already filed**, or the bank contacts us | **Full refund, no offers, no approval, no Agent Form.** Request type **ESC/HR → High-Risk** in the CS Order Request. [High Risk – Full Refund](#ab--escalation--high-risk--full-refund) (filed dispute: [Dispute Filed – Refund Processed](#ab--escalation--dispute-filed--refund-processed)). VIP cancellation |
> | ⚫ **Escalate to Steve** | **No path covers it:** a legal letter, press contact, medical or safety emergency, fraud claim after verification, supplier claim denied | Agent Form → Inquiry: **Escalation**. [Forwarded to Management](#ab--escalation--forwarded-to-management), **no offers**, assign to Steve, keep open, step back |

**Level 3 means the words, not the mood.** An angry customer is Level 1 until they name the bank, a dispute, the BBB, a regulator, a lawyer or a false-advertising report. Context matters: if you're unsure which level it is, treat it as Level 2 and ask.

**Why Level 2 and Escalate go through the Agent Form:** it's how we track what keeps coming up.

**The Agent Form** is in **#cs-general**. Fill in: Brand · Type (Order / VIP / Other) · Inquiry · Order# · Shopify link · Ticket link · Reign link · Concern/Question (what happened, what you checked, what the customer wants).

---

## 🔴 Level 3: High risk

1. **No offers.** Don't run the ladder, even if the path has one.
2. Process the **full refund** through the CS Order Request, request type **ESC/HR → High-Risk**. XinYou and Zendrop orders: also request the refund from the supplier in the thread.
3. Send **High Risk – Full Refund**, or **Dispute Filed – Refund Processed** if a dispute is already open.
4. Submit a **VIP cancellation**.
5. Internal note: `High risk (Level 3): [the customer's words, e.g. "will dispute with my bank"]. Full refund, ESC/HR.` Close.

#### AB | Escalation – High Risk – Full Refund
Used in: Level 3 on any path · Subject: keep thread · Close

> Hi [Customer Name],
>
> Thank you for your message. I'm sorry for everything you've experienced with this order, and I understand why you're upset.
>
> We want to make this right, so I've [canceled your order and] processed a **full refund** of $[amount] to your original payment method. Depending on your bank, it can take 3–5 business days to show in your account.
>
> [Not shipped: You won't receive the package.] [Shipped or delivered: You don't need to send anything back.] [VIP: I've also canceled your membership, so there will be no further charges.]
>
> If there's anything else you need, just reply here and we'll take care of it.
>
> Kind regards,
> Customer Service Team

#### AB | Escalation – Dispute Filed – Refund Processed
Used in: Level 3 when a dispute or chargeback is already filed, or the bank contacted us · Subject: keep thread · Close

> Hi [Customer Name],
>
> Thank you for reaching out. I'm sorry this got to the point of contacting your bank, and I want to resolve it for you.
>
> I've processed a **full refund** of $[amount] to your original payment method. Depending on your bank, it can take 3–5 business days to show in your account. [You don't need to send anything back.]
>
> Since you've also opened a dispute, please let your bank know the refund has been issued so they can close the case on their end.
>
> If there's anything else you need, just reply here.
>
> Kind regards,
> Customer Service Team

> The bank already refunded you through the dispute (no refund from us): say so, and that there's no need to return the product.

---

## 🟡 Level 2: Ask

#### AB | Escalation – Checking With Our Team
Used in: `*-ESC-02 S1` (agent keeps the ticket) · Subject: keep thread · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for your patience, and for explaining everything so clearly. I want to give you the right answer, so I'm checking this with our team. I'll get back to you by [tomorrow / the end of the next business day] with an update.
>
> Kind regards,
> Customer Service Team

> ✏️ Replaces "ESC - Automated Message". For live chat or SMS, QR – 2 works too.

---

## ⚫ Escalate to Steve

1. Send **Forwarded to Management**. No offers.
2. **Assign the ticket to Steve** in Gorgias. Keep it **open**; don't snooze.
3. Agent Form in #cs-general, Inquiry **Escalation**.
4. Add the escalation internal note (below).
5. Take no further action. Steve handles it from here.

**Escalation internal note**

```
Issue Summary: [what happened, order number]
Findings: [what you checked]
Action Taken: Escalated to Steve. Ticket assigned. Agent Form submitted in #cs-general.
Customer's Current Request: [what they want]
Related Ticket/s: [links]
Link to Slack Thread: [Agent Form thread]
Status: Open – escalated. Awaiting Steve.
```

#### AB | Escalation – Forwarded to Management
Used in: `*-ESC-01 S1` · Subject: keep thread · Keep open, assign to Steve

> Hi [Customer Name],
>
> Thank you for letting us know, and I'm sorry for the frustration this has caused. [Name what they told us, in their words.]
>
> I've passed your concern, with everything you've shared, to our management team. They'll review it and get back to you directly as soon as possible.
>
> Kind regards,
> Customer Service Team

[Medical or safety emergency: add before the last line: "If you're unwell, please stop using the product and contact your healthcare provider or emergency services right away."]

---

