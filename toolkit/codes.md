# Playbook Codes — Reference (all brands)

**Who uses this:** email and phone agents (to write internal notes), the QA agent (to check the path in a note against the playbook), the SOP-writing agent (to name every path it writes), and the future CS AI agent.

**Why:** an agent writes the code of the process they followed and the systems they checked, instead of typing every step. For example: `Checked SPY, MA-SH → MA-CXL-01 S3 → cancelled`. Anyone can open the playbook, search the code and see exactly what was done.

One system for every brand. A code means the same thing in every playbook.

---

## 1. Brand codes

These are the official codes from `knowledge/brands-master.md`. Don't make up new ones.

| Code | Brand | Fulfillment |
|---|---|---|
| `MA` | Mamafique | ShiptQuick (ShipHero), Zendrop, Amazon US stock |
| `VB` | VitalBloo | Launch Fulfillment |
| `TH` | TrueHealthic | XinYou |
| `WE` | Wellvi | XinYou |
| `HT` | Hematos | XinYou |
| `HR` | Hemaros | XinYou |
| `HI` | Hemaris | XinYou |
| `KA` | Karmi | XinYou |

Two more scopes are used in path codes:
- `AB`: all brands, the same process for every brand (e.g. unsubscribe, VIP)
- `XY`: all XinYou brands (TH, WE, HT, HR, HI, KA), for a process or template they share
- `OA`: order alerts in #cs-order-alerts

---

## 2. System codes: where the agent checked or acted

**Rule:** shared tools have no prefix. Fulfillment systems always take the brand code, so the note shows which brand's route was checked.

| Code | System |
|---|---|
| `SPY` | Shopify (order, timeline, hold) |
| `GRS` | Gorgias (ticket history, past tickets) |
| `TRK` | Tracking: ParcelPanel or the carrier's local site |
| `RGN` | Reign / Phoenix (VIP, subscriptions, charges) |
| `MA-SH` | Mamafique: ShiptQuick, checked in ShipHero |
| `MA-ZD` | Mamafique: Zendrop (agent changes unpaid orders in the app; paid → /ZD Ticket) |
| `MA-AMZ` | Mamafique: Amazon US stock (MF-AMZ form) |
| `VB-LF` | VitalBloo: Launch Fulfillment (#cs-vb-lf) |
| `TH-XY`, `WE-XY`, `HT-XY`, `HR-XY`, `HI-XY`, `KA-XY` | XinYou, per brand |

When a new brand or fulfillment route is added, add its code here first.

---

## 3. Path codes: which process the agent followed

**Format:** `[scope]-[topic]-[number]`, plus an optional step: ` S[step]`

| Part | What it is | Example |
|---|---|---|
| Scope | Brand code, `AB`, `XY` or `OA` | `MA` |
| Topic | 3–4 letters from the topic list below | `CXL` |
| Number | 2 digits; one per path within that topic | `01` |
| Step (optional) | The numbered step in the path where the case ended | `S3` |

Examples:
- `MA-CXL-01`: Mamafique, cancellation, path 01 (e.g. unfulfilled order)
- `MA-RTN-01 S4`: Mamafique return, ended at step 4 (40% offer)
- `AB-UNS-01`: unsubscribe, all brands
- `OA-SHIP-04`: order alert, Shipping Issue Alert, returned to sender

### Topic codes

| Code | Topic | Code | Topic |
|---|---|---|---|
| `CXL` | Cancellation | `RTN` | Return / refund request |
| `CHG` | Change order (size, color, qty, add/remove) | `EXC` | Exchange |
| `ADR` | Address change / address issue | `DMG` | Damaged item |
| `DLV` | Delivery issue: delay, lost, DNR, RTS | `WRG` | Wrong or missing item |
| `OOS` | Out of stock | `QLT` | Quality / product doesn't work |
| `VIP` | VIP membership | `UNS` | Unsubscribe |
| `ESC` | Escalation / high risk (chargeback, BBB, legal, social) | `GEN` | General info / product question |
| `PHN` | Phone handoff | `SHIP` | Shipping Issue Alert (`OA` only) |
| `UNF` | Unfulfilled order alert (`OA` only) | | |

A new topic is added here first, never made up inside a brand page.

### Gaps

| Code | Use |
|---|---|

---

## 3b. Template names

Templates use the same scope codes as paths, so agents see at a glance whether a template is for all brands or one brand.

**Format:** `[AB or brand code] | [Topic] – [Situation] – [Step]`

- `AB | Cancellation – Whole Order – Unfulfilled – 25% Retention Offer`
- `MA | Returns – Too Snug – Exchange Offer`

The full list lives in the Template Library (`knowledge/templates/`). Each template shows which paths use it.

---

## 4. Order alert codes

| Code | Alert / situation |
|---|---|
| `OA-UNF-01` | Unfulfilled order (48+ hrs) |
| `OA-UNF-02` | Unfulfilled after hold release (48+ hrs) |
| `OA-UNF-03` | VitalBloo unfulfilled 5+ days |
| `OA-HLD-01` | Held order, 7 days |
| `OA-ADR-01` | P.O. Box shipping address detected |
| `OA-ADR-02` | Address validation (error and warning) |
| `OA-ADR-03` | VitalBloo possible P.O. Box missed (UniUni risk) |
| `OA-PHN-01` | Phone team alert (Helpfully only; retired when the in-house phone team launches) |
| `OA-SHIP-01` | Shipping Issue Alert: Ready for pickup |
| `OA-SHIP-02` | Shipping Issue Alert: Failed attempt |
| `OA-SHIP-03` | Shipping Issue Alert: Failed attempt – Invalid address |
| `OA-SHIP-04` | Shipping Issue Alert: Returning / Returned to sender |
| `OA-SHIP-05` | Shipping Issue Alert: Exception – Exception |
| `OA-SHIP-06` | Shipping Issue Alert: Already delivered or resolved |

Social media (Brandwise): `SOC-CMT-01` comments · `SOC-DM-01` direct messages · `SOC-ESC-01` escalating messages ([Social media in Brandwise](../channels/social-media.md)).

VIP Subscription ([VIP Subscription playbook](../vip-subscription/README.md)), all brands, email and phone:
- Paths: `AB-VIP-01` charge inquiry · `AB-VIP-02` cancel only · `AB-VIP-03` cancel + refund (CZ) · `AB-VIP-04` older charges (SZ ladder) · `AB-VIP-05` High-Risk (L3) · `AB-VIP-06` retention not appropriate · `AB-VIP-07` missed cancellation.
- Path code next to it: Level · Type · Request · Charges, e.g. `L1·CA·CR·SZ` (levels `L1`–`L3`; types `STD` `CA` `GG` `RNA` `DSC`; requests `CI` `CO` `CR`; charges `CZ` `SZ` `UNC`).
- Scenario cards: `VIP-MVC` `VIP-DSP` `VIP-DEC` `VIP-RTY` `VIP-PTL` `VIP-TRL` `VIP-2AC` `VIP-3PB` `VIP-XBR` `VIP-ACC` `VIP-SC` `VIP-FAM` `VIP-PRF` `VIP-HST` `VIP-INT` `VIP-PHN` `VIP-REV` `VIP-AUT` `VIP-DRP` ([VIP Subscription: scenarios](../vip-subscription/scenarios.md)).

---

## 5. Writing notes with codes

The internal note keeps the format from the Slack and Email Guidelines with two changes: **Action Taken / Path** (what you did, led by the playbook code and step) and a **Checked** line. The link line is **Slack/Reign Link**.

```
CA Customer? No
Concern/s: Cancel request, order unfulfilled
Action Taken / Path: MA-CXL-01 S3 (25% and 35% declined) → cancelled
Checked: SPY, MA-SH (not picked yet)
Slack/Reign Link: [link]
Status: Closed
```

Short version for a Slack thread comment:

```
OA-SHIP-04 – checked TRK; emailed cx to confirm address for reship: [ticket link]
```

Rules:
1. **One Path line per path followed.** If the case moved to another path (e.g. RTS turned into a refund request), list both in order: `MA-DLV-03 → MA-RTN-01 S2`.
2. **Add the step** when the path has an offer ladder or the case stopped partway.
3. **A short reason in brackets** for anything the code can't show: what the customer declined, a judgment call within authority, or an approval link.
4. **Checked lists every system looked at**, with the result in brackets if it changed the decision.
5. The code doesn't replace links. Slack threads, supplier tickets and approvals are still linked.

---

## 6. Rules for playbook pages (SOP agent and editors)

1. **The code is a tag, not the title.** Keep the plain-language title as the heading. Put the code on its own line just under it, e.g. heading `Cancel: unfulfilled order`, then `Code: MA-CXL-01`. Agents can still find it with Ctrl+F.
2. **Steps are numbered** so `S#` in a note points to one step.
3. **Codes are never reused.** A retired path stays listed as `RETIRED` with the date and what replaced it.
4. **Don't renumber steps in a live path.** Add new steps at the end of the branch, or create a new path code and retire the old one. Old notes must still point to the right step.
5. **All-brand paths live once** under `AB-` codes. Brand pages link to them, never copy them.
6. **Every change is logged** in the page's change log with the date, so QA can check a note against the version in force on the ticket date.
7. Gorgias macro names don't change. The codes are for paths and notes, not macros.

---

## 7. Rollout and QA

- **Agents adopt the codes gradually.** Full notes in the current format stay valid. A note without a Path or Checked line is not wrong while the codes roll out.
- **QA-STANDARD is not final.** It will be finalized once the playbooks are standardized. Until then, QA doesn't score on codes.
- **Planned use once final:** QA opens the path code in the note to check the path, offer and step, and the note format includes the Path and Checked lines.

---

