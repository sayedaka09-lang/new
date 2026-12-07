# Abo Elnaga Store - Wholesale Distribution Management System

نظام إدارة التوزيع بالجملة لمتجر أبو النجا - نظام متكامل لإدارة التجار، المندوبين، المخزون، الطلبات، والتحصيلات.

## 🏗️ Architecture Overview

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  Merchant App   │     │   Admin App     │     │  Driver App     │
│  (Next.js 14)   │     │  (Next.js 14)   │     │  (Flutter/     │
│  PWA Ready      │     │  Dashboard      │     │   React Native) │
└────────┬────────┘     └────────┬────────┘     └────────┬────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │     NGINX Reverse       │
                    │      Proxy (SSL)        │
                    └────────────┬────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │   C++ Backend (Drogon)  │
                    │   REST API + WebSocket  │
                    └────────────┬────────────┘
                                 │
         ┌───────────────────────┼───────────────────────┐
         │                       │                       │
┌────────▼────────┐    ┌────────▼────────┐    ┌────────▼────────┐
│  PostgreSQL 16  │    │     Redis 7     │    │  External APIs  │
│  (Data + GIS)   │    │ (Cache/Sessions)│    │ (Payments/SMS)  │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

## 🚀 Tech Stack

### Backend (Core)
- **Language**: C++20 with Drogon Framework
- **Database**: PostgreSQL 16 with PostGIS
- **Cache**: Redis 7
- **Auth**: JWT (HS256) with Refresh Tokens
- **API**: RESTful with OpenAPI/Swagger

### Frontend
- **Merchant Portal**: Next.js 14 (App Router) + TypeScript + Tailwind CSS
- **Admin Dashboard**: Next.js 14 + TypeScript + Tailwind CSS
- **Driver Portal**: Next.js 14 web app (mobile-friendly)
- **State**: Zustand + TanStack Query
- **PWA**: Service Worker + Web App Manifest

### Infrastructure
- **Containerization**: Docker + Docker Compose
- **Reverse Proxy**: Nginx with SSL/TLS
- **CI/CD**: GitHub Actions
- **Monitoring**: Prometheus + Grafana (planned)

## 📋 Features

### 🏪 Merchant Portal (التاجر)
- ✅ **Product Catalog**: Categories, search, barcode scan, tiered pricing
- ✅ **Smart Cart**: Min order validation, offers (Buy X Get Y, cashback), real-time pricing
- ✅ **Orders**: Create, track, reorder, cancel, invoices download
- ✅ **Wallet**: Store credit, cashback, transaction history
- ✅ **Loyalty**: Points earning/redemption, expiry tracking
- ✅ **Account Statement**: Credit sales, due dates, aging report
- ✅ **PWA**: Offline-capable, installable, push notifications

### 🎛️ Admin Dashboard (الإدارة)
- ✅ **Real-time Dashboard**: Revenue, orders, merchants, drivers, stock alerts
- ✅ **Merchant Management**: CRUD, credit limits, payment terms, status control
- ✅ **Order Management**: Review, assign drivers, print, status updates
- ✅ **Driver Management**: CRUD, status, location tracking
- ✅ **Product/Inventory**: CRUD, price tiers, offers, Excel price upload
- ✅ **Warehouse Ops**: Stock levels, movements, purchase orders, dispatch notes
- ✅ **Daily Settlements**: Driver cash reconciliation, discrepancy handling
- ✅ **Reports**: Sales, top products, driver performance, aging, cash flow, tax
- ✅ **Regions/Geofencing**: Delivery zones, min orders, schedules

### 🚚 Driver Portal (المندوب)
- ✅ View assigned orders and merchant delivery details
- ✅ Start delivery and record full delivery with partial payment support
- ✅ Record daily collections and submit cash settlement for admin review
- ✅ Admin can create, activate, deactivate, and region-assign driver accounts
- 📱 Native Flutter/React Native app, offline sync, GPS routing, and proof-of-delivery remain future work

## 🗄️ Database Schema

Key tables:
- **users** - Authentication & roles
- **merchants** - Trader profiles, credit limits, balances
- **drivers** - Driver profiles, vehicles, shifts
- **products** - Catalog with units, price tiers, offers
- **orders** - Full lifecycle with items, payments, delivery
- **invoices** - E-invoice compliant
- **inventory_stock** - Multi-warehouse, reservations
- **wallets/transactions** - Store credit & cashback
- **loyalty** - Programs, points, transactions
- **driver_settlements** - Daily cash reconciliation
- **regions** - Geofencing with PostGIS polygons

## 🛠️ Quick Start

### Prerequisites
- Docker 24+ & Docker Compose 2.24+
- 4GB+ RAM, 20GB+ disk
- Domain with SSL (for production)

### Development
```bash
# Clone and configure
git clone <repo>
cd abo-elnaga-store
Copy-Item .env.example .env
# Edit .env with your values

# Build and start all services
docker compose up --build -d

# View logs
docker-compose logs -f backend
```

### Access Points
- **Merchant App**: http://localhost:3000
- **Admin Dashboard**: http://localhost:3001
- **Driver Portal**: http://localhost:3002/driver/
- **API Backend**: http://localhost:8080
- **Health Check**: http://localhost:8080/health
- **Readiness Check**: http://localhost:8080/ready

For local development, the API accepts both `localhost` and `127.0.0.1` for
each configured portal origin on the same port. Other origins must be explicitly
configured with `CORS_ORIGIN_MERCHANT`, `CORS_ORIGIN_ADMIN`, or `CORS_ORIGIN_DRIVER`.

The local database seed creates the administrator from `ADMIN_EMAIL` and
`ADMIN_PASSWORD` in `.env.example`. Change those values before deployment.
The migration scripts in `backend/migrations` run only when PostgreSQL first
initializes an empty data volume. For an existing installation, change the
administrator password through the authenticated `POST /api/v1/auth/change-password`
endpoint.

For an existing database, apply the email-verification migration once with:
```bash
docker compose exec -T postgres psql -v ON_ERROR_STOP=1 -U abo_elnaga -d abo_elnaga -f /docker-entrypoint-initdb.d/003_auth_verification_codes.sql
docker compose exec -T postgres psql -v ON_ERROR_STOP=1 -U abo_elnaga -d abo_elnaga -f /docker-entrypoint-initdb.d/004_auth_session_version.sql
docker compose exec -T postgres psql -v ON_ERROR_STOP=1 -U abo_elnaga -d abo_elnaga -f /docker-entrypoint-initdb.d/005_product_inventory_ledger.sql
```
The product ledger migration creates the product-change history and records
current stock balances as opening movements for existing products. In the admin
portal, edit product details and prices from **Products**; record stock receipts
and issues from **Inventory**. Each stock operation updates the product balance,
the main warehouse balance, and the movement ledger atomically. Issues cannot
reduce stock below quantities already reserved for orders.
Configure `RESEND_API_KEY` and `EMAIL_FROM` in `.env` to enable verification
and password-recovery email. Recovery emails include a single-use link and a
six-digit OTP, both valid for 10 minutes. The link opens the correct merchant,
admin, or driver reset page; its code is carried in the URL fragment and removed
from the address bar after the page reads it. `EMAIL_API_URL` defaults to
`https://api.resend.com`.
Set `REQUIRE_EMAIL_VERIFICATION=true` to prevent unverified merchants from
signing in. Without email delivery configured, accounts still require admin
approval and email-based recovery is unavailable.
Password resets and password changes revoke existing sessions; a password
change returns fresh tokens for the current session. Production Compose uses
`/admin` and `/driver` prefixes for reset links; set `ADMIN_BASE_PATH` or
`DRIVER_BASE_PATH` if the reverse-proxy routes differ.

The merchant portal provides `/login` and `/register`. New merchant accounts
remain pending until an administrator approves them in the Admin dashboard.
Email confirmation is available at `/verify-email`; password recovery is at
`/forgot-password`.
The Admin dashboard uses live database data for its overview and searchable
resource lists. Administrators can approve or disable merchants, add products
and categories, create delivery regions and driver accounts, assign eligible
orders to active drivers in the merchant's region, and approve or flag driver
settlements. Product and delivery changes are available to the merchant and
driver workflows immediately. Checkout supports cash, credit, full wallet
payments, and wallet-plus-amount-due-at-delivery payments. Wallet balance and
loyalty history update when an order is placed.
The Admin dashboard also provides a searchable account-management page for
administrators, merchants, and drivers. Accounts without business history can
be permanently deleted; accounts linked to orders, collections, settlements,
or audit records are protected and can be disabled instead. The current
administrator and the last active administrator cannot be deleted or disabled.

The merchant storefront shows illustrated cards for food, beverages, and
cleaning categories. Selecting a card filters the catalog to that category;
an administrator-provided category image is used when available.

### Production Deployment
```bash
# 1. Prepare server
# - Ubuntu 22.04 LTS
# - Docker installed
# - Domain pointing to server
# - SSL certificates (Let's Encrypt)

# 2. Configure environment
Copy-Item .env.example .env
# Set strong production values, including ADMIN_EMAIL and ADMIN_PASSWORD

# 3. Deploy
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d

# 5. Setup SSL (Let's Encrypt)
certbot --nginx -d merchant.aboelnaga.com -d admin.aboelnaga.com -d api.aboelnaga.com
```

The production override requires Docker Compose 2.24+ and removes the development port mappings so only Nginx is exposed.

## 📁 Project Structure

```
abo-elnaga-store/
├── backend/                    # C++ Drogon Backend
│   ├── src/
│   │   ├── controllers/        # API Controllers
│   │   ├── services/           # Business Logic
│   │   ├── models/             # ORM Models
│   │   ├── plugins/            # Drogon Plugins
│   │   ├── filters/            # HTTP Filters
│   │   └── utils/              # Utilities
│   ├── migrations/             # SQL Migrations
│   ├── CMakeLists.txt
│   ├── config.json
│   └── Dockerfile
├── frontend/
│   ├── merchant/               # Merchant Portal (Next.js)
│   │   ├── src/
│   │   │   ├── app/            # App Router Pages
│   │   │   ├── components/     # React Components
│   │   │   ├── hooks/          # Custom Hooks
│   │   │   ├── lib/            # API, Store, Utils
│   │   │   └── types/          # TypeScript Types
│   │   ├── Dockerfile
│   │   └── package.json
│   ├── admin/                  # Admin Dashboard (Next.js)
│   └── driver/                 # Driver Portal (Next.js)
│       ├── src/
│       │   ├── app/
│       │   ├── components/
│       │   └── lib/
│       └── Dockerfile
├── nginx/                      # Nginx Configuration
│   ├── nginx.conf
│   ├── conf.d/
│   └── ssl/
├── docker-compose.yml
├── .env.example
└── README.md
```

## 🔧 Configuration

### Backend (config.json)
The running Drogon backend reads its database, JWT and CORS settings from
environment variables; `config.json` is retained for legacy modules.

### Environment Variables
See `.env.example` for all required variables.

## 🧪 Testing

```bash
# Build the backend image
docker build -t abo-elnaga-backend:test backend

# Smoke checks after `docker compose up -d`
Invoke-RestMethod http://localhost:8080/health
Invoke-RestMethod http://localhost:8080/ready

# Frontend tests
Set-Location frontend/merchant
npm run build
Set-Location ..\admin
npm run build
Set-Location ..\driver
npm run build
```

## 📊 API Documentation

Implemented core endpoints:
- `POST /api/v1/auth/login` - Login
- `POST /api/v1/auth/register/merchant` - Merchant registration
- `GET /api/v1/regions` - Active delivery regions for sign-up
- `POST /api/v1/auth/change-password` - Change password
- `GET /api/v1/products` - List products
- `POST /api/v1/merchant/cart/calculate` - Server-side cart pricing
- `POST /api/v1/merchant/orders` - Create order
- `GET /api/v1/merchant/orders` - List merchant orders
- `GET /api/v1/admin/dashboard` - Admin stats
- `GET /api/v1/admin/users` - Searchable administrator, merchant, and driver accounts
- `POST /api/v1/admin/users/delete` - Permanently delete an account without linked history
- `PATCH /api/v1/admin/users/status` - Activate or deactivate an administrator account
- `GET /api/v1/admin/merchants` - Merchant list
- `PATCH /api/v1/admin/merchants/status` - Approve or change merchant status
- `GET /api/v1/admin/orders` - Order list
- `GET /api/v1/admin/drivers` - Driver list
- `POST /api/v1/admin/drivers` - Create a driver account
- `PATCH /api/v1/admin/drivers/status` - Activate or deactivate a driver
- `POST /api/v1/admin/orders/assign` - Assign an order to a driver
- `GET /api/v1/admin/categories` - Product categories
- `POST /api/v1/admin/categories` - Create a product category
- `GET /api/v1/admin/products` - Product list
- `POST /api/v1/admin/products` - Create a categorized product with unit, price, and stock
- `GET /api/v1/admin/inventory` - Inventory list
- `GET /api/v1/admin/settlements` - Settlement list
- `POST /api/v1/admin/settlements/review` - Approve or flag a driver settlement
- `GET /api/v1/admin/regions` - Delivery regions
- `POST /api/v1/admin/regions` - Create a delivery region
- `GET /api/v1/driver/dashboard` - Driver's operational summary
- `GET /api/v1/driver/orders` - Assigned delivery orders
- `POST /api/v1/driver/orders/start` - Start an assigned delivery
- `POST /api/v1/driver/orders/deliver` - Record delivery and collection amount
- `POST /api/v1/driver/settlements/close` - Submit end-of-day cash settlement
- `GET /api/v1/admin/reports/aging` - Credit aging report

## 🇪🇬 Egypt-Specific Features

- **E-Invoicing (ETA)**: Compliant with Egyptian Tax Authority
- **Payment Gateways**: Fawry, Paymob integration ready
- **SMS OTP**: Twilio/Unifonic for phone verification
- **Arabic RTL**: Full RTL support with Tajawal font
- **Currency**: EGP with proper formatting
- **Geofencing**: Egyptian governorates/cities
- **Tax**: 14% VAT configurable
- **Data Residency**: PostgreSQL on local/EU servers

## 🔒 Security

- JWT with short expiry + refresh tokens
- bcrypt password hashing (cost 12)
- Rate limiting (Redis-backed)
- CORS restricted to configured origins
- Helmet-style security headers (Nginx)
- Input validation on all endpoints
- SQL injection prevention (ORM)
- RBAC: Admin, Merchant, Driver roles

## 📈 Monitoring

- Health checks: `/health`, `/ready`
- Structured JSON logging
- Prometheus metrics endpoint (planned)
- Sentry error tracking (configure SENTRY_DSN)

## 🚀 Roadmap

### Phase 1 (Core) ✅
- [x] Backend API + Database
- [x] Merchant Portal (Web)
- [x] Admin Dashboard (Web)
- [x] Auth + RBAC
- [x] Docker deployment

### Phase 2 (Mobile & Advanced)
- [x] Driver Operations Portal (Web)
- [ ] Native Driver App (Flutter/React Native)
- [ ] Offline sync (SQLite + background sync)
- [ ] Google Maps route optimization
- [ ] Push notifications (Firebase)
- [ ] Barcode scanner (camera)

### Phase 3 (Integrations)
- [ ] Fawry/Paymob payment flow
- [ ] ETA E-Invoicing production
- [ ] SMS OTP (Unifonic/Twilio)
- [ ] Email notifications

### Phase 4 (Analytics)
- [ ] BI Dashboard (Metabase/Superset)
- [ ] Predictive stock alerts
- [ ] Customer churn prediction
- [ ] Sales forecasting

## 📝 License

Proprietary - Abo Elnaga Store. All rights reserved.

## 🤝 Support

For technical support: tech@aboelnaga.com
For business inquiries: business@aboelnaga.com

---

**Built with ❤️ for Egyptian wholesale distribution**