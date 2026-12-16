# Template Library

All customer templates in one place: all-brand and brand-specific, organized by topic. Playbook paths link here instead of copying template text.

> ✍️ **How we write:** opening, acknowledgement, explanation, offer and close are set out in [TONE.md](TONE.md). Every template follows it.

> ‼️ **Templates are guides, not scripts.** Before sending:
> - Replace every `[placeholder]` and remove the lines that don't apply.
> - Use the customer's name and order number.
> - Match the customer's tone: reassure a confused customer, de-escalate an angry one first.
> - Keep it natural and specific to the concern. No generic or AI-sounding replies.

---

## Topics

| Topic | Code | File |
|---|---|---|
| Cancellation | `CXL` | [cancellation.md](cancellation.md) |
| Change order | `CHG` | [change-order.md](change-order.md) |
| Address | `ADR` | [address.md](address.md) |
| Delivery issues (delay, lost, DNR, RTS) | `DLV` | [delivery.md](delivery.md) |
| Shipping Issue Alert | `SHIP` | templates in [delivery.md](delivery.md#5-delivery-problem); paths in [playbooks/order-alerts](../../channels/order-alerts.md#shipping-issue-alert) |
| Returns / refunds | `RTN` | [returns.md](returns.md) |
| Exchanges | `EXC` | [exchange.md](exchange.md) |
| Damage | `DMG` | [damage.md](damage.md) |
| Wrong or missing item | `WRG` | [wrong-missing.md](wrong-missing.md) |
| Out of stock | `OOS` | [out-of-stock.md](out-of-stock.md) |
| Quality / product questions | `QLT`, `GEN` | [product.md](product.md) |
| Escalation | `ESC` | [escalation.md](escalation.md) |
| General (follow-up, unresponsive, verification, discounts, payment) | `GEN` | [general.md](general.md) |
| Phone follow-up (handoff, missed callback) | `PHN` | [phone.md](phone.md); call scripts in [../scripts/phone-basics.md](../phone-scripts/phone-basics.md) |

Topic codes match the playbooks (`knowledge/playbooks/CODES.md`).

In **Used in**, `*` means every brand: `*-CXL-01 S3` = step 3 of path CXL-01 in each brand's playbook. Path numbers are provisional until the brand paths are built.

---

## How each topic page is laid out

1. **Start here box:** check the order status, then jump to that section.
2. **One section per status** (e.g. Unfulfilled, VB-only statuses, Shipped), each with a short flowchart and its templates.
3. **Any status:** templates used at every status (ask for reason, counter-offer, accepted).
4. **Brand-only templates** (`XY |`, `MA |`, …) at the end.

Phone scripts for the topic live in `knowledge/scripts/`, with the same sections.

Each template looks like this:

> #### AB | Topic – Situation – Step
> Used in: path codes · Subject: `[Brand] Order [order number] - …` · Snooze if any
>
> > Template text

---

## Naming

`[AB or brand code] | [Topic] – [Situation] – [Step]`

- `AB` = all brands. `XY` = all XinYou brands (TH, WE, HT, HR, HI, KA). Brand codes: `MA`, `VB`, `TH`, `WE`, `HT`, `HR`, `HI`, `KA`.
- One template per situation. No `[IF …]` blocks that make the agent pick a paragraph inside one macro.
- Subject line: `[Brand] Order [order number] - [Topic]`, so the customer sees which store it's from.

## Gorgias changes

---|---|
| 🟢 | Live as is |
| 🟡 | Live, rename or edit |
| 🔵 | New, to create |
| 🔴 | Retire (replaced or not used) |

---

## Phone scripts

Phone scripts have their own library, laid out the same way: `knowledge/scripts/`. Each script shows the same path codes as the email template for that step, so phone and email say the same thing.

Phone approach (approved 2026-12-13): no separate phone playbook pages. Each path has a short 📞 Phone block (can finish on the call, or hand off in #cs-phone-ho). One all-brand Phone Guide covers call opening, verification, handoff, voicemail and phone-only situations (`AB-PHN-`).

---

