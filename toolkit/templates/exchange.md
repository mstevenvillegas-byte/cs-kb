# Exchange templates (`EXC`)

> **Start here:** exchanges are **Mamafique only**. VitalBloo and TrueHealthic have no exchange process → use [Returns](returns.md).
>
> | Customer is exchanging | Original item back first? | Go to |
> |---|---|---|
> | Any Zendrop item → anything | No, keeps it | [Approved – Keep Original](#ma--exchange--approved--keep-original) |
> | 1 leggings unit → anything | No, keeps it | [Approved – Keep Original](#ma--exchange--approved--keep-original) |
> | 2+ leggings units → anything | **Yes**, free prepaid label | [Approved – Return First](#ma--exchange--approved--return-first) |
> | Item already exchanged before | Not eligible | [Previously Exchanged](#ma--exchange--previously-exchanged--not-eligible) |
> | Order not delivered yet (size/colour swap) | — | [Change order](change-order.md) |

**Rules on every exchange**
- **Educate first** with the fit tips in [Returns 2a](returns.md#2a-educate-by-reason-step-1). Exchange before any return or refund.
- **Always free:** no fee, no shipping cost, no price difference, even for a different item. Never invoice an exchange.
- **Same quantity only.** Wants more items → new order + [AB | Change Order – Invoice Sent](change-order.md).
- **Any item in the collection**, not only the same style or size.
- **One exchange per item.** Once exchanged, it's final sale: no further exchange, return or refund.
- **Sale / BFCM items:** not eligible. Educate first; a one-time exception is fine if the customer insists.
- **Within 45 days of delivery**, with a comfort or fit issue (same as the [Comfort Guarantee](returns.md#2-mamafique-ma)).
- **Submit** every exchange with the CS Exchange Request form in **#cs-ma-exchanges**. Log it in the Returns Log.

```mermaid
flowchart TD
  A[Exchange request] --> P{Exchanged before?}
  P -- Yes --> NE[Previously Exchanged – Not Eligible]
  P -- No --> D[Ask Reason + Item Details]
  D --> Q{What's being sent back?}
  Q -- Zendrop item, or 1 leggings unit --> K[Approved – Keep Original] --> F[Submit in #cs-ma-exchanges] --> OP[Exchange Order Placed]
  Q -- 2+ leggings units --> R[Approved – Return First: free label] --> W[Close once logged; Octo follows up] --> F
```

---

## 1. Ask and approve

#### MA | Exchange – Ask Reason + Item Details
Used in: `MA-EXC-01 S1` · Subject: `Mamafique Order [order number] - Exchange Request` · Snooze 2 days

> Hi [Customer Name],
>
> Thank you for reaching out. I'd be happy to help with an exchange.
>
> [If no reason given: Could you tell me a bit about what isn't working with the item? It helps us find the best fit for you.]
>
> Could you also confirm the item, size and color you'd like instead? You can choose any piece from our [collection](https://mamafique.com/collections/maternity).
>
> Kind regards,
> Customer Service Team

#### MA | Exchange – Approved – Keep Original
Used in: `MA-EXC-02 S1` (any Zendrop item, or 1 leggings unit) · Subject: keep thread

> Hi [Customer Name],
>
> Good news: your exchange of the **[original item]** for the **[new item, size, color]** is approved, free of charge.
>
> There's no need to send the original back. You're welcome to keep it or gift it to another mama.
>
> [If the new item is not leggings: The new item ships from our international warehouse, so delivery takes a little longer, usually 3–10 business days after it ships.]
>
> I'll create your exchange order now, and you'll get a separate email with tracking once it ships.
>
> Kind regards,
> Customer Service Team

> ✏️ Merges the old "Zendrop Items for US Items" and "US Items for Zendrop Items" macros. The invoice for shipping is removed (exchanges are always free) and so is "overseas warehouse".

#### MA | Exchange – Approved – Return First
Used in: `MA-EXC-02 S2` (2+ leggings units) · Subject: keep thread · Close once logged (Octo follows up)

> Hi [Customer Name],
>
> Your exchange is approved, free of charge.
>
> Since you're exchanging more than one pair of leggings, we need the originals back first. I've attached a **free prepaid return label**, so there's no cost to you.
>
> Please ship the items within 7 days and let us know once they're on the way. As soon as the tracking shows they're on their way back, we'll send your **[new items, sizes, colors]**.
>
> Kind regards,
> Customer Service Team

#### MA | Exchange – Order Placed
Used in: `MA-EXC-03` once submitted in #cs-ma-exchanges · Subject: keep thread · Close

> Hi [Customer Name],
>
> Your exchange order has been created and will be processed shortly. You'll get a separate email with tracking once it ships.
>
> [If keeping the original: As a reminder, there's no need to return your original item.]
>
> Thank you for your patience, and let us know if you have any questions.
>
> Kind regards,
> Customer Service Team

## 2. Not eligible

#### MA | Exchange – Previously Exchanged – Not Eligible
Used in: `MA-EXC-01` when the item was already exchanged · Subject: keep thread

> Hi [Customer Name],
>
> Thank you for reaching out. I can see this item was already exchanged on [date]. Under our policy, once an item has been exchanged it becomes final sale, so it isn't eligible for another exchange or a refund.
>
> I'm sorry about that. Is there anything specific about the fit I can help with? A few tips can often make a real difference.
>
> Kind regards,
> Customer Service Team

Outside 45 days, no comfort issue or sale item → use the not-eligible templates in [Returns 2e](returns.md#2e-not-eligible).

---

