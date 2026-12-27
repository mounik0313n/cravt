# Crav (cravt) – multi-restaurant food ordering platform

A Flask REST API plus a Vue 2 single-page app for ordering food from several restaurants, with separate
customer, restaurant-owner and admin portals. This copy adds Firebase sign-in and Render deployment config.

> **Related repository.** [`crav`](https://github.com/mounik0313n/crav) is a sibling copy of the same project
> (same starting upload, then developed separately with Google Identity Services sign-in instead of Firebase).
> The two have diverged; neither is a strict superset of the other.

## Why

A campus/food-court style ordering flow: customers order ahead for dine-in, takeaway or delivery,
pay online, and collect with an OTP; restaurants manage menus, time slots and an order queue;
an admin verifies restaurants and moderates the platform.

## Features that exist in the code

**Customers** (`frontend/pages/customer`, `backend/routes.py`)
- Email/password registration and login (Flask-Security token auth), plus Google sign-in through Firebase Auth
  (`/api/auth/firebase` verifies the Firebase ID token with `firebase-admin`).
- Browse featured and nearby restaurants (address geocoding through OpenStreetMap Nominatim), view menus and reviews.
- Cart, checkout with order type (dine-in with table number, takeaway, delivery address), optional scheduled time slot.
- Coupons, reward points, favourites, order history, order detail with a pickup OTP / QR payload.
- Online payment with Razorpay Checkout (order creation, signature verification, webhook). Without Razorpay keys
  in debug mode, a mock order is accepted so the flow can be tested locally.
- Reviews after an order.

**Restaurant owners** (`frontend/pages/restaurant`)
- Registration (admin must verify), dashboard, analytics, profile and fee settings.
- Menu and category management, Excel bulk upload of menu items, item availability toggle, image upload.
- Order queue with accept/reject, status updates, OTP verification at pickup, time-slot management, promotions/coupons.

**Admins** (`frontend/pages/admin`)
- Dashboard and reports, restaurant verify/block/unblock/delete, user block/unblock,
  order list and refunds, review moderation, coupon management, Excel exports (users, restaurants, orders).

**Platform**
- Flask-Caching (simple cache, or Redis when `REDIS_URL` is set), gzip via Flask-Compress, WhiteNoise static files.
- PWA manifest and service worker (installable on mobile; see `docs/PWA_SETUP.md`).
- Alembic migrations in `migrations/`, plus one-off `migrate_*.py` scripts.

## Stack

Python 3, Flask 3, Flask-Security-Too, Flask-RESTful, Flask-JWT-Extended, SQLAlchemy 2 / Flask-Migrate,
SQLite locally or PostgreSQL in production, Firebase Admin SDK, Razorpay SDK, openpyxl, Gunicorn.
Frontend: Vue 2.7, Vue Router 3, Vuex 3 and Bootstrap 4 from CDNs (no build step), Firebase JS SDK.

## Run locally

```bash
git clone https://github.com/mounik0313n/cravt.git
cd cravt
python -m venv venv
# Windows: venv\Scripts\activate    macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env        # fill in what you need; everything is optional for a local run
python app.py               # http://localhost:10000
```

To create the tables and seed roles plus three demo users (admin, owner, customer), open
`http://localhost:10000/api/admin/run-db-setup` once while running in debug mode; the demo passwords come from the
`DEFAULT_*_PASS` variables in `.env` (set your own). `python init_db.py` creates the tables and roles only.

Google sign-in needs a Firebase project: set `FIREBASE_FRONTEND_CONFIG_JSON` and a service account
(`FIREBASE_SERVICE_ACCOUNT_JSON` or `FIREBASE_SERVICE_ACCOUNT_FILE`). Razorpay test mode needs
`RAZORPAY_KEY_ID` / `RAZORPAY_KEY_SECRET` from your own Razorpay dashboard.

Deployment notes for Render and Firebase Hosting are in `docs/DEPLOYMENT_GUIDE.md`, `render.yaml` and `firebase.json`.
The `/api/admin/run-db-setup` seeding endpoint only works in debug mode or with `ALLOW_DB_SETUP=1`; unset it after use.

## Project structure

```
app.py                     app factory, health check, SPA catch-all
backend/config.py          configuration (all secrets from environment variables)
backend/models.py          SQLAlchemy models: users/roles, restaurants, menu, orders, coupons, reviews, rewards, time slots
backend/routes.py          almost all REST endpoints (about 70 routes in one file)
backend/resources.py       Flask-RESTful resources
backend/firebase_admin_init.py
frontend/                  Vue 2 SPA: pages/{customer,restaurant,admin}, components, utils (router, store, apiService)
migrations/                Alembic migrations
docs/                      deployment and PWA notes
```

## Status and limitations

- Student team project; it has not been load-tested or security-audited, and there are no automated tests.
- `backend/routes.py` is a single 2,500-line file and would benefit from blueprints and a service layer.
- CORS defaults to `*` unless `FRONTEND_ORIGIN` is set; CSRF protection is disabled for the token API.
- Delivery is only an order type with an address; there is no rider assignment or live tracking.
- Earlier commits contained a `.env` file, a SQLite database with user records and a hard-coded Razorpay test key.
  These have been removed from the working tree, but they remain in git history, so any such keys must be rotated.

## Contributors

Initial upload by [bujji577001](https://github.com/bujji577001); most later work by
[mounik0313n](https://github.com/mounik0313n).
