# Address templates (`ADR`)

> **Start here:** what kind of address issue, and what's the order status?
>
> | Situation | Go to |
> |---|---|
> | Customer wants a new shipping address, order **not shipped** | [1. Unfulfilled](#1-unfulfilled) |
> | **VB only:** order is SO – New / Released | [2. VB – SO New / Released](#2-vb-only--so-new--released) |
> | Order **shipped** | [3. Shipped](#3-shipped) |
> | We found a problem with the address (alert, incomplete, PO Box) | [4. Address problem found by us](#4-address-problem-found-by-us) |
> | Customer wants to change the **billing** address | [5. Billing address](#5-billing-address) |

**Rules**
- **Get the complete address first:** street and number, apartment/unit, city, state, ZIP, phone. Check it (Shopify suggestion, past orders, Maps or USPS) before submitting.
- **Hold the order** while the address is being changed.
- **Confirm to the customer only after the change is confirmed** by whoever makes it.
- **California:** check both the shipping and billing address. A CA address goes to #cs-ca-orders.

**Who makes the change**

| Route | Unfulfilled | Can the agent confirm right away? |
|---|---|---|
| MA leggings (ShiptQuick) | Agent updates Shopify + ShipHero | ✅ Yes, once both are updated |
| MA Zendrop items | Not paid in the Zendrop app: agent updates Shopify + the app. Paid: /ZD Ticket in #mamafique_zendrop | ✅ Once the app shows it · ↪️ Paid: after Zendrop confirms |
| VB (Launch Fulfillment) | Update in Shopify, or cancel and reprocess (CO – Review / Sourced); LF in #cs-vb-lf | ✅ Once updated or reprocessed |
| XinYou brands | Shopify hold + supplier request (#cs-xy-requests, tag Susan and Lucy) | ↪️ After the supplier confirms |

---

## 1. Unfulfilled

```mermaid
flowchart LR
  A{Full new address given?} -- No --> ASK[Ask for Address]
  A -- Yes --> W{Who changes it?}
  ASK --> W
  W -- Agent --> DONE[Address Updated]
  W -- Fulfillment team --> REQ[Request Sent] --> C{Confirmed?}
  C -- Yes --> DONE
  C -- No, shipped --> S[Go to 3. Shipped]
```

#### AB | Address – Change – Ask for Address
Used in: `*-ADR-01 S1` · Subject: `[Brand] Order [order number] - Change Address Request`

> Hi [Customer Name],
>
> Thank you for reaching out. I understand you'd like to update the shipping address for your order [order number].
>
> Please reply with your complete updated shipping address in the format below:
>
> - Street name and number
> - Apartment / unit / suite number (if applicable)
> - City, state and ZIP code
> - Phone number
> - Delivery instructions (if any)
>
> Once I receive it, I'll verify and update your order right away.
>
> Kind regards,
> Customer Service Team

#### AB | Address – Change – Unfulfilled – Address Updated
Used in: `*-ADR-01` last step · Subject: keep thread

> Hi [Customer Name],
>
> Thank you for reaching out. [INSERT PERSONALIZED ACKNOWLEDGEMENT].
>
> I've confirmed your updated shipping address as follows:
>
> [Complete Updated Shipping Address]
>
> Your order has been released for processing. You'll receive a shipping confirmation email with tracking information once your order has been shipped.
>
> If you have any further questions, we're always happy to help.
>
> Kind regards,
> Customer Service Team

#### VB | Address – Change – Unfulfilled – Order Reprocessed
Used in: `VB-ADR-01` last step when the order had to be canceled and reprocessed · Subject: keep thread

> Hi [Customer Name],
>
> Thank you for reaching out. [INSERT PERSONALIZED ACKNOWLEDGEMENT].
>
> I've confirmed your updated shipping address as follows:
>
> [Complete Updated Shipping Address]
>
> Your original order was canceled to prevent it from being shipped to the incorrect address, and I've submitted it for reprocessing using the address above. You'll receive a new order confirmation email once processing is complete, then a shipping confirmation email with tracking once it ships.
>
> If you have any further questions, we're always happy to help.
>
> Kind regards,
> Customer Service Team

#### AB | Address – Change – Request Sent to Fulfillment Team
Used in: `*-ADR-01 S2` on MA Zendrop and XinYou routes · Subject: keep thread

> Hi [Customer Name],
>
> Thank you for sending your updated address:
>
> [Complete Updated Shipping Address]
>
> I've sent the change to our warehouse team and placed your order on hold in the meantime. I'll let you know as soon as they confirm the update.
>
> Kind regards,
> Customer Service Team

#### AB | Address – Change – Fulfillment Team Could Not Update
Used in: `*-ADR-01` when the warehouse replies too late · Subject: keep thread

> Hi [Customer Name],
>
> I'm following up on your request to change the shipping address for your order [order number].
>
> Our warehouse team has let us know that the address could not be updated, as your order had already reached the final stage of processing and has shipped. You can follow it here: [Tracking Link]
>
> [Then add the courier options from **Address – Change – Shipped – Contact Courier**.]
>
> Kind regards,
> Customer Service Team

Confirmed by the warehouse → **Address Updated**.

---

## 2. VB only – SO New / Released

The order is being prepared in Deposco. Request the stop in #cs-vb-lf. Stopped → section 1. Not stopped → section 3.

#### VB | Address – Change – SO New / Released – Stop Request Sent
Used in: `VB-ADR-02 S1` · Subject: `VitalBloo Order [order number] - Change Address Request`

> Hi [Customer Name],
>
> Thank you for reaching out. [INSERT PERSONALIZED ACKNOWLEDGEMENT].
>
> I've reviewed your order and it's already being processed. At this stage I can't guarantee the address change, but I've submitted an urgent stop-shipment request to see whether it's still possible.
>
> [If the new address isn't given yet: While I wait, please reply with your complete updated shipping address, including any apartment, unit or suite number, and any delivery instructions.]
>
> I'll let you know as soon as I hear back.
>
> Kind regards,
> Customer Service Team

---

## 3. Shipped

**The process**
1. Explain the address can't be changed once shipped, and give the tracking link.
2. Give the courier's contact so the customer can ask for a redirect (not guaranteed). If tracking isn't with the local courier yet, ask them to watch for it.
3. Suggest picking it up at the original address, or asking whoever is there to hold or refuse it.
4. Redirect not possible → **One-Time Courtesy Reshipment** to the new address (all brands).
5. It comes back to us (RTS) → [Delivery, section 5](delivery.md#5-delivery-problem): confirm the address, reship free the first time.

#### AB | Address – Change – Shipped – Contact Courier
Used in: `*-ADR-03 S1` · Subject: `[Brand] Order [order number] - Change Address Request`

> Hi [Customer Name],
>
> Thank you for reaching out. [INSERT PERSONALIZED ACKNOWLEDGEMENT].
>
> I've reviewed your order and it has already shipped, so we're unable to change the shipping address on our end. You can follow it here: [Tracking Link]
>
> [With local courier: You can contact the courier directly to request a delivery redirect. Redirects are up to the courier and can't be guaranteed.
> Courier: [Courier Name]
> Contact: [Phone Number, Email or Support Link]
> Tracking number: [Tracking Number]]
>
> [Not with local courier yet: Once tracking shows it with your local courier, you can contact them to request a redirect. Redirects are up to the courier and can't be guaranteed.]
>
> If possible, you can also pick up the package at the original address, or ask someone there to hold it for you.
>
> If you have any further questions, we're always happy to help.
>
> Kind regards,
> Customer Service Team

#### AB | Address – Change – Shipped – One-Time Courtesy Reshipment
Used in: `*-ADR-03 S2` when the redirect fails (all brands) · Subject: keep thread

> Hi [Customer Name],
>
> Thank you for getting back to us. [INSERT PERSONALIZED ACKNOWLEDGEMENT].
>
> [Address not given yet: To help resolve this, I can arrange a one-time courtesy reshipment. Please reply with your complete updated shipping address, including any apartment, unit or suite number, and any delivery instructions. Once I receive it, I'll verify it and submit the reshipment.]
>
> [Address given: To help resolve this, I've submitted a one-time courtesy reshipment to the following address:
>
> [Complete Updated Shipping Address]
>
> A shipping confirmation email will be sent once the reshipment has been processed.]
>
> [Not for California customers: Please note that this one-time courtesy reshipment is not eligible for return or refund.]
>
> Kind regards,
> Customer Service Team

---

## 4. Address problem found by us

From order alerts (Address Issue Detected) or the warehouse. **Fix it without contacting the customer** if Shopify's suggestion, past orders, Maps or USPS give the right address. Otherwise email. One follow-up, then keep the hold, tag "unresponsive" and leave a Shopify timeline note.

#### AB | Address – Outbound – Incomplete Address
Used in: `OA` Address Issue Detected · `*-ADR-04 S1` · Subject: `[Brand] Order [order number] - Action Required` · Snooze 1 day

> Hi [Customer Name],
>
> I'm reaching out about your recent [Brand] order [order number]. Our warehouse team found an issue with the shipping address while preparing your order, and we want to make sure it's delivered correctly. Here's what we have on file:
>
> [Shipping Address on File]
>
> Could you please confirm your complete shipping address, including:
>
> - Street number and name
> - Apartment or unit number (if applicable)
> - City, state and ZIP code
> - Phone number
>
> Once we receive it, we'll ship your order right away.
>
> Kind regards,
> Customer Service Team

#### XY | Address – Outbound – Cannot Ship to PO Box / APO / FPO
Used in: `XY-ADR-05 S1` (XinYou brands only) · Subject: `[Brand] Order [order number] - Action Required` · Snooze 1 day

> Hi [Customer Name],
>
> Thank you for your recent [Brand] order [order number]. We truly appreciate your support!
>
> Our warehouse team is preparing your order for shipment, but the address on file appears to be a P.O. Box, APO or FPO address. Unfortunately, we're unable to deliver to those locations.
>
> To make sure your package arrives without delay, please reply with an alternate physical address:
>
> - Street name and number
> - Apartment / unit / house number (if applicable)
> - City, state and ZIP code
> - Phone number
>
> Once we receive it, we'll forward it to our fulfillment team so your order can ship right away.
>
> Kind regards,
> Customer Service Team

> ✏️ Removed the hardcoded "TrueHealthic" so all XY brands can use it; "Hi there" → customer name.

Address received → section 1 (**Request Sent to Fulfillment Team**, then **Address Updated**).

---

## 5. Billing address

#### AB | Address – Change Billing Address
Used in: `*-ADR-06` · Subject: `[Brand] Order [order number] - Billing Address`

> Hi [Customer Name],
>
> Thank you for reaching out. [INSERT PERSONALIZED ACKNOWLEDGEMENT].
>
> We're unable to update the billing address once an order has been placed. The billing address is only used to verify payment and doesn't affect delivery: your order will still ship to the shipping address given at checkout.
>
> If you'd also like to change the shipping address, just reply with the complete new address and I'll check whether it can still be updated.
>
> Kind regards,
> Customer Service Team

---

## Decisions

| Question | Answer |
|---|---|
| Courtesy reshipment after a failed redirect | All brands |
| MA leggings: confirm to the customer once Shopify + ShipHero are updated | Yes, confirm once updated |

---

