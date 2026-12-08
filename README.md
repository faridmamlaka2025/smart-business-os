# SMART BUSINESS OS

Enterprise Multi-Branch ERP + POS + Inventory + HR + Accounting System

## Architecture

- **Frontend**: React + TypeScript + PWA (Service Worker, IndexedDB, Outbox Pattern)
- **Backend**: Node.js + Express (REST API, JWT auth, RBAC middleware)
- **Database**: PostgreSQL (multi-branch via `branch_id`, UUIDs, Decimal for money)

## Tech Stack

- PostgreSQL (relational, transactions, Decimal/Numeric for money)
- React + TypeScript (PWA, responsive, RTL/LTR)
- Node.js + Express (REST API, JWT, RBAC)
- IndexedDB (offline storage), Service Worker (PWA shell)
- Outbox Pattern (sync queue, idempotency keys)

## Getting Started

```bash
# Backend
cd backend
npm install
npm run dev

# Frontend
cd frontend
npm install
npm run dev
```

## Database

PostgreSQL schema in `db/schema.sql`. Run migrations.

## Phase 1 Deliverables

See `docs/phase1/` for architecture, database design, and UI design.
