# Mamafique (MA) playbook paths

Each topic page gives the paths an agent follows, step by step. It starts from the **route** and never assumes Shopify is where the change happens. Customer wording is in the [Template Library](../../toolkit/templates/README.md) and the [Scripts Library](../../toolkit/phone-scripts/README.md). These pages link to them and never copy them.

## Routes (check first, every time)

| Route | Fulfills | Check / act in | Contact | Code |
|---|---|---|---|---|
| ShiptQuick (US 3PL) | Leggings | ShipHero | #mamafique_shiptquick (Rocky / Lindsey) | `MA-SH` |
| Zendrop (overseas) | All non-legging items | Zendrop app in Shopify (agents change unpaid, unfulfilled orders) | /ZD Ticket in #mamafique_zendrop (Aleli) | `MA-ZD` |
| Amazon US stock | Out-of-stock leggings (backup) | MF-AMZ form | #cs-ma-amz | `MA-AMZ` |

### Rules on every Mamafique order

| Rule | What to do |
|---|---|
| **Mixed orders** | Handle each item by its own route. Send the customer **one** email and submit **one** request for the total. |
| **California** | Every request goes to **#cs-ca-orders**, not #cs-order-requests or #cs-returns. |
| **Where it ships from** | Leggings: "ships from the US". Zendrop items: "ships from our international warehouse". Never name Zendrop or a country. |
| **Main reference** | Shopify. ShipHero and the Zendrop app confirm what synced. |

### Zendrop items: who makes the change

A Shopify hold or cancellation syncs to Zendrop, but **always confirm in the Zendrop app**. What you do depends on what the app shows:

| The Zendrop app shows | What you do |
|---|---|
| **Not paid and not fulfilled** | Make the change yourself in the app (variant, address or cancel) and check it saved. Then post a short note in #mamafique_zendrop: order # and what changed. |
| **Paid** (hold, variant or address change) | Send a **/ZD Ticket** in #mamafique_zendrop. Aleli handles it. |
| **Cancel, and it has tracking** | Send a **/ZD Ticket** in #mamafique_zendrop. |
| **Need a shipping update or ETA** | Send a **/ZD Ticket**. |
| **Lost, damaged or wrong item** | Send a **/ZD Ticket** with the proof. |

- The /ZD Ticket works the same way as the **ZD Ticket** button in #cs-general.
- You have the same Zendrop access as @processor, so ZD Assistance and the old Inbound / Outbound order forms aren't used.
- Issues Zendrop raises (Order Issues → Raised by Supplier → Awaiting Confirmation) are reviewed daily by **@processor**. You don't need to check them.

### Tools

| Tool | Use it for | How to open it |
|---|---|---|
| **ShipHero** | Leggings: search, order history, hold check, address and item edits | [ShipHero guide](https://app.notion.com/p/ShipHero-435282d62fc280efbae1d1dc37078679) |
| **Zendrop app** | Zendrop items: status, changes, order issues | Shopify → Apps → Zendrop, search by order date. [Zendrop guide](https://app.notion.com/p/Zendrop-42f282d62fc2809bb0c0ddb88d99a545) |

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
