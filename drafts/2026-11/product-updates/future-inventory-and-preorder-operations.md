---
title: Connect future inventory, order routing, and Shopify pre-order fulfillment
slug: product-updates/2026-11/future-inventory-and-preorder-operations
contentType: product-update
month: 2026-11
metaDescription: HotWax Commerce moves future-inventory ownership into the OMS, connects order routing fallback, and aligns Shopify pre-order holds and history.
tagNames: [Product Update]
key: product-update:2026-11:future-inventory-and-preorder-operations
---

# Connect future inventory, order routing, and Shopify pre-order fulfillment

HotWax Commerce now manages future inventory, purchase-order supply batches, and pre-order reservations directly inside the Order Management System (OMS). Instead of coordinating pre-order batches in a separate backend service, incoming purchase orders, inbound shipments, order routing, and Shopify inventory channels operate against one ledger.

This change brings OMS **v3.6.0**, Shopify connector **v4.6.0**, NetSuite connector **v3.6.0**, `hotwax/hotwax-poorti` **v3.6.0**, and `OrderRouting` **v2.6.0** together for pre-order and back-order operations. Tenants still require compatible builds, reference seed/upgrade data, and store configuration such as `PO_FUTURE_INVENTORY` or `HOLD_PRORD_PHYCL_INV`.

## Own future inventory in the OMS

Purchase orders and inbound shipments now feed future-inventory batches directly in the core OMS schema. When `PO_FUTURE_INVENTORY` is enabled on a product store, creating or importing a purchase order line creates its future-inventory batch and initial ledger entry automatically, while purchase orders whose promise date has already passed start expired at zero available-to-promise (ATP) inventory so channels do not sell stale supply.

As plans change upstream, the ledger stays aligned:

- Updating a purchase order line's quantity or expected arrival date updates the remainder batch and moves the promise date on waiting sales lines reserved against it.
- Linking stock to an inbound purchase shipment moves that supply from the purchase-order remainder batch to the shipment's batch by explicit `OrderShipment` links.
- Receiving the purchase shipment issues the shipped future quantity, and canceling a purchase order line closes its remaining supply.
- Nightly expiry checks retire overdue batches and reactivate supply when promise dates move into the future.

## Route against physical stock first, then future supply

Order routing rules with `Check future inventory` enabled now evaluate physical `ProductFacility` inventory first and fall back to active `FutureInventoryItem` batches at eligible facilities when physical stock is unavailable. The `order-routing` **v2.6.0** release also corrects the `Check future inventory` filter definition so saved rules store its `true` condition properly.

```mermaid
flowchart TD
  A[Purchase order or NetSuite shipment arrives] --> B[OMS creates or updates FutureInventoryItem batch]
  B --> C{Promise date in the past?}
  C -->|Yes| D[Start batch expired with 0 ATP]
  C -->|No| E[Publish future-channel ATP and batch metafields to Shopify]
  E --> F[Order enters routing with Check future inventory enabled]
  F --> G{Physical stock available at facility?}
  G -->|Yes| H[Reserve physical InventoryItem and keep ship group separate]
  G -->|No| I[Reserve active FutureInventoryItem batch and set promise date]
  I --> J[Project order to Shopify parking location and set app hold]
  I --> K[Hold physical stock offline if HOLD_PRORD_PHYCL_INV is enabled]
  H --> L[Resolve pre-order hold task and update virtual channel commitments]
```

Items reserved from future inventory are isolated into their own ship group per future-inventory batch rather than sharing a physical ship group at the same facility. When routing later releases a pre-order onto physical stock, the OMS completes the future reservation, resolves open `PRE_ORDER_HOLD` tasks automatically, and carries the commitment transition cleanly to Shopify.

## Keep Shopify pre-order availability and holds accurate

Several Shopify connector **v4.6.0** updates protect pre-order inventory once a channel goes live:

- **Physical stock protection:** When `HOLD_PRORD_PHYCL_INV` is enabled, any product with an active future-inventory reservation holds physical online availability at zero across facilities in that channel's group until waiting pre-orders clear.
- **Parking location and holds:** Future-allocated items project to the Shopify pre-order parking location and carry app-owned fulfillment holds while retaining their OMS facility assignment.
- **Virtual vs. physical moves:** Rerouting between a virtual channel location and a physical location adjusts only the virtual channel side without double-counting moves between two virtual or two physical locations.
- **Readable Shopify inventory history:** Every future-inventory change maps ledger reasons (`FID_PO_CRT`, `FID_ISSUED`, `FID_RESERVED`, `FID_RELEASED`, and others) to descriptive Shopify inventory history reasons and source document references instead of generic `correction` entries.

NetSuite integrations also connect directly to this flow: NetSuite can push future inventory batches over REST (`POST /rest/s1/oms/futureInventoryItems`), import purchase orders and inbound shipments straight into OMS, and push purchase-order quantity or promise-date changes out to the pre-order channel.

*Sources: [oms#1207](https://github.com/hotwax/oms/pull/1207), [oms#1234](https://github.com/hotwax/oms/pull/1234), [oms#1246](https://github.com/hotwax/oms/pull/1246), [oms#1271](https://github.com/hotwax/oms/pull/1271), [oms#1280](https://github.com/hotwax/oms/pull/1280), [oms#1282](https://github.com/hotwax/oms/pull/1282), [OrderRouting#155](https://github.com/hotwax/OrderRouting/pull/155), [order-routing#611](https://github.com/hotwax/order-routing/pull/611), [mantle-shopify-connector#1058](https://github.com/hotwax/mantle-shopify-connector/pull/1058), [mantle-shopify-connector#1081](https://github.com/hotwax/mantle-shopify-connector/pull/1081), [mantle-shopify-connector#1086](https://github.com/hotwax/mantle-shopify-connector/pull/1086), [mantle-shopify-connector#1087](https://github.com/hotwax/mantle-shopify-connector/pull/1087), and [mantle-netsuite-connector#659](https://github.com/hotwax/mantle-netsuite-connector/pull/659).*
