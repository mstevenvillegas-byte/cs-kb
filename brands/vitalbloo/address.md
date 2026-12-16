# VitalBloo: Address (`VB-ADR`)

> **Start here**
> 1. Open the order in Shopify (`SPY`) and find its stage in Deposco (`VB-LF`).
> 2. No full new address → [Ask for Address](../../toolkit/templates/address.md#ab--address--change--ask-for-address).
> 3. Pick the path:
>
> | Situation | Path |
> |---|---|
> | Unfulfilled or CO – Review / Sourced | [VB-ADR-01](#change-address-not-shipped) |
> | SO – New / Released | [VB-ADR-02](#change-address-so-new-or-released) |
> | Shipped | [VB-ADR-03](#change-address-shipped) |
> | We found a problem with the address (order alert) | [VB-ADR-04](#address-problem-found-by-us) |
> | Billing address | [VB-ADR-06](#billing-address) |

## Rules on every path

| Rule | What to do |
|---|---|
| Verify | The change must come from the order's email, or pass verification ([Order Verification](../../toolkit/templates/general.md#ab--general--order-verification)). |
| Shopify and Deposco | Shopify overwrites Deposco at SO creation. Update **both**. If Deposco won't take it, cancel and reprocess. |
| California | Requests go to #cs-ca-orders. |

---

## Change address, not shipped
Code: `VB-ADR-01`

| Step | Do | Customer |
|---|---|---|
| S1 | Not in Deposco yet: hold in Shopify, update the address, release. | [Address Updated](../../toolkit/templates/address.md#ab--address--change--unfulfilled--address-updated) |
| S2 | In Deposco (CO): update the address in **Deposco and Shopify**. | [Address Updated](../../toolkit/templates/address.md#ab--address--change--unfulfilled--address-updated) |
| S3 | Can't update it → cancel in Deposco and CS Order Request to reprocess with the new address. Close. | [Order Reprocessed](../../toolkit/templates/address.md#vb--address--change--unfulfilled--order-reprocessed) |

📞 **Phone:** ✅ finish on the call.

---

## Change address, SO New or Released
Code: `VB-ADR-02`

| Step | Do | Customer |
|---|---|---|
| S1 | LF Ticket Form in #cs-vb-lf: stop the order and update the address. | [SO New / Released – Stop Request Sent](../../toolkit/templates/address.md#vb--address--change--so-new--released--stop-request-sent) |
| S2 | **Updated:** confirm and close. | [Address Updated](../../toolkit/templates/address.md#ab--address--change--unfulfilled--address-updated) |
| S3 | **Not possible / shipped:** go to [VB-ADR-03](#change-address-shipped). | [Fulfillment Team Could Not Update](../../toolkit/templates/address.md#ab--address--change--fulfillment-team-could-not-update) |

📞 **Phone:** ↪️ hand off, then submit the LF Ticket Form linking the handoff.

---

## Change address, shipped
Code: `VB-ADR-03`

| Step | Do | Customer |
|---|---|---|
| S1 | Give the courier's contact to ask for a redirect (not guaranteed). Snooze 2 days. | [Shipped – Contact Courier](../../toolkit/templates/address.md#ab--address--change--shipped--contact-courier) |
| S2 | Redirect not possible → one-time courtesy reshipment to the new address (CS Order Request). | [One-Time Courtesy Reshipment](../../toolkit/templates/address.md#ab--address--change--shipped--one-time-courtesy-reshipment) |
| S3 | Package comes back to us → [Delivery: returned to sender](delivery.md#delivery-problem). | |

---

## Address problem found by us
Code: `VB-ADR-04` (from #cs-order-alerts: `OA-ADR-02`)

Ask the customer to confirm the full address, then fix it as in `VB-ADR-01` or `-02` for the stage. Template: [Outbound – Incomplete Address](../../toolkit/templates/address.md#ab--address--outbound--incomplete-address).

---

## Billing address
Code: `VB-ADR-06`

Billing address changes need Steve's approval: Agent Form in #cs-general, then follow the answer. Template: [Change Billing Address](../../toolkit/templates/address.md#ab--address--change-billing-address).

---

## Internal note

```
CA Customer? No
Concern/s: Address change, SO – New / Released
Action Taken / Path: VB-ADR-02 S2 → updated by LF
Checked: SPY, VB-LF
Slack/Reign Link: [#cs-vb-lf ticket]
Status: Closed
```

