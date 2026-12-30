# InventQ Retail SaaS — Engineering Case Study

> **Sanitized Portfolio Document:** This repository documents engineering work, architecture patterns, business-logic parity, and testing practices from a multi-platform retail SaaS ecosystem (**InventQ**). No proprietary source code, internal service URLs, credentials, or customer data are included.

---

## 1. Product Overview

InventQ is a multi-module retail SaaS platform supporting small and mid-size retail operations end-to-end:

- **Product & Variant Catalog** — tracked stock, untracked (`LIMITED` / `UNLIMITED`) stock modes, tax-inclusive/exclusive pricing.
- **Inventory & Stock Movements** — stock ledger, adjustments, bulk Excel import/export jobs, low-stock states.
- **Purchases & Goods Received Notes (GRN)** — multi-line POs, GST breakdowns, transport/additional charge allocation into landed cost.
- **Sales, Billing & POS** — invoices, bill-level discount reconciliation, payment breakdowns, printable PDF invoices.
- **Customers, Suppliers & Employees** — CRUD workflows, due balances, role-based access control (Admin / Biller scopes).
- **Digital Storefront (ShopiQ)** — hyperlocal discovery, delivery radius estimation, pickup/delivery rules, announcements.
- **Notifications** — read/clear/delete actions, background automation job status toasts, authenticated export downloads.

---

## 2. Scope & Truthful Attribution

To be transparent about individual contributions inside a collaborative ecosystem:

| Component | Stack | My Role |
| :--- | :--- | :--- |
| **Merchant Web App** | React 19, TypeScript, Vite, Tailwind CSS, TanStack Query, Redux Toolkit, Zod | **Lead frontend & integration contributor** (328 of 501 commits at audit time; co-developed alongside backend owner). |
| **Merchant Mobile App** | Flutter / Dart, Riverpod, GoRouter, Dio, Secure Storage, `fl_chart`, `mobile_scanner`, `pdf` | **Primary mobile engineer** — built client architecture, dual mock/live gateway repositories, React-to-Flutter parity, and 76 test files. |
| **Hyperlocal Storefront** | Flutter / Dart, Provider, `flutter_map`, `geolocator`, `geocoding`, `cached_network_image` | **Primary frontend contributor** (25 of 31 commits) — storefront browsing, geolocation, delivery rules, API integration. |
| **Backend Microservices & API Gateway** | Python microservices ecosystem behind a unified REST Gateway | **Consumer & integrator only** — authored client DTOs, OpenAPI contract mapping, error handling, and live-gateway integration tests. **Did not author the backend microservices.** |

---

## 3. High-Level Client Architecture

```mermaid
flowchart LR
    subgraph Clients["Client Applications (My Focus)"]
        WEB["Merchant Web App\n(React 19 + TypeScript)"]
        MOB["Merchant Mobile App\n(Flutter + Riverpod + GoRouter)"]
        STR["Consumer Storefront\n(Flutter + Maps/Geo)"]
    end

    subgraph MobileLayers["Flutter Mobile Data Layer"]
        CFG["Compile-Time Mode Switch\n(APP_ENV, USE_MOCK_DATA)"]
        MOCK["Offline Mock Repositories"]
        LIVE["Dio Gateway Client\n(Secure Token Storage + Interceptors)"]
    end

    subgraph Backend["Team-Maintained Backend"]
        GW["Unified REST API Gateway\n(/api/v1)"]
        SVC["Domain Microservices\n(Auth, Products, Inventory, Orders,\nPurchases, Notifications, Automation)"]
    end

    WEB -->|"HTTPS / REST + DTO Mappers"| GW
    MOB --> CFG
    CFG -->|"demo / offline"| MOCK
    CFG -->|"live mode"| LIVE
    LIVE -->|"HTTPS / REST"| GW
    STR -->|"HTTPS / REST"| GW
    GW --> SVC
```

---

## 4. Key Engineering Problems Solved

### 4.1 Purchase Grand Total vs. Landed Cost Parity (React ↔ Flutter)
- **Problem:** Transport and ancillary charges were previously folded into `grandTotal`, causing invoice totals to diverge between the web dashboard and mobile GRN screens.
- **Solution:** Standardized both React mappers and the Flutter `PurchaseCalculator` to exclude extra charges from `grandTotal` (`subtotal + totalGst`) and allocate them strictly into `effectiveUnitCost` / `landedCostPerUnit` (handling GST-registered vs. non-registered businesses separately). Verified with dedicated unit tests.

### 4.2 Tax-Inclusive Buy Pricing & Conditional GST UI Gating
- **Problem:** Non-GST-registered shops were shown taxable bases and GST columns in sale/purchase detail views, creating confusing invoices; untracked products lacked consistent tax-inclusive defaults.
- **Solution:** Implemented explicit `buy_price_tax_inclusive` resolution (defaulting `true` unless `gst_type === "EXCLUSIVE"`) across DTO mappers and forms, and gated GST rows/badges/breakdowns on `isGstRegistered` across overview tabs, item tables, and invoice previews.

### 4.3 Dual-Mode Repository Abstraction (Offline Demo vs. Live Gateway)
- **Problem:** Testing and demos required reliable offline execution without risking side effects on live data, while production builds needed strict live API routing and secure token handling.
- **Solution:** Built compile-time environment resolution (`APP_ENV`, `USE_MOCK_DATA`, optional gateway override) using Riverpod providers to swap mock and live repositories cleanly, backed by `flutter_secure_storage` in runtime builds and memory-only token storage in automated live-gateway tests.

### 4.4 Background Import / Export & Notification Lifecycle
- **Problem:** Large product/inventory Excel imports timed out synchronously, and notification bulk actions relied on placeholder stubs.
- **Solution:** Migrated bulk imports to asynchronous queued automation jobs (batched in groups of 100), switched exports to inventory-scoped endpoints, and wired real `read-all`, single-delete, and `clear-all` endpoints with optimistic UI updates, failure-count warnings, and authenticated blob downloads.

### 4.5 Pre-Bill-Discount Unit Price Reconciliation
- **Problem:** API responses sometimes omitted explicit pre-discount unit prices, making invoice line items appear lower than the original selling price when bill-level discounts applied.
- **Solution:** Added deterministic tolerance-checked reconstruction (`|unitPrice * qty - finalInclusive| < 0.05`) in both React and Flutter mappers to display `unitPrice + (billDiscountShare / qty)` accurately without altering stored financial totals.

### 4.6 Untracked `LIMITED` Stock & Distance-Tier Delivery Estimator
- **Problem:** Products marked untracked with a `LIMITED` quantity were hidden as "Not tracked" instead of surfacing low/out-of-stock states; delivery fee setup lacked immediate feedback for unit mistakes (meters vs. km).
- **Solution:** Updated stock status models to evaluate real quantities for `LIMITED` items with a dedicated Update Stock modal (simple & per-variant), and ported a 1:1 `DeliverySamples` widget previewing 3 distance tiers with `<1 km` formatting, outside-radius detection, and unit-mismatch warnings.

### 4.7 Invoice & RBAC Alignment
- Aligned printable PDF/UI invoice layouts (Payment breakdown + Amount in Words alongside Totals Breakdown, real delivery fee display).
- Enforced consistent role gating across `ADMIN` and `BILLER` workflows for catalog, inventory, billing, sales, and notifications.

---

## 5. Testing & Verification Approach

| Layer | Strategy |
| :--- | :--- |
| **Static Analysis** | `flutter analyze` and TypeScript `tsc -b` + ESLint checks |
| **Automated Flutter Suite** | **76 test files** covering calculators, DTO mappers, providers, widgets, and workflow screens |
| **Live Gateway Regression (Opt-In)** | Isolated test suites (`--dart-define=M8_LIVE_TEST=true`, etc.) exercising live providers and HTTP interceptors against disposable records with memory-only auth storage |
| **Business-Logic Parity Audits** | Commit-diff parity reports mapping every changed React file directly to its Flutter counterpart, API contract, and verification status |

---

## 6. Key Lessons Learned

1. **Single source of truth for financial formulas:** Even small rounding or charge-allocation drift breaks merchant trust; shared specs plus unit tests across web and mobile catch regressions immediately.
2. **Contract-first DTO mappers protect UIs:** Keeping API field quirks isolated inside mappers makes cross-platform parity straightforward when backend schemas evolve.
3. **Separate demo ergonomics from production safety:** Compile-time repository switching prevents mock fallbacks from ever leaking into live builds.
4. **Always enforce secret hygiene:** `.env` files (even frontend public base URLs) should stay untracked and documented via `.env.example`.

---

*Author: [Dhanush Kumar](https://github.com/Dhanush-coder-ux) · Portfolio: [port-folio-three-ashy.vercel.app](https://port-folio-three-ashy.vercel.app)*
