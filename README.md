# FitFind — UI/UX Prototypes & Design System Repository

**FitFind** *(temporary project codename)* is a local fashion marketplace graduation project connecting shoppers with independent physical clothing stores and boutiques through three integrated experiences: **Global Marketplace**, **Individual Storefront**, and **Merchant Workspace**.

> **Note:** This repository contains **static HTML/CSS/JS visual prototypes** and **UI/UX documentation** exported and organized from Stitch. It does not contain a production backend or database.

---

## Table of Contents

- [Main Product Experiences](#main-product-experiences)
- [Prototype Gallery Instructions](#prototype-gallery-instructions)
- [Repository Structure](#repository-structure)
- [Design System Summary](#design-system-summary)
- [Documentation Navigation](#documentation-navigation)
- [Important Product Decisions](#important-product-decisions)
- [Known Limitations](#known-limitations)

---

## Main Product Experiences

1. **Global Marketplace (`PA-01`):** Unified cross-store discovery, search, attribute filtering, variant & branch availability checks, and per-item fulfillment initiation.
2. **Individual Storefront (`PA-02`):** Branded public Store Profile per business (`SCR-08`) displaying its identity, unified catalog, physical branches, and collections.
3. **Merchant Workspace (`PA-04` / `PA-05`):** Private operational portal for owners and authorized staff to manage Storefront setup, physical branches, unified catalog, branch-level stock/pricing, reservation queues, and delivery orders.

---

## Prototype Gallery Instructions

Open **[`prototypes/index.html`](prototypes/index.html)** to search, filter, and launch all **92 unique HTML prototypes** organized by category.

### Local HTTP Preview (Recommended)
All prototypes are standalone HTML documents using Tailwind CSS CDN and Google Fonts. You can open them directly in a browser, or run a local static server from the repository root:

```bash
python -m http.server 8080
# Then open: http://localhost:8080/prototypes/index.html
```

---

## Repository Structure

```text
.
├── README.md
├── CHANGELOG.md
├── .gitignore
├── docs/
│   ├── README.md
│   ├── audit/
│   │   ├── FILE_RENAME_MAP.md
│   │   └── PROJECT_AUDIT.md
│   ├── design-system/
│   │   └── design-system.md
│   ├── product/
│   │   ├── product-decisions.md
│   │   └── product-overview.md
│   └── screens/
│       ├── customer-screens.md
│       ├── merchant-screens.md
│       └── shared-screens.md
└── prototypes/
    ├── index.html                  # Central Visual Prototype Gallery
    ├── customer/
    │   ├── marketplace/            # SCR-01 to SCR-07 & interaction states
    │   ├── storefront/             # SCR-08 Storefront & modals
    │   └── account/                # SCR-09 to SCR-11 & measurements
    ├── merchant/                   # SCR-14 to SCR-28 Merchant Portal
    └── shared/                     # SCR-29, SCR-30, CMP-01, CMP-33/31, CMP-35
```

---

## Design System Summary

See [docs/design-system/design-system.md](docs/design-system/design-system.md) for full tokens.

- **Approved Palette:** Deep Plum (`#422047`), Mint (`#8BE0C3`), Warm Cream (`#F7F2EA`), Dark Charcoal (`#29212B`), White (`#FFFFFF`)
- **Typography:** Serif Display for major editorial headings, **Manrope** for English UI/body, **Alexandria** for Arabic UI/RTL support.

---

## Documentation Navigation

- [Documentation Index](docs/README.md)
- [Product Overview](docs/product/product-overview.md) & [Approved Product Decisions](docs/product/product-decisions.md)
- [Customer Screens (`SCR-01`–`SCR-13`)](docs/screens/customer-screens.md)
- [Merchant Screens (`SCR-14`–`SCR-28`)](docs/screens/merchant-screens.md)
- [Shared Screens & Components](docs/screens/shared-screens.md)
- [Project Audit](docs/audit/PROJECT_AUDIT.md) & [File Rename Map](docs/audit/FILE_RENAME_MAP.md)

---

## Important Product Decisions

- **Dual MVP Fulfillment:** Both *Reserve for In-Store Try-On* and *Request Delivery* are MVP options; the Cart supports **per-item fulfillment selection**.
- **Single Unified Catalog:** One catalog per store shared across Global Marketplace and Storefront; inventory and pricing vary by physical branch.
- **Reservation vs. Purchase:** Reservations (`Pending` → `Confirmed` → `Ready` → `Completed` → `Closed`) are try-on requests, not proof of purchase.

---

## Known Limitations

- **External CDN Dependency:** Prototypes load Tailwind CSS and Google Fonts from public CDNs and use external sample photography; internet access is required for full styling.
- **Static Prototypes:** Data shown in prototypes is hardcoded mock data; no backend API or database is included in this repository.
- **Unexported Screens:** `SCR-12` (Customer Messages) and `SCR-26` (Merchant Q&A) do not have standalone HTML exports in this folder.
