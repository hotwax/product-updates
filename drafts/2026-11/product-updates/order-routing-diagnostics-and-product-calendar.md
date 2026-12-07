---
title: Release the Product Calendar and routing diagnostics across store apps
slug: product-updates/2026-11/order-routing-diagnostics-and-product-calendar
contentType: product-update
month: 2026-11
metaDescription: Products v1.2.0 ships the paginated Product Calendar, while Order Routing v2.6.0 ships routing diagnostics, Check future inventory fixes, and streaming Circuit answers.
tagNames: [Product Update]
key: product-update:2026-11:order-routing-diagnostics-and-product-calendar
---

# Release the Product Calendar and routing diagnostics across store apps

Several capabilities introduced on development branches in October reached tagged UI app releases in November: **Products v1.2.0** (November 15), **Order Routing v2.6.0 / v2.6.1** (November 15 / November 25), and **Company v2.10.0 / v2.10.1** (November 3).

Together, these releases ship the server-paged Product Calendar and catalog diagnostics to stores using the Products App, put routing and safety-stock diagnostics alongside live rules in Order Routing, upgrade Circuit chat to stream progress continuously, and standardize in-app diagnostic logs across the app suite.

## Products v1.2.0 ships full-catalog calendar management

In **Products v1.2.0**, the Product Calendar leaves its earlier 500-row client slice behind and moves to server-side searching and 50-row paging across the entire store catalog. Merchandising teams can search by product ID, name, or internal name, select one or multiple loaded products, and keep, update, or clear individual lifecycle dates without overwriting untouched fields.

The release also brings:

- **Configurable primary and secondary product identifiers** in Settings with catalog coverage visibility.
- **Full-family variant counts** in the Products workbench (`#89`).
- **Synchronized product tags** immediately after adding or removing tags (`#70`).
- **Date formatting support for epoch milliseconds** in calendar views (`#77`).

```mermaid
flowchart TD
  A[November 2026 UI app releases] --> B[Products v1.2.0]
  A --> C[Order Routing v2.6.0]
  B --> B1[Search full catalog in 50-row pages and edit lifecycle dates]
  B1 --> B2[Sync tags and inspect full-family variant counts]
  C --> C1[Inspect weekly routing activity vs current safety stock]
  C1 --> C2[Persist Check future inventory filter and stream Circuit answers]
```

## Order Routing v2.6.0 delivers diagnostics, pre-order rule fixes, and streaming Circuit replies

**Order Routing v2.6.0** releases the routing and inventory diagnostics dashboard onto the main release line (`#584`, `#605`), pairing weekly routed and store-shipped activity with current safety-stock holdings and shipping exclusions against the selected OMS instance.

Three operational improvements accompany the dashboard:

- **Fixed `Check future inventory` rule filter (`#611`):** Saving a routing rule with **Check future inventory** now persists `"true"` in `fixedConditionValues` so OMS routing actually evaluates future-inventory batches instead of silently skipping them.
- **Streaming Circuit answers (`#601`):** In-app routing assistant chats opt into Server-Sent Events (SSE) while staying backward-compatible with JSON responses, displaying real-time progress while Circuit inspects routing rules and prepares rule drafts—and keeping allocation direction and sort choices intact in assistant previews (`#603`).
- **Inline ATP rule and selector fixes (`#585`, `#590`):** Inline ATP edits work cleanly on actionless rules, and empty product-feature or tag selectors load reliably.

Across **Company v2.10.0**, **Products v1.2.0**, **Order Routing v2.6.0**, and **Transfers v3.3.0**, shared platform upgrades (`accxui`) surface actionable server errors in UI toasts and add a local **App Logs** viewer on Login/Settings with optional Grafana Faro error forwarding (`VITE_FARO_COLLECTOR_URL`).

*Sources: [products v1.2.0](https://github.com/hotwax/products/releases/tag/v1.2.0), [products#80](https://github.com/hotwax/products/pull/80), [products#89](https://github.com/hotwax/products/pull/89), [products#70](https://github.com/hotwax/products/pull/70), [order-routing v2.6.0](https://github.com/hotwax/order-routing/releases/tag/v2.6.0), [order-routing#584](https://github.com/hotwax/order-routing/pull/584), [order-routing#601](https://github.com/hotwax/order-routing/pull/601), [order-routing#603](https://github.com/hotwax/order-routing/pull/603), [order-routing#611](https://github.com/hotwax/order-routing/pull/611), and [company v2.10.0](https://github.com/hotwax/company/releases/tag/v2.10.0).*
