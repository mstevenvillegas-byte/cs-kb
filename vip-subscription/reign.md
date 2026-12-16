# VIP Subscription: Reign how-tos

**Who does what in Reign:** email agents are **view-only** (except updating the customer's email) and submit every action in #cs-vip-requests. Phone agents: ⏳ pending; until decided, request through #cs-vip-requests like email. The cancel, refund and rate steps below are for whoever processes.

## Before you start: set the filters

1. Upper left: **Filters** → select **All Clients** and **All Stores**.
2. Upper right: set the date range wide enough to include the customer's first order.
3. One store or a short date range can make the customer look like they don't exist.

## Find the customer

**Top search bar:** name, email or **Reign** order #. It does not work with the Shopify order #. Click the matching result under Orders or Customers.

**All Orders search bar** (works with the Shopify order #):
1. Click the All Orders search bar in the middle of the page and type `/`.
2. Choose the search type (e.g. Email or Shopify order #) and type the details.
3. Click **Apply filter**, then any Order # in the table. The profile opens.
4. Copy the profile link from the address bar for the note's **Slack/Reign Link**.

## Read the charges and the history

- **Order History** lists every charge. For each VIP charge: date, amount, store. Count the days back from today: CZ (0–120) or SZ (121+).
- **Red / declined entries** didn't go through:
  - VIP active, charge declined: the bank declined it; a pending amount is released in 3–7 business days.
  - VIP cancelled, red charge after it: the next charge was already scheduled, turned red and never completed. To the customer it can look like we tried again.
- **Notes tab:** Action ("Manual" = our team; "Cancellation Form" = the customer used the portal), User (who), Note (reason or system update). An earlier offer, cancel attempt or refund → continue from there; don't repeat it.

## Check for disputes

1. In Order History, find the charge by date, amount and store.
2. **Chargeback** column: a reference labelled CDRN or Ethoca means it was disputed.
3. **Flags** column: Chargeback, RDR, CDRN, Ethoca, NMI / NMI Webhook, and whether **Refunded** is there too.
4. Disputed and Refunded → don't refund again. Disputed, not Refunded → include it in the refund.
5. Check each charge on its own. Status can still say "Success" on a disputed or refunded charge. We never contest disputes ([`VIP-DSP`](scenarios.md#vip-dsp-disputed-or-flagged-charges)).

## Cancel VIP only (no refund)

1. In **Subscriptions**, click the VIP subscription. Check the Store and that it says **Active**. Some customers have more than one: pick the right one.
2. Under **Actions**, click **Cancel**. Check the subscription ID, then **Confirm**.
3. Check the subscription now says **Canceled**. If they have another active subscription, the status by their name may still say Active.

## Cancel VIP and refund

1. In Order History, tick the VIP charge (date, amount, store). In the right panel, under **Money**, click **Refund**.
2. Full refund: turn **Refund Full Order** on. Partial (50% or 65%): turn it off and type the amount.
3. **Refund Notes:** the reason, e.g. "VIP refund – customer unaware – phone".
4. Turn **Also cancel the subscription** on → **Next**.
5. Review: order, amount, card, notes, Cancel subscription = Yes → **Refund $[amount]**.
6. Check **Refund approved** and **Subscription canceled**, then Close. The charge shows Refunded under Flags.
7. Several charges: one at a time. Only the first has "Also cancel" on; the rest follow the next how-to.

## Refund when VIP is already cancelled

1. Check the subscription says Canceled.
2. Tick the charge → **Refund** → full or partial → Refund Notes → **Next** → check → **Refund $[amount]**.
3. Check Refund approved and the Refunded flag.

## Apply the SRO (change the VIP rate)

1. Under **Subscriptions**, click the active VIP subscription → **Actions** → **Change Value**.
2. Type **17.50** (Mamafique **13.99**). Tick **Set for all future subscriptions** → **Confirm**.
3. Check Current Price shows the new rate.

