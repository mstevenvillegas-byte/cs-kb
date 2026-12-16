# Change order scripts (`CHG`)

Removing add-ons they didn't mean to buy → [Cancellation scripts](cancellation.md). New shipping address → [Address scripts](address.md).

> **Start here:** check the order status while the caller is on the line.
>
> | Order status | Go to |
> |---|---|
> | Not shipped yet | [1. Unfulfilled](#1-unfulfilled) |
> | **VB only:** SO – New / Released | [2. VB – SO New / Released](#2-vb-only--so-new--released) |
> | Shipped | [3. Shipped](#3-shipped) |

---

## 1. Unfulfilled

#### AB | Phone – Change Order – Unfulfilled
Used in: `*-CHG-01`, `-02` · Can finish on the call? ✅ MA leggings, VB · ↪️ MA Zendrop, XinYou, invoices (handoff)

**Say:** "I can help with that. Which item would you like to change, and what size, color or quantity would you like instead?"
- **Read the change back:** "So that's [item] from [old] to [new], is that right?"
- *Fewer items:* "Done. I've refunded $[amount] for the difference; it shows in 3–5 business days."
- *Swap, agent can update:* "Done. Your order is updated and you'll get tracking by email once it ships."
- *More items:* "I'll send you an invoice by email for the extra item(s). Your current order keeps going so it isn't delayed, and the extra ships separately once it's paid." → handoff.
- *Fulfillment team must confirm:* "I've put your order on hold and sent the change to our warehouse team. Our email team will confirm within 24 hours." → handoff.

---

## 2. VB only – SO New / Released

#### VB | Phone – Change Order – SO New / Released
Used in: `VB-CHG-04` · Can finish on the call? ↪️ Handoff

**Say:** "Your order is already being prepared, so I can't guarantee the change, but I've sent an urgent request to stop it. Our email team will update you within 24 hours."
→ Stop request in #cs-vb-lf, handoff in #cs-phone-ho.

---

## 3. Shipped

#### AB | Phone – Change Order – Shipped
Used in: `*-CHG-03` · Can finish on the call? ✅ Yes

**Say:** "Your order has already shipped, so we can't change it anymore. You can follow it with the tracking link in your shipping email."
- *Swap:* "Once it arrives, if the size or color isn't right, contact us and we'll help with an exchange."
- *More items:* "You're welcome to place a new order for the extra items."
- *Doesn't want it:* go to the [Cancellation script, Shipped](cancellation.md#3-shipped).

---

