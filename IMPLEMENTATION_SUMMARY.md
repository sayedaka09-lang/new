# Abo Elnaga Store - Implementation Status

## Current backend direction

The backend executable now has one Drogon runtime and uses the existing
PostgreSQL schema as its data source. `backend/CMakeLists.txt` deliberately
builds only `src/main.cc` and the JWT helper. The older `httplib` controllers,
handwritten models, and stub services remain in the tree but are not part of
the executable because their APIs do not match the Drogon runtime.

## Implemented backend paths

- Liveness (`GET /health`) and PostgreSQL readiness (`GET /ready`).
- JWT login, merchant registration, refresh, logout, current-user lookup, and
  password changes. Password hashes use PostgreSQL `pgcrypto` bcrypt.
- Category and product catalog responses, unit/price-tier lookup, and
  server-side cart totals.
- Merchant order placement and order listing. Product/unit/stock, price, and
  tax values are read from PostgreSQL; credit orders require an available
  merchant credit limit.
- Admin dashboard statistics, searchable resource lists, product/category and
  region creation, driver account management, order assignment, settlement
  review, and a credit-order aging report.
- Merchant self-registration creates an inactive pending account. Admins can
  approve or change merchant status; login and checkout remain blocked until
  approval.
- CORS preflight and configured merchant/admin/driver origins.

Checkout currently accepts cash or credit. Wallet and mixed payments, offer
discount calculation, returns, invoices, and native driver functions such as
GPS routing and offline sync are not implemented.
Redis is provisioned by Compose but is not used by these core routes. Swagger
and runtime migration commands are not provided.

The merchant portal has `/login` and `/register`; its home page includes
illustrated food, beverage, and cleaning category cards that filter the live
product catalog. The driver login uses the store's shared logo, Arabic font,
and visual palette. The admin portal has a role-checked `/login`. The admin dashboard uses live metrics and supports merchant activation,
product/category and region creation, driver account activation, order
assignment, settlement review, password changes, and CSV export for the aging
report. The driver portal is a responsive Next.js web app at `/driver/`.

Driver delivery and settlement actions use the PostgreSQL-backed API and the
`driver_collections` ledger. Migration `002_driver_collections.sql` must be
applied manually to an existing database volume; it is applied automatically
only when a fresh PostgreSQL data volume is initialized.

## Database and administrator setup

The Compose database now uses `postgis/postgis:16-3.4`, matching the schema's
`postgis`, `pgcrypto`, and `uuid-ossp` extensions. SQL files under
`backend/migrations` execute only when PostgreSQL initializes an empty data
volume.

The initial administrator is seeded from `ADMIN_EMAIL`, `ADMIN_PASSWORD`, and
`ADMIN_NAME`. Local development defaults are in `.env.example`; production
Compose requires `ADMIN_EMAIL` and `ADMIN_PASSWORD`. Existing database volumes
do not rerun initialization scripts. Change an existing administrator's
password with authenticated `POST /api/v1/auth/change-password`.

## Build and verification

Build the backend container:

```powershell
docker compose up -d --build backend
```

Check the running API:

```powershell
Invoke-RestMethod http://localhost:8080/health
Invoke-RestMethod http://localhost:8080/ready
```

The backend Docker image built successfully. The database migration was run
against a disposable PostgreSQL database with environment-provided admin
credentials. Local API smoke checks passed for admin and merchant login,
merchant registration, catalog serialization, pricing, order creation/listing,
password changes, dashboard/report queries, and CORS preflight.

Merchant and admin production builds pass with the registration flow and
dashboard changes. The merchant build still emits a pre-existing CSS nesting
warning.
