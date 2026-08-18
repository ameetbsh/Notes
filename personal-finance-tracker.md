# Personal Finance Tracker

A private budgeting application for importing transactions, categorizing spending, tracking recurring bills, and planning goals.

## Goals

- Give users a trustworthy view of income, spending, and cash flow.
- Make recurring expenses and budget drift easy to spot.
- Keep financial data auditable and exportable.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API
- **Frontend:** HTML, CSS, jQuery
- **Persistence:** SQL Server
- **Fast state:** Redis for dashboard caches, import jobs, and rate limits
- **Contracts:** JSON

## Core Features

1. Accounts, categories, payees, and transaction entry.
2. CSV import with preview, mapping, and duplicate detection.
3. Monthly budgets and category spending progress.
4. Recurring income and bill detection.
5. Savings goals and net-worth snapshots.
6. Filters, date ranges, charts, and CSV export.
7. Audit history for edits and import results.

## Suggested API

- `GET /api/accounts`
- `GET /api/transactions?from={date}&to={date}`
- `POST /api/transactions/import`
- `PUT /api/transactions/{id}`
- `GET /api/budgets/{year}/{month}`
- `POST /api/goals`
- `GET /api/dashboard/summary`

## API Design Notes

- Add `POST /api/imports`, `GET /api/imports/{id}`, `GET /api/transactions/{id}/audit`, and `POST /api/transactions/{id}/split`.
- Require idempotency keys for imports and return preview, validation, and reconciliation results before committing rows.
- Use cursor pagination for transactions and never expose account data through dashboard cache keys or aggregate endpoints without authorization.

## SQL Server Model

- `Accounts(Id, UserId, Name, Type, Currency, CurrentBalance)`
- `Transactions(Id, AccountId, PostedAt, Amount, Payee, CategoryId, ExternalKey, Notes)`
- `Categories(Id, UserId, Name, ParentCategoryId)`
- `Budgets(Id, UserId, CategoryId, Year, Month, LimitAmount)`
- `Goals(Id, UserId, Name, TargetAmount, CurrentAmount, TargetDate)`
- `ImportBatches(Id, UserId, FileName, Status, ImportedCount, DuplicateCount, CreatedAt)`

## Data Model Notes

- Store amounts as integer minor units with an ISO currency code and use a unique source key per imported transaction.
- Model transfers as linked ledger entries so account balances reconcile without hiding movement between accounts.
- Keep import rows and transaction edits auditable; dashboard summaries should be rebuildable from the ledger.

## Redis Usage

- Cache dashboard summaries by user and month.
- Queue and track CSV import jobs with progress and expiry.
- Store short-lived idempotency keys for imports and transaction writes.
- Apply per-user rate limits to exports and imports.

## Implementation Details

- Store money as integer minor units with an explicit currency and transaction date.
- Make imports idempotent using provider identifiers and retain source records for reconciliation.
- Separate pending, posted, and reconciled states so balances remain explainable.

## MVP Plan

Limit the first release to manual transactions, accounts, categories, and one budget view. Add imports only after reconciliation rules and duplicate handling are explicit; defer investment and tax workflows.

The MVP is complete when users can explain every balance from persisted transactions and correct an error without destroying the original audit trail.

1. Add authenticated account, category, and transaction CRUD.
2. Implement CSV preview, mapping, validation, and idempotent import.
3. Add monthly budgets and summary queries.
4. Build responsive jQuery tables and dashboard charts.
5. Add recurring transaction rules, goals, and exports.
6. Test money precision, time zones, duplicate imports, and authorization.

## Important Test Cases

- Test duplicate imports, pending-to-posted transitions, transfers, refunds, and month boundaries.
- Verify currency conversion, shared-account permissions, and corrected totals remain reproducible.

- Monetary values use decimal arithmetic and never binary floating point.
- Re-importing the same file does not duplicate transactions.
- A user cannot access another user's account or cached summary.
- Dashboard totals reconcile with the transaction ledger.

## Future Extensions

- Bank-provider integrations, household sharing, receipt attachments, alerts, and tax-category reports.
