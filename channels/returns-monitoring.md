# Returns monitoring (Octo)

**Octo** is the app in **#cs-returns** that follows up on every physical return, so the Gorgias ticket doesn't need to stay open while we wait for the item.

## Which returns Octo follows

| Followed by Octo | Not followed (log only) |
|---|---|
| Mamafique leggings coming back (refund, or an exchange of 2+ units) | Mamafique Zendrop items: the customer keeps them |
| VitalBloo unopened bags coming back | XinYou brands (TrueHealthic, Hematos, Hemaris, Hemaros, Karmi, Wellvi): the customer keeps the item |
| **Need RL?** = "Yes – @processor" (we send the label) or "No – Customer will use their own" | **Need RL?** = "No — no physical return" (retention refunds, keep-it refunds) |

## Timeline at a glance

<!-- timeline: returns -->

Calendar days, weekends included. **Day 0** is the day the label is posted in the thread. If the customer uses their own courier, Day 0 is the day of the request. The customer has **7 days** to send it back. We don't extend it.

| When | Octo | You |
|---|---|---|
| **Day 0** | — | Log the return in #cs-returns, send the label or return address, set expectations, then **close the ticket**. |
| **24 hours, no label yet** | Tags Steve and @processor once | Processor posts the label in the thread. |
| **Day 4** | **Return Status Check**, tags you | Check the tracking (our label) or the ticket (own courier). React. No update → send the follow-up ticket. |
| **Day 7** | **Return Final Check**, tags you | Check once more. React :truck: / :package:, or :x: if there's nothing and the customer isn't replying. |
| **Day 9**, nobody reacted | **Return request closed** (Status set to Unresponsive) | No more customer follow-up. |
| **Up to 60 days later** | Keeps watching the thread | Customer comes back or the item arrives → react. Octo reopens it and tags @processor. |

## Day 0: log it and close the ticket

1. **Log the return in #cs-returns** with the Returns Log. Set **Need RL?**:
   - "Yes – @processor" if we send the label, or
   - "No – Customer will use their own" if they ship it themselves.
2. Add a Shopify timeline comment: return approved and logged.
3. Send the customer the label (once the processor posts it) or the return address.
4. **Set expectations:** the item needs to be sent back within 7 days, and we'll take it from there once we see it moving or they send us the tracking.
5. **Close the Gorgias ticket.** Don't snooze it until the item comes back. Octo does the follow-up, and a customer reply reopens the ticket. *(December test, reviewed in early January.)*

## Day 4 and Day 7: check and react

**React, don't just comment.** Octo only reads reactions. A comment like "no movement yet" doesn't count, and the return closes on Day 9 if nobody reacts.

React on the original log or on any Octo message in the thread:

| React | When |
|---|---|
| 🚚 `:truck:` | **On its way:** tracking is moving, or the package was accepted / scanned at the carrier facility. Paste the tracking number. |
| 📦 `:package:` | **Received** at our warehouse. |
| 🚫 `:no_entry_sign:` | **No longer needed:** the customer keeps it or cancelled the return. |
| ❌ `:x:` | **Not returned:** no update and the customer isn't replying (Day 7 only). Closes the return. |

## Follow-up ticket (Day 4, no update)

1. On the Shopify order, set **Create Gorgias (Ticket)?** to **True**. A new ticket is created.
2. Assign it to yourself and apply **MF/VB Outbound | Return Follow-up — Return Within 7 Days**. Fill in the order #, refund or exchange, and **[DATE]** (shown in Octo's message: label date + 7). Send it; it closes on send. Customer wording: [Return Follow-up – Return Within 7 Days](../toolkit/templates/returns.md#ab--returns--return-follow-up--return-within-7-days).
3. Paste the ticket link in the thread.

- **Ticket not created?** If the field was already True, set it to False, save, then True again. Still nothing → create it manually, paste the link and tag Steve in the thread.
- **Customer replies on the original ticket later?** Close the original and continue on the follow-up ticket.

## Processor

| Reaction | Processor does |
|---|---|
| 🚚 or 📦 | Process the **refund or exchange** now. Don't wait for the item to arrive: moving, or accepted / scanned at the facility, is enough. |
| 🚫 `:no_entry_sign:` | Check what was agreed in the thread and update Status if needed. |
| ❌ or the Day 9 close | Nothing. No refund or exchange. Octo sets Status to Unresponsive (no processor tag). |

Then set **Status** (Refund Completed / Exchange Completed) and **Refunded Amount** in the Returns tab, and react :white_check_mark: on Octo's message.

## Returns tab (CX - Order Requests Tracker)

| Column | Meaning |
|---|---|
| Status | The refund or exchange (processor). Octo sets **Unresponsive** on :x: or the Day 9 close, and **In Progress** again on a late reaction. |
| Return Status | Where the item is: Awaiting return, Final check, Shipped back, Returned – received, Closed – no longer needed, Closed – not returned. |
| Return Update | Latest note: label sent or waiting, who reacted, tracking number, follow-up ticket link. |
| Next Check | Next check-in date. Blank = waiting for the label, or done. |

