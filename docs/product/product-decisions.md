# FitFind — Approved Product Decisions

1. **Dual MVP Fulfillment (Path A & Path B):** Both **Reserve for In-Store Try-On** and **Request Delivery** are approved MVP fulfillment options. The Cart groups items by store while supporting **per-item fulfillment selection**.
2. **Unified Catalog & Branch Independence:** Each store maintains **one unified product catalog** shown in both the Global Marketplace and its Storefront. Products are never duplicated per branch; inventory quantities and pricing are managed at the physical branch level.
3. **Reservation Rules:** A reservation is a try-on request, not proof of purchase. `Pending` is not a confirmed hold; merchants must deliberately review and confirm (`Pending` → `Confirmed` → `Ready` → `Completed` → `Closed`). Actual purchase confirmation is a separate action.
4. **Delivery Rules:** Delivery uses separate delivery-specific statuses (`Pending Review`, `Accepted`, `Preparing`, `Dispatched / In Transit`, `Delivered`, `Closed`). Only verified completed deliveries/purchases qualify as verified commercial activity.
5. **Storefront Publication:** New stores are active internally but **unpublished (`Draft`) by default** until the owner completes setup and publishes.
6. **Plans & Billing:** Supports **FitFind Free** and an illustrative **FitFind Pro** upgrade option (final production pricing remains unfinalized).
7. **Name & Logo:** `FitFind` is a temporary codename; no final commercial logo is assumed.
