# Mine: Multi-vendor Web Store

![Laravel](https://img.shields.io/badge/Laravel-7-FF2D20?logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-7.2+-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?logo=vuedotjs&logoColor=white)

A multi-vendor marketplace built with **Laravel 7**. Users can buy products, open their own store and sell. Payments go through the **Midtrans** payment gateway, and administrators manage the catalogue from an admin panel.

> I built this in August–September 2021 while following a Laravel course, to learn a complete e-commerce flow: auth, roles, cart, checkout with a payment gateway, and dashboards.

## Features

**Shoppers**
- Browse products by category and view product details with an image gallery
- Cart, and checkout with a shipping address. Province → city are cascading dropdowns, loaded with Vue.js + axios from an internal API backed by Indonesian region data
- Online payment: checkout creates a **Midtrans Snap** transaction and redirects the buyer to the payment page

**Sellers** (user dashboard)
- Create and edit products and upload product photos
- View incoming transactions and update their status and tracking details
- Store settings and account details

**Admins** (`/admin`, protected by an `IsAdmin` middleware)
- CRUD for categories, users, products and product galleries
- Server-side tables with Yajra DataTables

## Tech stack

| Layer     | Tools                                                             |
| --------- | ----------------------------------------------------------------- |
| Backend   | Laravel 7, Eloquent ORM, Laravel UI auth                          |
| Database  | MySQL, Laravel migrations, `azishapidin/indoregion` seeders       |
| Frontend  | Blade templates, Bootstrap, Vue.js + axios (cart/checkout)        |
| Payments  | `midtrans/midtrans-php` (Snap)                                    |
| Admin     | `yajra/laravel-datatables-oracle`                                 |

## Getting started

Requires PHP 7.2+ (8.0 supported), Composer, Node.js and MySQL.

```bash
composer install
npm install && npm run dev
cp .env.example .env
php artisan key:generate
# set DB_* and MIDTRANS_SERVER_KEY / MIDTRANS_CLIENT_KEY (sandbox keys) in .env

php artisan migrate
php artisan db:seed --class=IndoRegionSeeder   # Indonesian provinces → villages
php artisan storage:link
php artisan serve
```

To get admin access, register a user and set `roles` to `ADMIN` for that row in the `users` table.

For local payments, use Midtrans **sandbox** keys and set `MIDTRANS_IS_PRODUCTION=false`.

## Project structure

```
app/
├── Http/Controllers/
│   ├── Admin/            admin CRUD (categories, users, products, galleries)
│   ├── API/              region lookup endpoints used by the checkout form
│   ├── Checkout…         Midtrans Snap checkout
│   └── Dashboard…        seller dashboard (products, transactions, settings)
├── Http/Middleware/IsAdmin.php
└── *.php                 Eloquent models: Product, Category, Cart, Transaction, …
routes/web.php            storefront, seller dashboard and /admin routes
```

## Known gaps / what I'd do next

- **Payment notifications**: the `/checkout/callback` route exists, but the handler is still empty, so transactions aren't marked paid automatically. Next step: verify the Midtrans signature and update `transaction_status`.
- Replace `$request->all()` mass updates with validated form requests
- Upgrade to a supported Laravel version, add feature tests and a Docker setup
