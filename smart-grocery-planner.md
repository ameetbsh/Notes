# Smart Grocery Planner

A household shopping app that turns meal plans, pantry stock, and preferences into efficient grocery trips.

## Core Features

- Shared grocery lists with quantities, stores, aisles, and priorities.
- Pantry inventory, expiration dates, substitutions, and barcode entry.
- Meal-plan integration and automatic list generation.
- Price tracking, budgets, coupons, recurring items, and trip history.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API
- **Frontend:** HTML, CSS, jQuery
- **Database:** SQL Server
- **Cache and sync:** Redis and SignalR

## Suggested API

- `POST /api/households`
- `POST /api/households/{id}/members/invitations`
- `POST /api/grocery-lists`
- `POST /api/grocery-lists/{id}/items`
- `PATCH /api/grocery-items/{id}`
- `POST /api/pantry-items`
- `POST /api/grocery-lists/{id}/generate-from-meal-plan`
- `POST /api/grocery-lists/{id}/merge`
- `GET /api/grocery-lists/{id}/changes?after={revision}`

Use revisions or change tokens on shared-list writes so offline clients can reconcile instead of overwriting each other.

## Suggested Data Model

- `Households(Id, Name, OwnerId, CreatedAt)`
- `HouseholdMembers(HouseholdId, UserId, Role, JoinedAt)`
- `Stores(Id, Name, Address, AislesJson)`
- `GroceryLists(Id, HouseholdId, StoreId, Name, Status, CreatedAt)`
- `GroceryItems(Id, GroceryListId, Name, Quantity, Unit, Aisle, Priority, IsChecked)`
- `PantryItems(Id, HouseholdId, Name, Quantity, Unit, ExpiresOn, Location)`
- `MealPlanItems(Id, HouseholdId, RecipeId, PlannedFor, Servings)`
- `ItemChanges(Id, GroceryItemId, ActorId, ChangeType, PayloadJson, CreatedAt)`

Preserve the source meal or pantry item for generated grocery entries and use revisions to merge concurrent household edits.

## Implementation Details

- Represent quantities with units and preserve the source meal or pantry item for every list entry.
- Merge compatible items conservatively and require confirmation for substitutions or unit conversions.
- Synchronize household edits with revisions so checking an item cannot erase a newly added quantity.

## MVP Plan

Focus on shared lists, items, stores, and checking off purchases before adding pantry intelligence or price integrations. Make household synchronization and unit handling explicit from the first release.

The MVP is complete when two household members can edit one list concurrently without losing quantities, notes, or checked state.

1. Add households, lists, items, stores, and shared editing.
2. Implement pantry tracking, meal-plan imports, and aisle grouping.
3. Add budgets, price history, reminders, and tests.

## Important Tests

- Test concurrent checks, quantity merges, unit conversion failures, expired items, and deleted stores.
- Verify offline synchronization resolves conflicts without losing a household member’s edits.

- Concurrent edits merge without losing checked or added items.
- Household members receive only the permissions granted to them.
- Expired products are flagged without silently deleting inventory.
