# Change order templates (`CHG`)

Covers size, color or item swaps and quantity changes. **Removing an add-on the customer didn't mean to buy is a cancellation:** use [Cancellation templates](cancellation.md) (add-on section, with retention offers). **Shipping address changes:** [Address templates](address.md).

> **Start here:** check the order status, then jump to that section.
>
> | Order status | Go to |
> |---|---|
> | Not shipped yet | [1. Unfulfilled](#1-unfulfilled) |
> | **VB only:** SO – New / Released | [2. VB – SO New / Released](#2-vb-only--so-new--released) |
> | Shipped | [3. Shipped](#3-shipped) |
>
> Not clear what they want changed? [Ask for Details](#ab--change-order--ask-for-details) first.

**Rules**
- **Hold the order** while the change is being made.
- **Confirm to the customer only after the change is confirmed** by whoever makes it.
- **Price difference:** fewer items → refund the difference. More items or a pricier item → invoice for the difference; the extra ships as a separate order.
- **Size/color swap is out of stock:** follow the Out of stock (`OOS`) flow.

**Who makes the change**

| Route | Unfulfilled | Confirm right away? |
|---|---|---|
| MA leggings (ShiptQuick) | Agent edits Shopify + ShipHero; size/qty fixes in #mamafique_shiptquick | ✅ Once both are updated |
| MA Zendrop items | Not paid in the Zendrop app: agent edits Shopify + the app. Paid: /ZD Ticket in #mamafique_zendrop | ✅ Once the app shows it · ↪️ Paid: after Zendrop confirms |
| VB (Launch Fulfillment) | Cancel and reprocess (CO – Review / Sourced); LF in #cs-vb-lf | ✅ Once reprocessed |
| XinYou brands | Shopify hold + supplier request (tag Susan and Lucy) | ↪️ After the supplier confirms |

---

## 1. Unfulfilled

```mermaid
flowchart LR
  A{What change?} -- Unclear --> ASK[Ask for Details]
  A -- Swap or fewer items --> W{Who changes it?}
  A -- More items --> INV[Invoice Sent]
  W -- Agent --> DONE[Order Updated]
  W -- Fulfillment team --> REQ[Request Sent] --> C{Confirmed?}
  C -- Yes --> DONE
  C -- No, shipped --> S[Go to 3. Shipped]
```

#### AB | Change Order – Ask for Details
Used in: `*-CHG-01 S1` · Subject: `[Brand] Order [order number] - Order Change Request`

> Hi [Customer Name],
>
> Thank you for reaching out! I've received your request to make changes to your order [order number].
>
> Could you please confirm exactly what you'd like to change? For each item, let me know the item, and the new size, color or total quantity you'd like to receive.
>
> Once I have the details, I'll review and update your order right away if possible.
>
> Kind regards,
> Customer Service Team

#### AB | Change Order – Unfulfilled – Order Updated
Used in: `*-CHG-01` last step · Subject: keep thread

> Hi [Customer Name],
>
> Thank you for reaching out. [INSERT PERSONALIZED ACKNOWLEDGEMENT].
>
> I've updated your order as requested:
>
> [Item Name]: [Original Size/Color/Quantity] → [New Size/Color/Quantity]
>
> [Fewer items or a lower price: I've also processed a refund of [Refund Amount] for the difference. Please allow 3–5 business days for it to appear in your account, depending on your bank.]
>
> Your order has been released for processing, and you'll receive a shipping confirmation email with tracking once it ships.
>
> If you have any further questions, we're always happy to help.
>
> Kind regards,
> Customer Service Team

#### VB | Change Order – Reducing Quantity – CO Review / Sourced – Order Reprocessed
Used in: `VB-CHG-01` last step · Subject: keep thread

> Hi [Customer Name],
>
> Thank you for reaching out. [INSERT PERSONALIZED ACKNOWLEDGEMENT].
>
> Your order had to be reprocessed to reflect the requested change. I've submitted the reprocessing request with the quantity of [Item Name] reduced from [Original Quantity] to [Updated Quantity].
>
> I've also submitted a refund of [Refund Amount] for the removed quantity. Please allow 3–5 business days for it to appear in your account, depending on your bank.
>
> You'll receive a new order confirmation email once processing is complete, then a shipping confirmation with tracking once it ships.
>
> If you have any further questions, we're always happy to help.
>
> Kind regards,
> Customer Service Team

#### AB | Change Order – Request Sent to Fulfillment Team
Used in: `*-CHG-01 S2` on MA Zendrop and XinYou routes · Subject: keep thread

> Hi [Customer Name],
>
> I've sent your requested change to our warehouse team and placed your order on hold in the meantime:
>
> [Item Name]: [Original] → [New]
>
> I'll follow up as soon as they confirm the update.
>
> Kind regards,
> Customer Service Team

Confirmed → **Order Updated**. Too late → section 3.

#### AB | Change Order – Adding Items – Invoice Sent
Used in: `*-CHG-02 S1` · Subject: keep thread · Snooze until paid

> Hi [Customer Name],
>
> Thank you for reaching out. [INSERT PERSONALIZED ACKNOWLEDGEMENT].
>
> We've sent the invoice for [Item Name] × [Quantity] to your email. Your current order will keep processing as scheduled to avoid delivery delays. Once the invoice is paid, the additional item(s) will be processed as a separate order and shipped separately.
>
> Please let us know once it's paid. We'll keep your ticket open in the meantime.
>
> Kind regards,
> Customer Service Team

#### VB | Change Order – Buy 2 Get 1 Not Selected – Order Reprocessed
Used in: `VB-CHG-05` · Subject: keep thread

> Hi [Customer Name],
>
> Thank you for reaching out. [INSERT PERSONALIZED ACKNOWLEDGEMENT].
>
> I've reviewed your order and the Buy 2 Get 1 bundle option wasn't selected at checkout. The promotion only applies when the bundle itself is selected; increasing the quantity of a single item doesn't apply it automatically.
>
> To include the free item at no extra cost, your order had to be reprocessed. I've submitted the request, and you'll receive a new order confirmation email once the new order is processed.
>
> We appreciate your understanding and the chance to make this right.
>
> Kind regards,
> Customer Service Team

Shipped already → Shipping & Delivery: **VB | Missing Item – Buy 2 Get 1 Courtesy Shipment** (DLV batch).

---

## 2. VB only – SO New / Released

Request the stop in #cs-vb-lf. Stopped → section 1. Not stopped → section 3.

#### VB | Change Order – SO New / Released – Stop Request Sent
Used in: `VB-CHG-04 S1` · Subject: `VitalBloo Order [order number] - Order Change Request`

> Hi [Customer Name],
>
> Thank you for reaching out. [INSERT PERSONALIZED ACKNOWLEDGEMENT].
>
> I've reviewed your order and it's already being processed. At this stage I can't guarantee the change, but I've submitted an urgent stop-shipment request to see whether it's still possible.
>
> [If the details aren't given yet: While I wait, please reply with each item you'd like to update and the new total quantity you'd like to receive for each.]
>
> I'll let you know as soon as I hear back.
>
> Kind regards,
> Customer Service Team

---

## 3. Shipped

**The process:** explain it can't be changed once shipped and give tracking. Wrong size or color once delivered → Exchanges (`EXC`); MA Zendrop items are exchanged without a return. Doesn't want it at all → [Cancellation, section 3](cancellation.md#3-shipped).

#### AB | Change Order – Shipped – Can't Change
Used in: `*-CHG-03 S1` · Subject: `[Brand] Order [order number] - Order Change Request`

> Hi [Customer Name],
>
> Thank you for reaching out. [INSERT PERSONALIZED ACKNOWLEDGEMENT].
>
> I've reviewed your order and it has already shipped, so we're no longer able to change it. Orders are processed quickly to avoid delivery delays. You can follow it here: [Tracking Link]
>
> [Swap: Once it arrives, if the size or color isn't right, just reply here and we'll help you with an exchange.]
> [Add more: If you'd like more items, you're welcome to place a new order with the items and quantities you'd like.]
> [Fewer items: If you'd prefer not to keep the extra item(s) once they arrive, reply here and we'll help with the next steps.]
>
> If you have any further questions, we're always happy to help.
>
> Kind regards,
> Customer Service Team

> ✏️ Replaces the Gorgias text that offered refuse/return straight away. Refuse or return now comes through the Cancellation flow, after retention offers.

---

## Decisions

| Question | Answer |
|---|---|
| Adding items to an unfulfilled order | Invoice, all brands; extra ships as a separate order. Invoice requested via CS Order Request |
| Fewer items on an unfulfilled order | Refund the difference. No fee, no retention offers |
| Size/color swap after delivery goes to Exchanges (`EXC`) | Yes. MA Zendrop items: no return needed (Zendrop doesn't take returns), customer keeps the original |

---

