# VitalBloo (VB) playbook paths

Each topic page gives the paths an agent follows, step by step. It starts from the **order stage in Deposco** and never assumes Shopify is where the change happens. Customer wording is in the [Template Library](../../toolkit/templates/README.md) and the [Scripts Library](../../toolkit/phone-scripts/README.md). These pages link to them and never copy them.

## Route (check first, every time)

One route: **Launch Fulfillment** (`VB-LF`), working in **Deposco**. Find the order's stage before you reply.

| Stage | Where you see it | What you can do | Path suffix |
|---|---|---|---|
| Unfulfilled, not in Deposco yet | Shopify (`SPY`) | Hold or change in Shopify | `-01` |
| **CO – Review / Sourced** | Deposco | Cancel the whole order or change the address **in Deposco and Shopify** (Shopify overwrites Deposco when the SO is created) | `-01` |
| **SO – New / Released** | Deposco | Nothing directly. **LF Ticket Form** in #cs-vb-lf to stop it (not guaranteed) | `-02` |
| **SO – Complete** | Deposco + tracking (`TRK`) | Shipped. Tracking only | `-03` |

- LF releases the queue at **6 AM and 12 PM MT** (2-hour buffer). Act before the next release.
- An LF Ticket Form creates two Gorgias tickets (auto-response + main LF ticket). Keep them apart from the customer's ticket.
- To the customer, LF is "our fulfillment team". Never name LF or Deposco.
- **California:** check shipping **and** billing address. Every CA request goes to #cs-ca-orders and follows the CA override on each page.

## Where requests go

| Channel | Use |
|---|---|
| #cs-order-requests | CS Order Request: cancel + refund, cancellation retention refunds, reprocess, reship, missing item, invoice, product-issue reship or refund, MBG refund for consumed bags |
| #cs-returns | Returns Log: returns, return labels, return-related partial refunds |
| #cs-ca-orders | Every California request |
| #cs-vb-lf | LF Ticket Form (stop, label 48h+, no movement 5+ days, POD) and the VB-Claims workflow |
| #cs-general | Agent Form: approvals and not-SOP-covered cases |

## Topics

| Topic | Code | Page |
|---|---|---|
| Cancellation | `VB-CXL` | [Cancellation](cancellation.md) |
| Change order | `VB-CHG` | [Change order](change-order.md) |
| Address | `VB-ADR` | [Address](address.md) |
| Delivery | `VB-DLV` | [Delivery](delivery.md) |
| Returns & refunds | `VB-RTN` | [Returns & refunds](returns.md) |
| Damaged, expired or quality issue | `VB-DMG`, `VB-QLT` | [Damaged, expired or quality issue](product-issue.md) |
| Missing or wrong item | `VB-WRG` | [Missing or wrong item](wrong-missing.md) |
| Product questions & general | `VB-GEN` | [Product questions & general](product-general.md) |
| Escalation | `AB-ESC` | all-brand: [Escalation templates](../../toolkit/templates/escalation.md) |
| Order alerts | `OA-` | all-brand: [Order Alerts playbook](../../channels/order-alerts.md) |

No exchanges (one product) and no out-of-stock path in the VB sources.

Codes and the internal note format: [Playbook codes](../../toolkit/codes.md).
