---
title: Keep store cycle counts, ATP, and Shopify on-hand quantities aligned
slug: product-updates/2026-11/cycle-count-accuracy-and-inventory-reconciliation
contentType: product-update
month: 2026-11
metaDescription: Cycle Count v5.4.3 prevents double-counted scans, Poorti v3.6.0 resets ATP from QOH minus reservations, and Shopify adds non-destructive on-hand comparison.
tagNames: [Product Update]
key: product-update:2026-11:cycle-count-accuracy-and-inventory-reconciliation
---

# Keep store cycle counts, ATP, and Shopify on-hand quantities aligned

Accurate store counts require two things to hold at the same time: the store device must record every scan and edit once, and the OMS must update both quantity on hand (QOH) and available-to-promise (ATP) stock cleanly before comparing figures with Shopify or NetSuite.

November releases across **Inventory Count v5.4.2 / v5.4.3**, `hotwax/hotwax-poorti` **v3.6.0 / v3.6.1**, `mantle-shopify-connector` **v4.6.4 / v4.6.5**, and `mantle-netsuite-connector` **v3.3.10 / v3.6.2** harden every stage of that pipeline.

## Protect device counts from double-counting and false zeros

In **Inventory Count v5.4.3**, the background scan worker reads pending scan events, updates local count records, and marks events as applied inside a single atomic IndexedDB (Dexie) read-write transaction. If the browser or iPad suspends the worker mid-save, nothing commits twice on the next run, eliminating doubled store totals.

In **Inventory Count v5.4.2**, scanning and hand-count state follow an explicit rule: **an empty field means uncounted, while an entered `0` is a real count**. Removing a scan clears the item back to uncounted (`quantity: null`) rather than syncing a false `0`, while out-of-stock hand counts stay at `0`. Operators can tap any counted item directly to edit its quantity, and client count sync events now forward to Grafana Faro when enabled so support teams can compare device state against server records.

```mermaid
flowchart TD
  A[Store scans or edits item in Inventory Count] --> B{Scan removed or quantity entered?}
  B -->|Removed to empty| C[Mark item uncounted with null quantity]
  B -->|Entered 0 or higher| D[Apply count and flag applied in one local transaction]
  D --> E[Submit approved cycle count to OMS]
  E --> F[Lock facility InventoryItems and sum open reservations]
  F --> G[Apply QOH variance and reset ATP = new QOH minus reservations]
  G --> H[Compare OMS QOH vs Shopify on-hand without mutating either side]
```

## Realign ATP when applying cycle counts

Previously, applying a cycle count shifted OMS ATP by the same delta as QOH. Any prior ATP drift remained intact, and a zero-variance count wrote nothing at all even when ATP was out of balance.

In `hotwax/hotwax-poorti` **v3.6.0**, applying a count locks the product's inventory items at that facility, sums open reservations, adjusts QOH by the counted variance, and resets ATP directly to **(new QOH - open reservations)**—even when QOH variance is zero. Companion updates preserve negative stock snapshots when imported session rows omit a snapshot, accept spreadsheet `MM/dd/yy` dates in recount files, serialize concurrent item saves, and add MCP and Data Manager tools (`cancel_cycle_count`, `MDM_CANCEL_CYCLE_COUNT`, `get_data_manager_file_records`) for canceling and inspecting counts.

In `hotwax/hotwax-poorti` **v3.6.3 / v3.3.13**, external inventory adjustment imports (`externalSourceId` + `externalId`) are also deduplicated so re-importing the same source line does not double-apply an adjustment.

## Compare Shopify and OMS on-hand levels without resetting stock

Teams auditing inventory between HotWax Commerce and Shopify no longer need to run an overwrite just to inspect variances. `mantle-shopify-connector` **v4.6.4** (backported to **v4.3.22**) introduces `compare#ShopifyInventoryOnHand` via the `CMP_SHOPIFY_INVENTORY_ONHAND` Data Manager config.

Each comparison writes only discrepant rows—recording `shopifyOnHand`, `omsOnHand`, and `onHandDiff` (`OMS - Shopify`) per location and item—into `ShopifyInventoryComparison` for review or Tathya charting while leaving inventory untouched on both sides. **v4.6.5** (and **v4.3.25**) excludes untracked items such as gift cards and bundle kits from comparison noise, and fixes `reset_InventoryChannelInventory_*` failures on mixed-channel events.

On the NetSuite side, **v3.3.10 / v3.6.2** reject ambiguous inventory reset rows when a single NetSuite item maps to multiple active HotWax products, while **v3.3.16 / v3.6.5** publish a dedicated NetSuite inventory-sync MCP playbook for resolving individual adjustments, receipts, or transfers.

*Sources: [inventory-count#1512](https://github.com/hotwax/inventory-count/pull/1512), [inventory-count#1506](https://github.com/hotwax/inventory-count/pull/1506), [inventory-count#1507](https://github.com/hotwax/inventory-count/pull/1507), [inventory-count#1505](https://github.com/hotwax/inventory-count/pull/1505), [hotwax-poorti#422](https://github.com/hotwax/hotwax-poorti/pull/422), [hotwax-poorti#435](https://github.com/hotwax/hotwax-poorti/pull/435), [hotwax-poorti#458](https://github.com/hotwax/hotwax-poorti/pull/458), [hotwax-poorti#461](https://github.com/hotwax/hotwax-poorti/pull/461), [hotwax-poorti#503](https://github.com/hotwax/hotwax-poorti/pull/503), [mantle-shopify-connector#1155](https://github.com/hotwax/mantle-shopify-connector/pull/1155), [mantle-shopify-connector#1196](https://github.com/hotwax/mantle-shopify-connector/pull/1196), [mantle-shopify-connector#1088](https://github.com/hotwax/mantle-shopify-connector/pull/1088), and [mantle-netsuite-connector#678](https://github.com/hotwax/mantle-netsuite-connector/pull/678).*
