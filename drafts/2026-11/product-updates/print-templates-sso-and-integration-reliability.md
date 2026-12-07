---
title: Control print templates, SSO logout, and multi-package fulfillment sync
slug: product-updates/2026-11/print-templates-sso-and-integration-reliability
contentType: product-update
month: 2026-11
metaDescription: Editable print document templates, server-side SSO back-channel logout, multi-package tracking sync, and higher-throughput NetSuite/Shopify jobs ship in November.
tagNames: [Product Update]
key: product-update:2026-11:print-templates-sso-and-integration-reliability
---

# Control print templates, SSO logout, and multi-package fulfillment sync

November maintenance and feature releases strengthen three pillars behind daily OMS administration and external sync: customer-editable print templates, cross-client Single Sign-On (SSO) logout, and higher-volume reliability across Shopify and NetSuite.

## Edit, preview, and publish custom print templates

`hotwax/hotwax-poorti` **v3.6.1** (and **v3.3.10 / v3.3.11**) introduces versioned print document template tools backed by Moqui's `DbResource` history, leaving print-screen performance unchanged. Teams or MCP clients can edit library copies of **Packing Slip**, **Packing Slip and Label**, and **Picklist** templates, preview PDFs against real shipments, publish a version live, or roll back to a previous live revision under a unified artifact permission group (`#441`, `#489`).

In **v3.3.11**, the new `DocumentTemplateType` entity replaces hardcoded template paths so retailers can register client-specific documents (such as custom `4x6` pick tickets or transfer order pick lists) in the same editable catalog (`#487`).

## Track generic SSO sessions and server-side logout

In `hotwax/hotwax-maarg-util` **v4.7.0** and **v4.7.1**, Moqui Maarg gains generic SSO configuration screens, active SSO identity details in `get#UserProfile`, and the `UserSsoSession` entity (`#319`, `#320`, `#321`, `#403`, `#409`).

```mermaid
sequenceDiagram
  autonumber
  participant U as Browser or PWA user
  participant M as Maarg OMS backend
  participant I as Identity provider (OIDC / SAML / OAuth)
  U->>I: Complete SSO login callback
  I-->>M: Deliver auth assertion / tokens
  M-->>M: Store UserSsoSession record per auth flow
  U->>M: Trigger logout from PWA or browser
  M->>M: Look up active UserSsoSession tokens
  M->>I: Execute per-flow back-channel logout
  M-->>U: Clear session and remove UserSsoSession record
```

Because `UserSsoSession` persists OIDC ID tokens, SAML session indexes/`NameID`, and OAuth tokens per session on the server, logout runs cleanly via back-channel requests for both browser clients and installed PWAs that do not rely on browser cookies. **v4.7.0** (`#334`, also backported to **v4.3.6 / v4.6.1**) also exposes `POST admin/user/token` for JWT generation.

## Keep multi-package fulfillment, Shopify sync, and NetSuite batches reliable

Across `mantle-shopify-connector`, `mantle-netsuite-connector`, `hotwax-shopify-oms-bridge`, and `hotwax-oms`, November releases eliminate silent gaps on busy integrations:

- **One tracking number per box (`mantle-shopify-connector#1022` / `v4.3.23`, `mantle-netsuite-connector#725`):** Multi-package warehouse shipments now create separate OMS package route segments per box so every individual tracking number reaches Shopify instead of being concatenated into a broken link.
- **Native transfer visibility & fulfillment sweep (`mantle-shopify-connector#1188`, `#1190`, `#1238`):** Backports to the **v4.3** line bring `Detach from native sync` and dedicated **On Hold** (`SYSTEM_TASK` suppression) transfer lists to Company diagnostics without cluttering error logs. On **v4.6.7**, `sweep#MissedShopifyFulfillments` scans by HotWax record time so back-dated late shipments still sweep to Shopify.
- **Order, fee, and exchange completeness:** Shopify sync now imports `Order.additionalFees` such as customs fees (`#1045`), refreshes custom order attributes on updates (`#1206`), skips `STANDARD` shipping defaults on digital-only orders (`#1057`), clears deleted variant images (`#1054`), populates late-added SKUs/UPCs (`#1024`), fixes `send#ShopifyOrderSync` out-of-memory errors and extends its transaction timeout to 7200 seconds (`#998`, `#1026`).
- **NetSuite batch throughput & SuiteQL pulls:** NetSuite order sync (`#611`, `#613`, `#614`) writes batch request payloads to files instead of inline message fields and allows multiple in-flight batches per run (`maxBatchesInFlight`). Fulfillments pull directly via SuiteQL across fixed `TransactionLine.id` joins (`#654`, `#732`), synchronous customer refund audits no longer fall into unhandled background queues (`#729`), and failed `ProcessLogRouter` file appenders close cleanly on idle (`hotwax-maarg-util#393`).

*Sources: [hotwax-poorti#441](https://github.com/hotwax/hotwax-poorti/pull/441), [hotwax-poorti#487](https://github.com/hotwax/hotwax-poorti/pull/487), [hotwax-maarg-util#409](https://github.com/hotwax/hotwax-maarg-util/pull/409), [hotwax-maarg-util#393](https://github.com/hotwax/hotwax-maarg-util/pull/393), [mantle-shopify-connector#1022](https://github.com/hotwax/mantle-shopify-connector/pull/1022), [mantle-shopify-connector#1238](https://github.com/hotwax/mantle-shopify-connector/pull/1238), [mantle-shopify-connector#1026](https://github.com/hotwax/mantle-shopify-connector/pull/1026), [mantle-shopify-connector#1188](https://github.com/hotwax/mantle-shopify-connector/pull/1188), [mantle-netsuite-connector#611](https://github.com/hotwax/mantle-netsuite-connector/pull/611), [mantle-netsuite-connector#654](https://github.com/hotwax/mantle-netsuite-connector/pull/654), [mantle-netsuite-connector#725](https://github.com/hotwax/mantle-netsuite-connector/pull/725), and [mantle-netsuite-connector#729](https://github.com/hotwax/mantle-netsuite-connector/pull/729).*
