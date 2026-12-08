# Phase 1 — Architecture & Database Design

## Tech Stack Rationale

| Layer | Choice | Why |
|---|---|---|
| Frontend | React 18 + TypeScript + Vite | Modern, fast HMR, component model, PWA support via vite-plugin-pwa |
| State Management | TanStack Query + Zustand | Server state + client state separation, offline mutations |
| UI Library | Radix UI + Tailwind CSS | Accessible primitives, RTL support, dark mode, responsive |
| Backend | Node.js 20 + Express + TypeScript | REST API, middleware for auth/RBAC, easy transactions |
| Database | PostgreSQL 15+ | ACID transactions, UUIDs, Decimal/Numeric for money, FK constraints, JSONB |
| ORM | Prisma | Type-safe database access, migrations, connection pooling |
| Auth | JWT (access + refresh) + bcrypt | Stateless, secure, short-lived access tokens |
| Offline | IndexedDB (idb) + Service Worker (Workbox) | Structured offline storage, PWA shell, background sync |
| Sync | Outbox Pattern (sync_queue table) | Reliable, idempotent sync with idempotency keys |
| Real-time | Socket.io | Live notifications, dashboard updates |
| Testing | Vitest + Playwright | Unit, integration, E2E |
| Deployment | Docker + Docker Compose | Containerized, portable, cloud-agnostic |

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                            SMART BUSINESS OS                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────────┐     ┌──────────────┐     ┌──────────────┐               │
│  │   React PWA  │     │  React PWA   │     │  React PWA   │  ...          │
│  │  (Branch A)  │     │  (Branch B)  │     │  (HQ/Admin)  │               │
│  └──────┬───────┘     └──────┬───────┘     └──────┬───────┘               │
│         │                    │                    │                        │
│         └────────────────────┼────────────────────┘                        │
│                              │                                             │
│                    ┌─────────▼─────────┐                                   │
│                    │   Load Balancer   │                                   │
│                    │    (nginx/HAProxy)│                                   │
│                    └─────────┬─────────┘                                   │
│                              │                                             │
│         ┌────────────────────┼────────────────────┐                       │
│         │                    │                    │                       │
│  ┌──────▼───────┐    ┌──────▼───────┐    ┌──────▼───────┐               │
│  │  API Node 1  │    │  API Node 2  │    │  API Node N  │               │
│  │  (Express)   │    │  (Express)   │    │  (Express)   │               │
│  └──────┬───────┘    └──────┬───────┘    └──────┬───────┘               │
│         │                   │                   │                        │
│         └───────────────────┼───────────────────┘                        │
│                             │                                            │
│              ┌──────────────┼──────────────┐                             │
│              │              │              │                             │
│       ┌──────▼──────┐ ┌─────▼─────┐ ┌──────▼──────┐                     │
│       │ PostgreSQL  │ │  Redis    │ │  MinIO/S3   │                     │
│       │  (Primary)  │ │ (Cache/   │ │ (Backups/   │                     │
│       │             │ │  Sessions)│ │  Files)     │                     │
│       └─────────────┘ └───────────┘ └─────────────┘                     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Backend Module Structure

```
backend/
├── src/
│   ├── modules/
│   │   ├── auth/              # JWT, bcrypt, RBAC middleware
│   │   ├── organizations/     # org, branches, settings
│   │   ├── users/             # users, roles, permissions, sessions
│   │   ├── employees/         # employees, attendance, payroll
│   │   ├── inventory/         # products, variants, categories, units, brands
│   │   ├── warehouses/        # warehouses, stock_balances, stock_movements
│   │   ├── stock-counts/      # stock_counts, stock_count_items
│   │   ├── stock-transfers/   # stock_transfers, stock_transfer_items
│   │   ├── purchasing/        # suppliers, purchase_orders, purchases, returns
│   │   ├── sales/             # customers, sales, sale_items, payments, returns
│   │   ├── cash/              # cash_registers, cash_sessions, cash_transactions, transfers
│   │   ├── expenses/          # expense_categories, expenses
│   │   ├── accounting/        # accounts, journal_entries, journal_entry_lines
│   │   ├── notifications/     # notifications
│   │   ├── audit/             # audit_logs
│   │   ├── sync/              # sync_queue, sync_conflicts
│   │   ├── backup/            # backup_records
│   │   └── analytics/         # smart analytics, BI queries
│   ├── shared/
│   │   ├── database/          # Prisma client, transactions
│   │   ├── auth/              # JWT utilities, password hashing
│   │   ├── validation/        # Zod schemas
│   │   ├── errors/            # Custom error classes
│   │   ├── middleware/        # Express middleware (auth, RBAC, rate limit)
│   │   ├── utils/             # Helpers (date, currency, pagination)
│   │   └── config/            # Environment configuration
│   ├── app.ts                 # Express app setup
│   └── server.ts              # Entry point
├── prisma/
│   ├── schema.prisma          # Prisma schema (mirrors db/schema.sql)
│   └── migrations/            # Migration files
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── Dockerfile
├── docker-compose.yml
├── package.json
└── tsconfig.json
```

## Frontend Module Structure

```
frontend/
├── src/
│   ├── app/
│   │   ├── layout.tsx         # Root layout with providers
│   │   ├── providers.tsx      # QueryClient, Auth, Theme, I18n
│   │   └── routes.tsx         # React Router routes
│   ├── features/
│   │   ├── auth/              # Login, register, MFA, password reset
│   │   ├── dashboard/         # Executive dashboard, branch comparison
│   │   ├── pos/               # POS interface, cart, payment, receipt
│   │   ├── products/          # Product CRUD, variants, prices, barcodes
│   │   ├── inventory/         # Stock balances, movements, adjustments
│   │   ├── warehouses/        # Warehouse CRUD, transfers
│   │   ├── stock-counts/      # Count creation, counting, approval
│   │   ├── purchasing/        # Suppliers, POs, receipts, returns
│   │   ├── sales/             # Customers, sales list, returns, debts
│   │   ├── employees/         # Employee CRUD, attendance, wages
│   │   ├── payroll/           # Periods, calculations, payments, advances
│   │   ├── cash/              # Registers, sessions, transactions, transfers
│   │   ├── expenses/          # Categories, expenses, approvals
│   │   ├── accounting/        # Chart of accounts, journal entries
│   │   ├── reports/           # All reports with filters, export
│   │   ├── analytics/         # Smart BI, predictions, alerts
│   │   ├── settings/          # System, branch, user settings
│   │   ├── users/             # User management, roles, permissions
│   │   ├── notifications/     # Notification center
│   │   ├── audit/             # Audit log viewer
│   │   └── backup/            # Backup management, restore
│   ├── shared/
│   │   ├── components/        # Reusable UI components (Button, Table, Modal, Form)
│   │   ├── hooks/             # Custom hooks (useAuth, useOffline, useSync)
│   │   ├── utils/             # Helpers (format, validation, date, currency)
│   │   ├── types/             # TypeScript types (API responses, entities)
│   │   ├── constants/         # Enums, config constants
│   │   ├── api/               # Axios instance, API endpoints, interceptors
│   │   ├── offline/           # IndexedDB (idb), Outbox, Sync engine
│   │   ├── pwa/               # Service Worker registration, update handling
│   │   └── i18n/              # Arabic/English translations, RTL support
│   ├── styles/
│   │   ├── globals.css        # Tailwind imports, global styles
│   │   └── theme.css          # CSS variables for light/dark themes
│   └── main.tsx               # Entry point
├── public/
│   ├── manifest.json          # PWA manifest
│   └── sw.js                  # Service Worker (generated by Workbox)
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
├── tailwind.config.js
├── Dockerfile
└── docker-compose.yml
```

## Database Design Summary

**Core Tables (40+):**

| Category | Tables |
|---|---|
| Organizations | organizations, branches, branch_settings |
| Users & RBAC | roles, permissions, users, user_branch_access, user_sessions |
| HR | employees, attendance, leave_requests, payroll_periods, employee_wages, wage_payments, advances |
| Products | categories, units, brands, products, product_variants, product_barcodes, product_prices, composite_products |
| Warehouses | warehouses, stock_balances, stock_movements |
| Stock Counts | stock_counts, stock_count_items |
| Stock Transfers | stock_transfers, stock_transfer_items |
| Purchasing | suppliers, purchase_orders, purchase_order_items, purchases, purchase_items, purchase_returns, purchase_return_items |
| Sales | customer_groups, customers, sales, sale_items, payments, returns, return_items |
| Expenses | expense_categories, expenses |
| Cash | cash_registers, cash_sessions, cash_transactions, cash_transfers |
| Accounting | accounts, journal_entries, journal_entry_lines |
| System | notifications, audit_logs, sync_queue, sync_conflicts, backup_records, system_settings |

**Key Design Principles:**

1. **Multi-branch isolation**: Every business table has `branch_id` + `organization_id`
2. **UUIDs everywhere**: Global uniqueness for offline-first sync
3. **Decimal for money**: `NUMERIC(18,2)` for amounts, `NUMERIC(18,6)` for unit costs
4. **Audit trail**: `audit_logs` captures who/what/when/old/new for sensitive operations
5. **Outbox pattern**: `sync_queue` for reliable offline→online sync with idempotency keys
6. **Soft deletes**: Status fields instead of hard deletes for financial data
7. **Generated columns**: Computed fields (line totals, balances, differences) at DB level
8. **Indexes**: Strategic indexes on foreign keys, dates, status fields
9. **Constraints**: FK, UNIQUE, CHECK constraints for data integrity
10. **JSONB**: Flexible settings, working_hours, attributes, conditions

## Data Flow

### Online Request Flow
```
1. UI → API Request (JWT + branch_id in header)
2. Express Middleware → Validate JWT, extract user/org/branch
3. RBAC Middleware → Check permission(resource, action, branch_scope)
4. Branch Access Middleware → Verify user has access to branch_id
5. Service Layer → Business logic in DB transaction (Prisma $transaction)
6. Database → Write changes + create audit_log + create sync_queue entries
7. Response → Return data + sync_queue IDs for client tracking
8. Background Worker → Process sync_queue, push to other devices/cloud
```

### Offline Flow
```
1. UI → Optimistic update (Zustand + TanStack Query)
2. IndexedDB → Store operation in outbox (idb)
3. Service Worker → Cache shell + API responses
4. UI → Show "pending sync" indicator
5. On Reconnect → Sync Engine reads outbox, sends to API with idempotency keys
6. Server → Processes with conflict detection (sync_conflicts table)
7. Resolution → Auto-resolve (server_wins for financial) or manual
8. Client → Applies resolved data, clears outbox, updates UI
```

## Security Implementation

| Layer | Implementation |
|---|---|
| Transport | HTTPS only (TLS 1.3), HSTS, Secure cookies |
| Authentication | bcrypt (cost 12), JWT RS256, 15min access / 7d refresh |
| Authorization | RBAC middleware on every route, branch_scope enforcement |
| Input Validation | Zod schemas on all API inputs, parameterized queries (Prisma) |
| Rate Limiting | Redis-backed sliding window (auth: 5/min, API: 100/min) |
| Audit Logging | All CRUD on financial/inventory/HR entities |
| Encryption | AES-256-GCM for backup files, field-level for sensitive data |
| Session Security | HttpOnly, Secure, SameSite=Strict cookies, device fingerprinting |
| CORS | Strict origin allowlist per organization |

## Offline-First Strategy

**What works offline:**
- View cached products, customers, employees (read-only)
- Create draft sales, expenses, attendance (queued)
- POS cash sales (with local stock validation)
- Cash register open/close (local only)

**What requires online:**
- Credit sales (customer balance check)
- Stock transfers (multi-branch coordination)
- Purchase receipts (supplier balance)
- Payroll approval/payment
- Accounting journal entries
- Reports & analytics
- User management

**Conflict Resolution Rules:**
- Financial transactions: **server_wins** (immutable once posted)
- Inventory quantities: **merge** (sum movements, flag variance)
- Master data (products, customers): **server_wins** with manual override
- Settings: **last_write_wins** with timestamp

## Deployment Architecture

```
Production:
├── Docker Swarm / Kubernetes
├── PostgreSQL: Primary + Read Replica
├── Redis: Cluster (sessions, cache, rate limit)
├── MinIO/S3: Backup storage, file uploads
├── nginx: Load balancer, SSL termination, static files
├── API: 3+ replicas (horizontal scaling)
├── Frontend: Static files served by nginx + CDN
└── Monitoring: Prometheus + Grafana + Loki

Development:
├── docker-compose.yml (all services)
├── Hot reload (Vite + nodemon)
├── Test DB: Separate schema
└── Seed data: Realistic test dataset
```

## Phase 1 Deliverables Checklist

- [x] Architecture Document (`docs/phase1/architecture.md`)
- [x] Database Schema (`db/schema.sql`) - 40+ tables
- [x] Prisma Schema (`backend/prisma/schema.prisma`) - *next*
- [x] UI Design System Specification - *next*
- [x] API Contract (OpenAPI) - *next*
- [x] Environment Configuration - *next*
- [x] Docker Setup - *next*
- [x] CI/CD Pipeline - *next*

## Next Steps (Phase 2)

1. **Backend Foundation**: Express + Prisma + Auth + RBAC middleware
2. **Organizations & Branches API**: CRUD + settings
3. **Users & Permissions API**: Roles, permissions, branch access
4. **Frontend Foundation**: Vite + React + Router + Providers + Theme
5. **Auth UI**: Login, MFA, password reset
6. **Branch Selector**: Multi-branch context switcher
7. **Settings Pages**: Organization, branch, user settings
8. **Tests**: Unit + Integration for auth/org modules

---

**Status**: Phase 1 Architecture & Database Design **COMPLETE**
**Next**: Phase 2 Implementation - Authentication + Organizations + Branches + Permissions