# Senior brands (XY) playbook paths

**One page set for six brands:** TrueHealthic (TH), Wellvi (WE), Hematos (HT), Hemaros (HR), Hemaris (HI), Karmi (KA). They share one supplier route, so the paths are the same. Where a brand differs, the step says so. Codes use `XY-`; a brand-only path uses the brand code (e.g. `HT-RTN-01`).

Customer wording is in the [Template Library](../../toolkit/templates/README.md) and the [Scripts Library](../../toolkit/phone-scripts/README.md). These pages link to them and never copy them.

## Route (check first, every time)

One route: **XinYou** (`TH-XY`, `WE-XY`, `HT-XY`, `HR-XY`, `HI-XY`, `KA-XY`), shipping from an international warehouse.

| What you see | Meaning | Path suffix |
|---|---|---|
| Shopify unfulfilled | XinYou may already be picking it. **A Shopify hold does not stop XinYou** | `-01` |
| Fulfilled, tracking "Info Received" / not scanned | Label made, not handed over. Stop is possible but not guaranteed | `-02` |
| Tracking moving (`TRK`, 17Track) | Shipped | `-03` |

### Working with XinYou

| Rule | What to do |
|---|---|
| **Supplier ticket** | Post in **#cs-xy-requests** and tag **Susan and Lucy**. Never use #truehealthic_xinyou. |
| **Order of steps** | Supplier ticket → XinYou confirms → CS Order Request → tell the customer. Never confirm a cancel, change or reship before XinYou confirms. |
| **Reply time** | 24–48 hours, Mon–Sat (Sundays and Chinese holidays don't count). Check the thread daily. |
| **No reply** | Follow up once their timeframe passes, or after 24 hours if they gave none. Still nothing → tag Steve in the thread. |
| **Refused or partial offer** | XinYou refuses, or offers only part (e.g. 50%), on a case that isn't the customer's fault → tag Steve in the thread. |
| **Reship tracking** | After the first carrier scan, add it to the Shopify fulfillment with the customer notification on. |
| **To the customer** | XinYou is "our fulfillment team" or "our warehouse team". Never name the supplier or the country. |
| **California** | Check the shipping **and** billing address. Every CA request goes to #cs-ca-orders and follows the CA rule on each page. |

## Brands at a glance

| Brand | Product | Guarantee | Notes |
|---|---|---|---|
| TH | Supplement | 60 days daily use (MBG) | TH return templates |
| WE | Wellvi: Turmeric Curcumin capsules, Buy 2 Get 1 | 30 days from delivery; damage photos accepted within the 30 days | TH paths; refunds by paths A–D, no ship-back |
| HT, HR, HI | Hematite bracelet (non-magnetic) | 99 days from delivery | Customers come through get.myhematos.com |
| KA | Abundance bracelet | 90 days from delivery | |

No physical returns for any XinYou brand. The customer keeps the item; refunds deduct **$4 per item** unless it's our or the supplier's fault.

## Where requests go

| Channel | Use |
|---|---|
| #cs-xy-requests (tag Susan and Lucy) | Supplier ticket: stop shipment, cancel, address, quantity, lost / RTS / DNR checks, reships, damaged / wrong / missing, supplier refunds |
| #cs-order-requests | CS Order Request: cancel + refund, partial refunds, reprocess, reship |
| #cs-ca-orders | Every California request |
| #cs-general | Agent Form: approvals and not-SOP-covered cases |

## Topics

| Topic | Code | Page |
|---|---|---|
| Cancellation | `XY-CXL` | [Cancellation](cancellation.md) |
| Change order | `XY-CHG` | [Change order](change-order.md) |
| Address | `XY-ADR` | [Address](address.md) |
| Delivery | `XY-DLV` | [Delivery](delivery.md) |
| Returns & refunds | `XY-RTN`, `TH-RTN` | [Returns & refunds](returns.md) |
| Damaged, wrong or missing item | `XY-DMG`, `XY-WRG` | [Damaged, wrong or missing item](product-issue.md) |
| Product questions & general | `XY-GEN` | [Product questions & general](product-general.md) |
| Escalation | `AB-ESC` | all-brand: [Escalation templates](../../toolkit/templates/escalation.md) |
| Order alerts | `OA-` | all-brand: [Order Alerts playbook](../../channels/order-alerts.md) |

No exchanges and no out-of-stock path in the XinYou sources.

Codes and the internal note format: [Playbook codes](../../toolkit/codes.md).
