---
title: Manage inventory transfers alongside cleaner store fulfillment
slug: product-updates/2026-11/inventory-transfers-and-store-fulfillment
contentType: product-update
month: 2026-11
metaDescription: Transfers v3.3.0 introduces direct InventoryTransfer lifecycle management, while BOPIS and Fulfillment improve rejection, search, and digital-good handling.
tagNames: [Product Update]
key: product-update:2026-11:inventory-transfers-and-store-fulfillment
---

# Manage inventory transfers alongside cleaner store fulfillment

HotWax Commerce updates store transfer management and fulfillment apps in November so store and operations teams can move stock directly, search products reliably, handle partial rejections cleanly, and keep digital items out of physical inventory counts.

These updates shipped in **Transfers v3.3.0**, **BOPIS v5.4.2 / v5.4.3**, **Fulfillment v4.2.7 / v2.28.1**, OMS **v3.6.2**, and `hotwax/hotwax-poorti` **v3.6.2**.

## Manage direct inventory transfers in Transfers

Transfers **v3.3.0** adds an **Inventory Transfers** page backed directly by `InventoryTransfer` records for teams that move inventory without full transfer-order headers and shipments. Operators with `TRANSFERS_APP_VIEW` can filter open transfers by transfer ID, order, item, product, origin facility, destination facility, and status, or use an order lookup modal to match exact `orderId` records.

Operators with `TRANSFERS_BULK_CREATE` can create requested inventory transfers for a product and quantity, execute a requested transfer so paired backend inventory adjustments post immediately, or cancel requested transfers using standard cancel reasons.

```mermaid
flowchart TD
  A[Operator opens Inventory Transfers page] --> B[Filter by transfer, order, product, facility, or status]
  B --> C{Create or act on a transfer?}
  C -->|Create| D[Select product, quantity, origin, and destination]
  D --> E[Save transfer in Requested status]
  C -->|Review open transfer| F{Action chosen}
  F -->|Execute| G[Post paired origin and destination inventory adjustments]
  F -->|Cancel| H[Record standard cancellation reason and close request]
```

Transfers **v3.3.0** also resolves four daily workflow snags on Transfer Orders:

- **Configured identifier search:** Create Transfer Order searches all configured product identifiers (`SKU`, `productId`, internal name, and good identifications) via shared Solr lookup instead of SKU alone.
- **Scoped facility refresh:** Switching the Product Store clears stale origin and destination selections from the previous store, and fresh logins wait for an initial product store before fetching facilities.
- **Timezone and layout fidelity:** Timestamps such as **Received At** honor timezone switches made in Settings, and long facility names no longer cover the order ID and order name columns in wide-screen transfer lists.

## Keep BOPIS and Fulfillment focused on physical stock to fulfill

Across **BOPIS** and **Fulfillment**, November releases close edge cases around rejections, open order queues, notifications, and non-physical items:

- **Partial order rejection in BOPIS:** BOPIS now enables partial order rejection across all eligible orders rather than blocking item-level rejections unnecessarily. Teams can also run notification diagnostics and send a test notification from Settings, re-enable blocked push permissions without logging out, and see a clear reload prompt when another login replaces the shared session.
- **Clean Open Orders queries in Fulfillment:** Fulfillment **v4.2.7** filters open orders to approved order items (`ORDER_APPROVED` plus open item status) so canceled items on partially canceled orders no longer linger in open pick queues. Fulfillment **v2.28.1** also handles uncategorized category filters correctly.
- **Skip inventory movements on digital products:** In OMS **v3.6.2** and Poorti **v3.6.2** (also backported to the 3.3 maintenance line), sales shipments and POS-completed issuances skip `DIGITAL_GOOD` products and their subtypes. Digital items such as gift cards no longer trigger physical inventory reservations, issuances, or return restocks.

*Sources: [transfers#272](https://github.com/hotwax/transfers/pull/272), [transfers#261](https://github.com/hotwax/transfers/pull/261), [transfers#268](https://github.com/hotwax/transfers/pull/268), [transfers#278](https://github.com/hotwax/transfers/pull/278), [transfers#283](https://github.com/hotwax/transfers/pull/283), [transfers#285](https://github.com/hotwax/transfers/pull/285), [bopis#926](https://github.com/hotwax/bopis/pull/926), [bopis#922](https://github.com/hotwax/bopis/pull/922), [fulfillment#1754](https://github.com/hotwax/fulfillment/pull/1754), [oms#1322](https://github.com/hotwax/oms/pull/1322), and [hotwax-poorti#494](https://github.com/hotwax/hotwax-poorti/pull/494).*
