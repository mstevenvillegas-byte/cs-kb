# Mamafique (MA) playbook paths

Each topic page gives the paths an agent follows, step by step. It starts from the **route** and never assumes Shopify is where the change happens. Customer wording is in the [Template Library](../../toolkit/templates/README.md) and the [Scripts Library](../../toolkit/phone-scripts/README.md). These pages link to them and never copy them.

## Routes (check first, every time)

| Route | Fulfills | Check / act in | Contact | Code |
|---|---|---|---|---|
| ShiptQuick (US 3PL) | Leggings | ShipHero | #mamafique_shiptquick (Rocky / Lindsey) | `MA-SH` |
| Zendrop (overseas) | All non-legging items | Zendrop app in Shopify (agents change unpaid, unfulfilled orders) | /ZD Ticket in #mamafique_zendrop (Aleli) | `MA-ZD` |
| Amazon US stock | Out-of-stock leggings (backup) | MF-AMZ form | #cs-ma-amz | `MA-AMZ` |

- **Mixed orders:** handle each line item by its own route. Send one email to the customer and submit one request for the total.
- **California:** every request goes to #cs-ca-orders instead of #cs-order-requests or #cs-returns.
- **Where it ships from (to customers):** leggings "ship from the US"; Zendrop items "ship from our international warehouse". Never name Zendrop or a country.
- **Zendrop changes (Zendrop team, Dec 2026):** a Shopify hold or cancellation syncs to Zendrop, but always check the Zendrop app. **Not paid and not fulfilled in the app** → the agent makes the change there (variant, address, cancel) and checks it took, then posts a plain message in #mamafique_zendrop (order #, what changed) so Zendrop has it on record. **Paid in the app** (hold, variant or address change) or **a cancel with tracking** → send a **/ZD Ticket** in #mamafique_zendrop (Aleli handles it). The /ZD Ticket is also used for shipping updates or an ETA, and for lost, damaged or wrong items with proof; it's the same workflow as the ZD Ticket button in #cs-general. ZD Assistance isn't used: agents have the same Zendrop access as @processor. The old Inbound / Outbound order issue forms are gone. Order issues Zendrop raises: Zendrop app → Order Issues → Raised by Supplier → Awaiting Confirmation → Review. **@processor checks this tab daily**; agents don't need to.
- **How to use the tools:** Notion CX Email → Fulfillment Platforms: [ShipHero](https://app.notion.com/p/ShipHero-435282d62fc280efbae1d1dc37078679) (search, order history, hold check, address and item edits) and [Zendrop](https://app.notion.com/p/Zendrop-42f282d62fc2809bb0c0ddb88d99a545) (open it from Shopify → Apps, search by order date). Shopify stays the main reference; ShipHero and the Zendrop app confirm what synced.

## Topics

| Topic | Code | Page |
|---|---|---|
| Cancellation | `MA-CXL` | [Cancellation](cancellation.md) |
| Change order | `MA-CHG` | [Change order](change-order.md) |
| Address | `MA-ADR` | [Address](address.md) |
| Delivery | `MA-DLV` | [Delivery](delivery.md) |
| Returns & refunds | `MA-RTN` | [Returns & refunds](returns.md) |
| Exchanges | `MA-EXC` | [Exchanges](exchange.md) |
| Damaged item | `MA-DMG` | [Damaged item](damage.md) |
| Wrong or missing item | `MA-WRG` | [Wrong or missing item](wrong-missing.md) |
| Out of stock | `MA-OOS` | [Out of stock](out-of-stock.md) |
| Product questions & general | `MA-GEN`, `MA-QLT` | [Product questions & general](product-general.md) |
| Escalation | `AB-ESC` | all-brand: [Escalation templates](../../toolkit/templates/escalation.md) |
| Order alerts | `OA-` | all-brand: [Order Alerts playbook](../../channels/order-alerts.md) |

Codes and the internal note format: [Playbook codes](../../toolkit/codes.md).
