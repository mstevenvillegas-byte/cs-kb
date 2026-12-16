# Out of stock templates (`OOS`)

> **Start here:** confirm the order is really held for stock (ShipHero hold reason, or the Zendrop team says the item is unavailable). Held for another reason (payment, address) → use that topic.
>
> | Situation | Go to |
> |---|---|
> | We found it first (warehouse says unavailable) | [Item Unavailable – Choose Another](#ma--oos--item-unavailable--choose-another) |
> | Customer asks where the order is, and it's held for stock | [Wait or Swap](#ma--oos--wait-or-swap) |
> | Customer wants to cancel | [Retention ladder](#retention-ladder-cancel-only-as-a-last-resort) |

```mermaid
flowchart TD
  A[Order held: OOS leggings] --> W[Wait or Swap]
  W -->|waits| CW[Wait Confirmed]
  W -->|swaps| SW[Swap Confirmed]
  W -->|wants to cancel| C10[$10 Store Credit]
  C10 -->|accepts| CW
  C10 -->|declines| AMZ[Ships Sooner: backup stock]
  AMZ -->|accepts| AOK[Ships Sooner – Confirmed]
  AMZ -->|declines| C15[$15 Credit + Ships Sooner]
  C15 -->|accepts| AOK
  C15 -->|declines| CX[Cancel: Whole Order – Cancelled]
```

**Rules**
- **Cancel only as a last resort.** Work the ladder in order.
- The restock date comes from the out-of-stock announcement in #cx_team (no announcement → ask Rocky / Lindsey in #mamafique_shiptquick). Never guess it.
- Backup stock is shipped through the **MF-AMZ** form in #cs-ma-amz. **Never mention Amazon** to the customer.
- Store credit is requested through a **CS Order Request** (tag Neil) with the reason, e.g. "OOS – willing to wait, $10 store credit accepted".
- Add an order note at each step (e.g. "OOS – customer willing to wait").
- Snooze 1 day after each offer. Close once the customer picks an option and the request is in.

---

## Tell the customer

#### MA | OOS – Wait or Swap
Used in: `MA-OOS-01 S1` · Subject: `Mamafique Order [order number] - Order Update` · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for reaching out, and I'm sorry your order hasn't arrived yet.
>
> I checked, and it hasn't shipped yet because the **[item / size]** is out of stock due to very high demand. We expect it back in stock around **[restock date]**, so delivery would be around **[delivery date]**.
>
> We want you to have something comfortable on the way, so here are your options:
>
> - **Option A – Wait for restock:** we'll ship your order as soon as it's back, around [restock date].
> - **Option B – Swap at no extra cost:** switch to a different size or style that's ready to ship now, like our [alternative]. You can browse the [collection here](https://mamafique.com/collections/maternity).
>
> Just let me know which you'd prefer, and I'll take care of it.
>
> Kind regards,
> Customer Service Team

#### MA | OOS – Item Unavailable – Choose Another
Used in: `MA-OOS-02 S1` (we reach out first) · Subject: `Mamafique Order [order number] - Order Update` · Snooze 1 day

> Hi [Customer Name],
>
> We're reaching out about your Mamafique order [order number]. Our warehouse team let us know that the **[color / size]** of your **[item]** is currently unavailable, and we're sorry for the inconvenience.
>
> [Color unavailable: The colors available right now are **[colors]**.]
> [Size or item unavailable: Would you like to choose another style? You can browse our [maternity collection here](https://mamafique.com/collections/maternity).]
>
> Let us know which you'd prefer, and we'll ship your updated choice as soon as possible.
>
> Kind regards,
> Customer Service Team

No reply after the follow-up, or wants to cancel → [Cancellation](cancellation.md).

#### MA | OOS – Wait Confirmed
Used in: `MA-OOS-01 S2A` · Subject: keep thread · Close

> Hi [Customer Name],
>
> Thank you so much for your patience. Your order is confirmed, and we'll ship it as soon as it's back in stock around [restock date]. We'll send your tracking the moment it's on its way.
>
> Kind regards,
> Customer Service Team

#### MA | OOS – Swap Confirmed
Used in: `MA-OOS-01 S2B` · Subject: keep thread · Close

> Hi [Customer Name],
>
> Done! We've updated your order to the **[new item / size]** at no extra cost. It'll be processed and shipped shortly, and we'll send your tracking once it's on the way.
>
> Kind regards,
> Customer Service Team

## Retention ladder (cancel only as a last resort)

#### MA | OOS – $10 Store Credit
Used in: `MA-OOS-01 S3` · Subject: keep thread · Snooze 1 day

> Hi [Customer Name],
>
> We completely understand, and we're sorry for the delay.
>
> Before we finalize anything, we'd love to offer you a **$10 store credit** as an apology. Your order would still ship around [restock date] and arrive about 3–5 business days later.
>
> Would you be open to keeping your order with the credit? We just want to make sure you're taken care of.
>
> Kind regards,
> Customer Service Team

Accepts → **Wait Confirmed** + store credit request.

#### MA | OOS – Ships Sooner Offer
Used in: `MA-OOS-01 S4` · Subject: keep thread · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for getting back to us. I did one final check, and we've found some remaining stock of your **[item / size]**.
>
> We can ship it right away, with delivery in about **3–5 business days**. Would you like us to go ahead?
>
> Kind regards,
> Customer Service Team

> ✏️ Rewritten: the playbook text said "we're already shipping it" before the customer agreed.

#### MA | OOS – Ships Sooner – Confirmed
Used in: `MA-OOS-01 S4` once accepted (no store credit on this path) · Subject: keep thread · Close

> Hi [Customer Name],
>
> That's great! Your order has been submitted and will ship shortly. You'll receive tracking once it's on the way; expect delivery within 3–5 business days.
>
> Thank you so much for your patience!
>
> Kind regards,
> Customer Service Team

#### MA | OOS – $15 Credit + Ships Sooner
Used in: `MA-OOS-01 S5` (last offer) · Subject: keep thread · Snooze 1 day

> Hi [Customer Name],
>
> We completely understand, and we appreciate your patience through all of this.
>
> Before we finalize the cancellation, we'd like to make one last offer: a **$15 store credit**, and we'll still ship your [leggings] from our remaining stock so you'd have them within 3–5 business days, plus the credit for anything you might need later.
>
> If you'd still prefer to cancel, we completely respect that and will take care of it right away. Just let us know.
>
> Kind regards,
> Customer Service Team

Accepts → **Ships Sooner – Confirmed** + two requests (store credit; MF-AMZ). Declines → [AB | Cancellation – Whole Order – Cancelled](cancellation.md).

---

