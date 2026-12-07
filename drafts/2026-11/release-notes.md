---
title: November 2026 apps release notes
slug: release-notes/2026-11
contentType: release-note
month: 2026-11
metaDescription: November brings OMS-owned future inventory and pre-order routing, Inventory Transfers lifecycle tools, atomic cycle-count protection, and Shopify vs. OMS comparison.
tagNames: [Release Note]
key: release-notes:2026-11
---

# November 2026 apps release notes

November brings core Order Management System (OMS) ownership for pre-order future inventory, a dedicated Inventory Transfers workspace, and tagged releases for Products and Order Routing. Store count reliability, non-destructive Shopify inventory comparisons, editable print templates, and integration stability across Shopify and NetSuite also shipped across the month.

## Pre-order and future inventory

### Unify future-inventory ownership, routing fallback, and Shopify holds

HotWax Commerce now tracks future-inventory batches, reservation ledgers, purchase-order changes, and inbound purchase shipments directly inside core OMS entities (**oms v3.6.0**, **hotwax-poorti v3.6.0**). When `PO_FUTURE_INVENTORY` is enabled, creating or importing purchase-order lines builds future-inventory batches automatically, while past-due purchase orders start expired at zero available-to-promise (ATP) stock so channels do not oversell stale supply.

Order routing rules with `Check future inventory` enabled evaluate physical stock first and fall back to active `FutureInventoryItem` batches at eligible facilities (**OrderRouting v2.6.0**). On Shopify (**mantle-shopify-connector v4.6.0**), future-allocated orders project to the parking location with app-owned holds, `HOLD_PRORD_PHYCL_INV` keeps physical stock offline while pre-orders wait, reroutes avoid double-counting virtual channels, and Shopify inventory history shows descriptive reason codes and source document references. NetSuite integrations can push future inventory over REST, map inbound shipments directly into OMS, and propagate purchase-order date or quantity updates to Shopify pre-order channels (**mantle-netsuite-connector v3.6.0**). [Read the full pre-order and future-inventory update](https://www.hotwax.co/product-updates/2026-11/future-inventory-and-preorder-operations).

*Sources: [oms#1207](https://github.com/hotwax/oms/pull/1207), [oms#1234](https://github.com/hotwax/oms/pull/1234), [oms#1246](https://github.com/hotwax/oms/pull/1246), [oms#1280](https://github.com/hotwax/oms/pull/1280), [oms#1282](https://github.com/hotwax/oms/pull/1282), [hotwax-poorti#437](https://github.com/hotwax/hotwax-poorti/pull/437), [OrderRouting#155](https://github.com/hotwax/OrderRouting/pull/155), [mantle-shopify-connector#1058](https://github.com/hotwax/mantle-shopify-connector/pull/1058), [mantle-shopify-connector#1086](https://github.com/hotwax/mantle-shopify-connector/pull/1086), [mantle-shopify-connector#1087](https://github.com/hotwax/mantle-shopify-connector/pull/1087), and [mantle-netsuite-connector#659](https://github.com/hotwax/mantle-netsuite-connector/pull/659).*

## Order Routing and Circuit

### View network diagnostics, fix future-inventory filters, and stream Circuit answers

Order Routing **v2.6.0** releases the routing and inventory diagnostics dashboard onto the main app release, pairing weekly routed and store-shipped activity with current safety stock and shipping exclusions against the selected OMS instance. It also fixes the `Check future inventory` rule filter so saved rules persist `"true"` in `fixedConditionValues`, resolves inline ATP edits on actionless rules, and fixes empty feature/tag selectors.

In-app Circuit chats now stream progress and partial responses over Server-Sent Events (SSE) while staying compatible with JSON responses, preserve sort direction in assistant previews, and connect dev routing environments to the deployed Claude Haiku assistant (**order-routing v2.6.0 / v2.6.1**). **OrderRouting v1.15.1** adds category member date filtering and catalog rollup category exposure on the routing backend. [Read the routing diagnostics and Product Calendar update](https://www.hotwax.co/product-updates/2026-11/order-routing-diagnostics-and-product-calendar).

*Sources: [order-routing#584](https://github.com/hotwax/order-routing/pull/584), [order-routing#585](https://github.com/hotwax/order-routing/pull/585), [order-routing#597](https://github.com/hotwax/order-routing/pull/597), [order-routing#601](https://github.com/hotwax/order-routing/pull/601), [order-routing#603](https://github.com/hotwax/order-routing/pull/603), [order-routing#611](https://github.com/hotwax/order-routing/pull/611), [order-routing v2.6.0](https://github.com/hotwax/order-routing/releases/tag/v2.6.0), and [OrderRouting#161](https://github.com/hotwax/OrderRouting/pull/161).*

## Products

### Release the full-catalog Product Calendar

Products **v1.2.0** (published November 15) delivers server-searched, 50-row paged Product Calendar management, allowing merchandising teams to keep, set, or clear selected lifecycle dates without modifying unedited fields. It also adds configurable primary and secondary product identifiers, fixes full-family variant counts, formats epoch millisecond dates, and synchronizes product tags immediately after add or remove actions. [Read the routing diagnostics and Product Calendar update](https://github.com/hotwax.co/product-updates/2026-11/order-routing-diagnostics-and-product-calendar).

*Sources: [products v1.2.0](https://github.com/hotwax/products/releases/tag/v1.2.0), [products#76](https://github.com/hotwax/products/pull/76), [products#80](https://github.com/hotwax/products/pull/80), [products#87](https://github.com/hotwax/products/pull/87), [products#70](https://github.com/hotwax/products/pull/70), and [products#89](https://github.com/hotwax/products/pull/89).*

## Transfers and store fulfillment

### Manage direct inventory transfers in Transfers

Transfers **v3.3.0** introduces an **Inventory Transfers** page backed by `InventoryTransfer` records so operators can filter open transfers, look up exact order IDs, create requested transfers, execute them to post paired inventory adjustments, or cancel open requests. On Create Transfer Order, product search now supports all configured identifiers via Solr, switching product stores clears stale facilities cleanly, **Received At** timestamps honor timezone updates in Settings, and wide-screen facility chips no longer hide order IDs or names. [Read the full transfers and store fulfillment update](https://github.com/hotwax.co/product-updates/2026-11/inventory-transfers-and-store-fulfillment).

*Sources: [transfers#272](https://github.com/hotwax/transfers/pull/272), [transfers#261](https://github.com/hotwax/transfers/pull/261), [transfers#268](https://github.com/hotwax/transfers/pull/268), [transfers#278](https://github.com/hotwax/transfers/pull/278), [transfers#283](https://github.com/hotwax/transfers/pull/283), and [transfers#285](https://github.com/hotwax/transfers/pull/285).*

### Improve BOPIS, Fulfillment open-order queues, and digital-product handling

BOPIS enables partial order rejection across all orders, adds notification diagnostics and a test notification action on Settings, recovers blocked push permissions without requiring logout, and warns users when another login replaces the shared session (**bopis v5.4.2 / v5.4.3**). Fulfillment **v4.2.7** keeps only approved order items in Open Orders queries so canceled items disappear from pick queues, and **v2.28.1** handles uncategorized category filters. On the backend, sales shipments and POS issuances skip inventory reservations, issuances, and restocks for `DIGITAL_GOOD` products (**oms v3.6.2**, **hotwax-poorti v3.6.2**). [Read the full transfers and store fulfillment update](https://github.com/hotwax.co/product-updates/2026-11/inventory-transfers-and-store-fulfillment).

*Sources: [bopis#926](https://github.com/hotwax/bopis/pull/926), [bopis#922](https://github.com/hotwax/bopis/pull/922), [bopis#921](https://github.com/hotwax/bopis/pull/921), [bopis#925](https://github.com/hotwax/bopis/pull/925), [fulfillment#1754](https://github.com/hotwax/fulfillment/pull/1754), [fulfillment#1750](https://github.com/hotwax/fulfillment/pull/1750), [oms#1322](https://github.com/hotwax/oms/pull/1322), and [hotwax-poorti#494](https://github.com/hotwax/hotwax-poorti/pull/494).*

## Cycle Count and inventory accuracy

### Prevent device double-counting and reset ATP accurately

Inventory Count **v5.4.3** executes background scan aggregation in a single local transaction so interrupted workers cannot reapply pending scan events twice. **v5.4.2** separates uncounted items (empty quantity) from explicit `0` counts when scans are removed, adds tap-to-edit on counted rows, and logs device count sync details to Grafana Faro.

When counts are applied in **hotwax-poorti v3.6.0**, the OMS locks facility inventory items, applies the counted QOH variance, and resets ATP directly to `new QOH - open reservations`, even when QOH variance is zero. Companion updates preserve negative stock snapshots, accept spreadsheet dates in count uploads, prevent duplicate imports of external inventory adjustments (**v3.6.3 / v3.3.13**), and expose `cancel_cycle_count` and bulk Data Manager cancellation (**MDM_CANCEL_CYCLE_COUNT**). [Read the full cycle count and inventory alignment update](https://github.com/hotwax.co/product-updates/2026-11/cycle-count-accuracy-and-inventory-reconciliation).

*Sources: [inventory-count#1512](https://github.com/hotwax/inventory-count/pull/1512), [inventory-count#1506](https://github.com/hotwax/inventory-count/pull/1506), [inventory-count#1507](https://github.com/hotwax/inventory-count/pull/1507), [inventory-count#1505](https://github.com/hotwax/inventory-count/pull/1505), [hotwax-poorti#422](https://github.com/hotwax/hotwax-poorti/pull/422), [hotwax-poorti#435](https://github.com/hotwax/hotwax-poorti/pull/435), [hotwax-poorti#458](https://github.com/hotwax/hotwax-poorti/pull/458), and [hotwax-poorti#503](https://github.com/hotwax/hotwax-poorti/pull/503).*

### Compare Shopify and OMS on-hand levels without mutating inventory

`compare#ShopifyInventoryOnHand` (**CMP_SHOPIFY_INVENTORY_ONHAND**) records location-level `ShopifyInventoryComparison` variance rows when Shopify and OMS on-hand counts differ, without modifying either system (**mantle-shopify-connector v4.6.4 / v4.3.22**). **v4.6.5** (and **v4.3.25**) filters out untracked items such as gift cards and bundle kits, separates physical location ledgers from channel events, and fixes channel resets on mixed-channel events. **mantle-netsuite-connector v3.3.10 / v3.6.2** rejects ambiguous inventory resets matching multiple active products, while **v3.3.16 / v3.6.5** add a NetSuite inventory-sync knowledge playbook for MCP clients. [Read the full cycle count and inventory alignment update](https://github.com/hotwax.co/product-updates/2026-11/cycle-count-accuracy-and-inventory-reconciliation).

*Sources: [mantle-shopify-connector#1155](https://github.com/hotwax/mantle-shopify-connector/pull/1155), [mantle-shopify-connector#1196](https://github.com/hotwax/mantle-shopify-connector/pull/1196), [mantle-shopify-connector#1088](https://github.com/hotwax/mantle-shopify-connector/pull/1088), [mantle-netsuite-connector#678](https://github.com/hotwax/mantle-netsuite-connector/pull/678), and [mantle-netsuite-connector#736](https://github.com/hotwax/mantle-netsuite-connector/pull/736).*

## Company, security, and integration reliability

### Add in-app diagnostic logs, SSO logout controls, and editable print templates

Company **v2.10.0 / v2.10.1**, Products **v1.2.0**, Order Routing **v2.6.0**, and Transfers **v3.3.0** add in-app diagnostic log screens with optional Grafana Faro error forwarding and surface backend API errors clearly in UI toasts.

On the platform backend (**hotwax-maarg-util v4.7.0 / v4.7.1**), generic SSO configuration screens, `UserSsoSession` tracking, and server-side back-channel logout support browser and cookie-free PWA logouts across OIDC, SAML, and OAuth flows. Administrators can also grant `ADMIN`-scoped Maarg Launchpad app permissions (**oms v3.6.4 / v3.3.12**) and issue JWTs via `POST admin/user/token`. In **hotwax-poorti v3.6.1 / v3.3.11**, teams can edit, preview, publish, roll back, and register custom print document templates via `DocumentTemplateType` under a dedicated artifact group. [Read the print templates, SSO, and integration update](https://github.com/hotwax.co/product-updates/2026-11/print-templates-sso-and-integration-reliability).

*Sources: [company v2.10.0](https://github.com/hotwax/company/releases/tag/v2.10.0), [hotwax-maarg-util#320](https://github.com/hotwax/hotwax-maarg-util/pull/320), [hotwax-maarg-util#409](https://github.com/hotwax/hotwax-maarg-util/pull/409), [hotwax-maarg-util#334](https://github.com/hotwax/hotwax-maarg-util/pull/334), [oms#1336](https://github.com/hotwax/oms/pull/1336), [hotwax-poorti#441](https://github.com/hotwax/hotwax-poorti/pull/441), and [hotwax-poorti#487](https://github.com/hotwax/hotwax-poorti/pull/487).*

### Send multi-package tracking, capture order attributes, and pull NetSuite fulfillments via SuiteQL

Shopify integrations (**mantle-shopify-connector v4.3.23 / v4.6.0 / v4.6.5 / v4.6.7**) now forward every individual package tracking code on multi-box shipments, sweep missed fulfillments by HotWax record time (`sweep#MissedShopifyFulfillments`), save late-added custom order attributes, import `Order.additionalFees` and item duties, populate late SKUs/UPCs, clear deleted variant images, backport transfer detachment and **On Hold** suppression lists to v4.3.26, and store accurate `primaryLocationId` values during shop sync (**v4.3.27**).

NetSuite integrations (**mantle-netsuite-connector v3.6.0 / v3.6.3 / v3.6.4 / v3.6.6**) write batch bodies to files with configurable concurrent batches in flight (`maxBatchesInFlight`), pull fulfillments directly via SuiteQL across fixed `TransactionLine.id` joins, send restocking fees as untaxed RMA lines, include item completion dates on store fulfillment batches, and keep completed synchronous refund audits out of unhandled queues. [Read the print templates, SSO, and integration update](https://github.com/hotwax.co/product-updates/2026-11/print-templates-sso-and-integration-reliability).

*Sources: [mantle-shopify-connector#1022](https://github.com/hotwax/mantle-shopify-connector/pull/1022), [mantle-shopify-connector#1238](https://github.com/hotwax/mantle-shopify-connector/pull/1238), [mantle-shopify-connector#1206](https://github.com/hotwax/mantle-shopify-connector/pull/1206), [mantle-shopify-connector#1045](https://github.com/hotwax/mantle-shopify-connector/pull/1045), [mantle-shopify-connector#1188](https://github.com/hotwax/mantle-shopify-connector/pull/1188), [mantle-netsuite-connector#611](https://github.com/hotwax/mantle-netsuite-connector/pull/611), [mantle-netsuite-connector#654](https://github.com/hotwax/mantle-netsuite-connector/pull/654), [mantle-netsuite-connector#725](https://github.com/hotwax/mantle-netsuite-connector/pull/725), and [mantle-netsuite-connector#729](https://github.com/hotwax/mantle-netsuite-connector/pull/729).*

## System and core updates

### Improve sync memory limits, log file handling, and query performance

Backend and runtime maintenance updates address high-volume stability and operator diagnostics:
- Raise Tomcat `maxHttpHeaderSize` to 64 KB for HTTP and HTTPS connectors when large storefront cookies share a domain (**hotwax-oms#831**).
- Fix out-of-memory spikes and extend the `send#ShopifyOrderSync` transaction timeout to 7200 seconds (**mantle-shopify-connector#1026**, **#998**).
- Close idle Data Manager `ProcessLogRouter` file appenders so log handles do not leak across runs (**hotwax-maarg-util#393 / v4.3.6 / v4.6.2**).
- Allow `search#SolrDocuments` without requiring an authenticated user session (**hotwax-maarg-util#363**), index `RETURN_HEADER.ENTRY_DATE` and `OrderStatus` status-time queries (**oms#1247**, **#1269**), and store exact reservation shortfalls in OISGIR Solr documents (**oms#1344**, **#1345**).
- Add MCP tools for paging large Data Manager files (`get_data_manager_file_records`), uploading records directly (`upload_data_manager_records`), querying Solr (`run_solr_query`), and inspecting or running jobs (`update_service_job_settings`, `run_service_job`) (**hotwax-maarg-util v4.6.0 / v4.7.0**).

*Sources: [hotwax-oms#831](https://github.com/hotwax/hotwax-oms/pull/831), [mantle-shopify-connector#1026](https://github.com/hotwax/mantle-shopify-connector/pull/1026), [mantle-shopify-connector#998](https://github.com/hotwax/mantle-shopify-connector/pull/998), [hotwax-maarg-util#393](https://github.com/hotwax/hotwax-maarg-util/pull/393), [hotwax-maarg-util#363](https://github.com/hotwax/hotwax-maarg-util/pull/363), [hotwax-maarg-util#401](https://github.com/hotwax/hotwax-maarg-util/pull/401), [oms#1269](https://github.com/hotwax/oms/pull/1269), and [oms#1344](https://github.com/hotwax/oms/pull/1344).*
