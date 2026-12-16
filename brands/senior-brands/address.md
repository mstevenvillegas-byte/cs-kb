# Senior brands: Address (`XY-ADR`)

> **Start here**
>
> | What you see | Path |
> |---|---|
> | Unfulfilled | [XY-ADR-01](#change-not-shipped) |
> | "Info Received" / no carrier scan | [XY-ADR-02](#change-info-received) |
> | Tracking moving | [XY-ADR-03](#change-shipped) |
> | Address incomplete or can't be verified | [XY-ADR-04](#incomplete-address) |
> | P.O. Box / APO / FPO | [XY-ADR-05](#po-box) |
> | Billing address | [XY-ADR-06](#billing-address) |

## Rules on every path

| Rule | What to do |
|---|---|
| Stop first | Hold in Shopify **and** supplier ticket with the new address. A Shopify edit alone does not reach XinYou. |
| Verify | Check the new address (USPS lookup or a map) before sending it. |
| Never confirm early | Confirm only after XinYou confirms. |
| California | Requests go to #cs-ca-orders. |

---

## Change: not shipped
Code: `XY-ADR-01`

| Step | Do | Customer |
|---|---|---|
| S1 | No full address yet → ask for it. | [Ask for Address](../../toolkit/templates/address.md#ab--address--change--ask-for-address) |
| S2 | Hold, verify, update Shopify, supplier ticket with the new address. | [Request Sent to Fulfillment Team](../../toolkit/templates/address.md#ab--address--change--request-sent-to-fulfillment-team) |
| S3 | XinYou confirms → release the hold, timeline comment. Close. | [Unfulfilled – Address Updated](../../toolkit/templates/address.md#ab--address--change--unfulfilled--address-updated) |
| S4 | XinYou couldn't → [XY-ADR-03](#change-shipped). | [Fulfillment Team Could Not Update](../../toolkit/templates/address.md#ab--address--change--fulfillment-team-could-not-update) |

---

## Change: Info Received
Code: `XY-ADR-02`

| Step | Do | Customer |
|---|---|---|
| S1 | Supplier ticket with the new address (stop or relabel). Not guaranteed. | [Request Sent to Fulfillment Team](../../toolkit/templates/address.md#ab--address--change--request-sent-to-fulfillment-team) |
| S2 | Updated → close. Already with the carrier → [XY-ADR-03](#change-shipped). | [Fulfillment Team Could Not Update](../../toolkit/templates/address.md#ab--address--change--fulfillment-team-could-not-update) |

---

## Change: shipped
Code: `XY-ADR-03`

| Step | Do | Customer |
|---|---|---|
| S1 | Ask the customer to contact the courier for a redirect. | [Shipped – Contact Courier](../../toolkit/templates/address.md#ab--address--change--shipped--contact-courier) |
| S2 | Customer frustrated, redirect failed → one-time courtesy reship to the new address: supplier ticket, CS Order Request. Non-CA: not returnable. | [One-Time Courtesy Reshipment](../../toolkit/templates/address.md#ab--address--change--shipped--one-time-courtesy-reshipment) |

---

## Incomplete address
Code: `XY-ADR-04`

| Step | Do | Customer |
|---|---|---|
| S1 | Supplier ticket (stop shipment) at once, then ask the customer. | [Outbound – Incomplete Address](../../toolkit/templates/address.md#ab--address--outbound--incomplete-address) |
| S2 | Reply → [XY-ADR-01 S2](#change-not-shipped). No reply after one follow-up → [Order alerts](../../channels/order-alerts.md). | |

---

## P.O. Box
Code: `XY-ADR-05`

| Step | Do | Customer |
|---|---|---|
| S1 | XinYou can't ship to P.O. Box / APO / FPO. Hold + stop-shipment ticket, ask for a street address. | [Cannot Ship to PO Box / APO / FPO](../../toolkit/templates/address.md#xy--address--outbound--cannot-ship-to-po-box--apo--fpo) |
| S2 | Street address → [XY-ADR-01 S2](#change-not-shipped). None → [Destination not serviceable](cancellation.md#destination-not-serviceable). | |

---

## Billing address
Code: `XY-ADR-06`

| Step | Do | Customer |
|---|---|---|
| S1 | Billing address can't be changed. Valid legal or payment reason → Agent Form in #cs-general. | [Change Billing Address](../../toolkit/templates/address.md#ab--address--change-billing-address) |

---

## Internal note
```
CA Customer? Yes/No
Concern/s: Address – [change / incomplete / P.O. Box]
Action Taken / Path: XY-ADR-0N S#
Checked: SPY, TRK, [brand]-XY
Slack/Reign Link: [supplier thread]
Status: [waiting on XinYou / updated / courier redirect]
```

