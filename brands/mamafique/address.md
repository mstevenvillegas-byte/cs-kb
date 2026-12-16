# Mamafique: Address (`MA-ADR`)

> **Start here**
> 1. Open the order in Shopify (`SPY`). Leggings = ShiptQuick (`MA-SH`), everything else = Zendrop (`MA-ZD`).
> 2. Check the status in ShipHero / the Zendrop app.
>
> | Situation | Path |
> |---|---|
> | Customer wants a new shipping address, not shipped (incl. label created, no scans) | [MA-ADR-01](#change-address-not-shipped) |
> | Customer wants a new shipping address, shipped | [MA-ADR-03](#change-address-shipped) |
> | We found a problem with the address (order alert, warehouse) | [MA-ADR-04](#address-problem-found-by-us) |
> | Billing address | [MA-ADR-06](#billing-address) |
>
> **PO Box / APO / FPO:** no action for Mamafique (not XinYou-fulfilled).

## Rules on every path

| Rule | What to do |
|---|---|
| Complete address first | Street and number, apartment / unit, city, state, ZIP, phone. Check it (Shopify suggestion, past orders, Maps or USPS) before you submit. |
| Hold | Hold while the address is changed (leggings: hold in Shopify, then check ShipHero's **History** shows it; ShipHero then reads "Shipped", which is the hold, not a shipment). Zendrop: a Shopify hold does **not** stop Zendrop, so hold in Shopify **and** send a /ZD Ticket in #mamafique_zendrop. |
| Confirm | Tell the customer only after the change is confirmed. |
| California | Check shipping and billing. A CA address → requests go to #cs-ca-orders. |
| Timeline | Shopify timeline comment: old → new address, who changed it. |

---

## Change address, not shipped
Code: `MA-ADR-01`

**Leggings (ShiptQuick)**

| Step | Do | Customer |
|---|---|---|
| S1 | Get and check the full address. Hold in Shopify and ShipHero. | [Ask for Address](../../toolkit/templates/address.md#ab--address--change--ask-for-address) if incomplete |
| S2 | Update the address in Shopify and ShipHero. Label already created → ask Rocky / Lindsey in #mamafique_shiptquick to update or stop it. | Waiting on ShiptQuick: [Request Sent to Fulfillment Team](../../toolkit/templates/address.md#ab--address--change--request-sent-to-fulfillment-team) |
| S3 | Release the hold. Timeline comment. Close. | [Unfulfilled – Address Updated](../../toolkit/templates/address.md#ab--address--change--unfulfilled--address-updated) |
| S4 | ShiptQuick says it already shipped → [MA-ADR-03](#change-address-shipped). | [Fulfillment Team Could Not Update](../../toolkit/templates/address.md#ab--address--change--fulfillment-team-could-not-update) |

**Zendrop items**

| Step | Do | Customer |
|---|---|---|
| S1 | Get and check the full address. Hold in Shopify, then check the order in the **Zendrop app**. | [Ask for Address](../../toolkit/templates/address.md#ab--address--change--ask-for-address) if incomplete |
| S2 | **Not paid and not fulfilled in the app:** update the address in Shopify and in the Zendrop app (customer details); check it took in the app. Then post a plain message in #mamafique_zendrop (order #, what you changed) so Zendrop has it on record. **Paid in the app:** send a /ZD Ticket in #mamafique_zendrop with the new address, update Shopify too; snooze 24 hrs, follow up in the thread. | Waiting on Zendrop: [Request Sent to Fulfillment Team](../../toolkit/templates/address.md#ab--address--change--request-sent-to-fulfillment-team) |
| S3 | Done (by you or Zendrop) → timeline comment. Close. | [Unfulfilled – Address Updated](../../toolkit/templates/address.md#ab--address--change--unfulfilled--address-updated) |
| S4 | Too late / shipped → [MA-ADR-03](#change-address-shipped). | [Fulfillment Team Could Not Update](../../toolkit/templates/address.md#ab--address--change--fulfillment-team-could-not-update) |

**Mixed order:** do both. Confirm to the customer once both are done.

📞 **Phone**
- Leggings: ✅ finish on the call once Shopify and ShipHero are updated.

---

## Change address, shipped
Code: `MA-ADR-03`

| Step | Do | Customer |
|---|---|---|
| S1 | Give tracking (`TRK`) and the courier's contact for a redirect (not guaranteed). Suggest picking it up at the old address, or asking whoever is there to hold or refuse it. Snooze until delivery or update. | [Shipped – Contact Courier](../../toolkit/templates/address.md#ab--address--change--shipped--contact-courier) |
| S2 | Redirect not possible → one-time courtesy reshipment to the new address: CS Order Request (reship). Close. | [Shipped – One-Time Courtesy Reshipment](../../toolkit/templates/address.md#ab--address--change--shipped--one-time-courtesy-reshipment) |
| S3 | Comes back to sender → [Delivery](../../toolkit/templates/delivery.md#5-delivery-problem) (`MA-DLV`). | |

📞 **Phone:** ✅ S1 on the call. ↪️ hand off if a reshipment is needed later.

---

## Address problem found by us
Code: `MA-ADR-04` (from #cs-order-alerts: `OA-ADR-02` Address Issue Detected)

| Step | Do | Customer |
|---|---|---|
| S1 | Check the hold in Shopify. Try to fix it yourself: Shopify suggestion, past orders, Maps, USPS. | |
| S2 | **Fixable:** update it (leggings: Shopify + ShipHero; Zendrop: Shopify + the Zendrop app, or a /ZD Ticket if paid in the app). No email needed. | |
| S3 | **Not fixable:** email the customer. Snooze 1 day, one follow-up. | [Outbound – Incomplete Address](../../toolkit/templates/address.md#ab--address--outbound--incomplete-address) |
| S4 | Address received → as `MA-ADR-01` S2. No reply after the follow-up → keep the hold, tag "unresponsive", Shopify timeline note. | |
| S5 | Release: leggings → Shopify + ShipHero (if ShiptQuick placed the hold, ask Rocky / Lindsey). Zendrop → release in Shopify and check the app; Zendrop placed the hold → only after Zendrop confirms. | |
| — | Comment in the alert's Slack thread for every action. | |

📞 **Phone:** outbound email only. If the customer calls about it, take the address on the call and finish as `MA-ADR-01`.

---

## Billing address
Code: `MA-ADR-06`

Billing doesn't affect shipping. Reply with [Change Billing Address](../../toolkit/templates/address.md#ab--address--change-billing-address). A CA billing address makes it a California customer (#cs-ca-orders for any request).

📞 **Phone:** ✅ finish on the call.

---

## Internal note

```
CA Customer? No
Concern/s: Address change, Zendrop item, unfulfilled
Action Taken / Path: MA-ADR-01 S3 → updated by Zendrop
Checked: SPY, MA-ZD (processing)
Slack/Reign Link: [#mamafique_zendrop thread]
Status: Closed
```

