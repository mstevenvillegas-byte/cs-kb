# Address scripts (`ADR`)

> **Start here:** check the order status while the caller is on the line.
>
> | Situation | Go to |
> |---|---|
> | Not shipped yet | [1. Unfulfilled](#1-unfulfilled) |
> | **VB only:** SO – New / Released | [2. VB – SO New / Released](#2-vb-only--so-new--released) |
> | Shipped | [3. Shipped](#3-shipped) |
> | Billing address | [4. Billing](#4-billing) |

---

## 1. Unfulfilled

#### AB | Phone – Address – Unfulfilled
Used in: `*-ADR-01` · Can finish on the call? ✅ MA leggings, VB · ↪️ MA Zendrop, XinYou (handoff)

**Say:** "I can help with that. Can I get the complete new address, including any apartment or unit number, and a phone number?"
- **Read it back** word for word and check it before submitting.
- *Agent can update:* "Done, your order will ship to [address]. You'll get tracking by email once it ships."
- *Fulfillment team must confirm:* "I've put your order on hold and sent the new address to our warehouse team. Our email team will confirm within 24 hours." → handoff.

---

## 2. VB only – SO New / Released

#### VB | Phone – Address – SO New / Released
Used in: `VB-ADR-02` · Can finish on the call? ↪️ Handoff

**Say:** "Your order is already being prepared, so I can't guarantee the change, but I've sent an urgent request to stop it. Can I get the complete new address? Our email team will update you within 24 hours."
→ Stop request in #cs-vb-lf, handoff in #cs-phone-ho.

---

## 3. Shipped

#### AB | Phone – Address – Shipped
Used in: `*-ADR-03` · Can finish on the call? ✅ Yes

**Say:** "Your order has already shipped, so we can't change the address on our end. The courier is [Courier Name], and you can call them at [contact] with tracking number [number] to ask for a redirect. They decide whether they can, so it isn't guaranteed. If someone is at the original address, you can also ask them to hold it for you."
- *Wants it in writing:* send **AB | Address – Change – Shipped – Contact Courier** by email.

---

## 4. Billing

#### AB | Phone – Address – Billing
**Say:** "We can't change the billing address once an order is placed, but it doesn't affect delivery. Your order still ships to the shipping address. Would you like me to check the shipping address too?"

---

