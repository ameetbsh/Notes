# E-commerce Platform with Payment Integration

A modular online store for catalog management, carts, checkout, orders, inventory, and payment workflows.

## Goals

- Support a complete browse-to-order customer journey.
- Keep inventory and payment state consistent under retries.
- Give operators clear tools for products, orders, and fulfillment.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API
- **Frontend:** HTML, CSS, jQuery
- **Persistence:** SQL Server
- **Fast state:** Redis for carts, product caching, and distributed locks
- **Contracts:** JSON
- **Payments:** Provider SDK such as Stripe or Adyen, behind a C# payment abstraction

## Core Features

1. Product catalog, variants, images, prices, and stock.
2. Search, filtering, categories, and customer accounts.
3. Guest and authenticated carts with merge-on-login behavior.
4. Checkout, address validation, tax, shipping, and discount codes.
5. Payment intent creation and signed webhook handling.
6. Order confirmation, fulfillment states, cancellation, and refunds.
7. Admin screens for products, stock, orders, and promotions.

## Suggested API

- `GET /api/products`
- `GET /api/products/{slug}`
- `GET /api/cart`
- `POST /api/cart/items`
- `POST /api/checkout/session`
- `GET /api/orders/{id}`
- `POST /api/payments/webhook`
- `POST /api/admin/products`

## API Design Notes

- Add `POST /api/carts/{id}/items`, `POST /api/checkout`, `POST /api/orders/{id}/cancel`, and `POST /api/orders/{id}/refund`.
- Require an idempotency key for checkout and payment writes, and expose order state separately from payment state.
- Use cursor pagination for catalog and order lists; return a stable price and inventory snapshot for checkout errors.

## SQL Server Model

- `Products(Id, Sku, Name, Description, Status, CreatedAt)`
- `ProductVariants(Id, ProductId, Sku, Price, StockQuantity)`
- `Carts(Id, UserId, AnonymousKey, UpdatedAt)`
- `CartItems(CartId, VariantId, Quantity, UnitPrice)`
- `Orders(Id, UserId, Status, TotalAmount, Currency, CreatedAt)`
- `OrderItems(OrderId, VariantId, Quantity, UnitPrice)`
- `Payments(Id, OrderId, ProviderReference, Status, Amount, CreatedAt)`
- `InventoryReservations(Id, OrderId, VariantId, Quantity, ExpiresAt)`

## Data Model Notes

- Snapshot prices, tax, and discounts on order items so historical orders do not change when the catalog changes.
- Use unique idempotency keys for checkout attempts and provider event IDs for payment transitions.
- Treat inventory reservations as expiring records linked to an order, then release or convert them transactionally.

## Redis Usage

- `cart:{userIdOrAnonymousKey}` for short-lived cart reads.
- Product and category cache entries with explicit invalidation.
- Distributed locks for inventory reservation.
- Idempotency keys for checkout and webhook processing.

## Implementation Details

- Reserve inventory and create payment intents atomically from the customer’s perspective.
- Treat payment webhooks as authoritative asynchronous transitions and make them replay-safe.
- Record order, fulfillment, refund, and price changes in an immutable timeline.

## MVP Plan

Use one catalog, one checkout path, and one fulfillment state machine for the first release. Keep promotions, multiple warehouses, subscriptions, and marketplace sellers out of the initial order flow.

The MVP is complete when inventory cannot oversell, payment retries are safe, and an order can move from checkout through fulfillment, cancellation, and refund.

1. Build catalog and product administration.
2. Add carts with SQL persistence and Redis caching.
3. Implement checkout totals and inventory reservations in a transaction.
4. Integrate payment intents without storing card details.
5. Process webhooks idempotently and transition orders.
6. Add order history, admin fulfillment, and integration tests.

## Important Test Cases

- Test concurrent checkout, expired carts, partial fulfillment, payment retries, refunds, and price changes.
- Verify inventory and order totals remain consistent after webhook reordering.

- Inventory cannot be oversold during concurrent checkout.
- Retrying a checkout request creates one payment and one order.
- Webhook signatures are verified before processing.
- Payment failure releases the inventory reservation.
- Prices are snapshotted on order items and do not change retroactively.

## Future Extensions

- Multi-vendor catalogs, subscriptions, recommendations, reviews, gift cards, and shipment tracking.
