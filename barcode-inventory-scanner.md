# Barcode and Inventory Scanner

A mobile-friendly inventory system for receiving stock, scanning products, counting items, and tracking locations.

## Core Features

- Barcode scanning with product and SKU lookup.
- Warehouses, bins, stock movements, transfers, and adjustments.
- Purchase receipts, reorder thresholds, and low-stock alerts.
- Cycle counts, discrepancy approval, imports, and audit history.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API
- **Frontend:** HTML, CSS, jQuery with camera-scanning support
- **Database:** SQL Server
- **Cache:** Redis for product lookup and synchronized work queues

## Suggested API

- `GET /api/products/by-barcode/{barcode}`
- `POST /api/receipts`
- `POST /api/receipts/{id}/lines`
- `POST /api/stock-movements`
- `POST /api/cycle-counts`
- `POST /api/cycle-counts/{id}/complete`
- `GET /api/stock?productId={productId}&locationId={locationId}`
- `GET /api/stock-movements?from={date}&to={date}`

Accept an idempotency key on scan-driven writes and return the resulting movement so offline clients can safely retry.

## Suggested Data Model

- `Products(Id, Sku, Name, Barcode, Unit, ReorderPoint, IsActive)`
- `Locations(Id, WarehouseId, Code, Type, Capacity)`
- `Warehouses(Id, OrganizationId, Name, Address, Status)`
- `StockBalances(Id, ProductId, LocationId, Quantity, ReservedQuantity, UpdatedAt)`
- `StockMovements(Id, ProductId, FromLocationId, ToLocationId, Quantity, MovementType, IdempotencyKey, CreatedAt)`
- `Receipts(Id, WarehouseId, SupplierReference, Status, ReceivedAt)`
- `ReceiptLines(Id, ReceiptId, ProductId, LocationId, Quantity, BarcodeValue)`
- `CycleCounts(Id, LocationId, Status, StartedAt, CompletedAt)`

Use a movement ledger as the source of truth and derive balances transactionally; unique barcode aliases should not silently point to two products.

## Implementation Details

- Treat receiving, transfer, count, and adjustment operations as atomic stock movements.
- Use device or scan identifiers for idempotency when connectivity causes retries.
- Keep an immutable balance ledger so current inventory can be reconciled and rebuilt.

## MVP Plan

Support products, locations, barcode lookup, receiving, transfers, and counts before purchasing automation. Keep one warehouse model and make every correction reviewable.

The MVP is complete when a scan produces an atomic stock movement, current balances reconcile, and an offline retry cannot double-count inventory.

1. Add products, locations, barcode aliases, and stock balances.
2. Implement receiving, transfers, scanning, and cycle counts.
3. Add reorder alerts, imports, permissions, and tests.

## Important Tests

- Test unknown, duplicated, damaged, and rapidly repeated scans across online and offline modes.
- Verify a failed transfer or count can be retried without changing stock twice.

- Stock movements are atomic and cannot produce negative stock accidentally.
- Replayed scans do not duplicate receipts or adjustments.
- Every manual correction records an actor, reason, and timestamp.
