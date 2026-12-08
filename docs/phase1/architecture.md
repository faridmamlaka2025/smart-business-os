# Phase 1 — Architecture

## Tech Stack Rationale

| Layer | Choice | Why |
|---|---|---|
| Frontend | React + TypeScript + PWA | Mature, component model, PWA support via Service Worker |
| Backend | Node.js + Express | REST API, middleware for auth/RBAC, easy transactions |
| Database | PostgreSQL | ACID transactions, UUIDs, Decimal/Numeric for money, FK constraints |
| Offline | IndexedDB + Service Worker | Structured offline storage, PWA shell |
| Sync | Outbox Pattern (sync_queue table) | Reliable, idempotent sync with idempotency keys |

## Architecture Diagram

```
[React PWA Frontend] <--REST/GraphQL--> [Node.js Express Backend]
      |                                            |
      |-- IndexedDB (offline cache)               |-- PostgreSQL
      |-- Service Worker (shell)                 |-- Outbox (sync_queue)
```

## Backend Modules

- `auth` — JWT, password hashing (bcrypt), RBAC middleware
- `organizations` — org, branches, users, roles, permissions
- `inventory` — products, warehouses, stock_balances, stock_movements
- `sales` — sales, sale_items, payments, returns
- `hr` — employees, attendance, payroll
- `accounting` — expenses, journal_entries
- `sync` — outbox processing, idempotency keys

## Database Design

See `db/schema.sql`. All business tables have `branch_id` for multi-branch isolation.

## Data Flow

1. UI sends API request with JWT + branch_id.
2. Backend validates permissions (RBAC) and branch access.
3. Business logic runs in a DB transaction.
4. Changes are written to PostgreSQL.
5. Outbox records changes; sync worker pushes to cloud / other devices.
6. Offline: IndexedDB stores pending operations; sync on reconnect.

## Security

- HTTPS only.
- Password hashing (bcrypt).
- JWT with short expiry + refresh.
- RBAC enforced server-side.
- Audit logs for sensitive operations.
- SQL injection prevention via parameterized queries (pg driver).
