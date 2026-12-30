# Shop Online Official

A complete e-commerce online shop built with **Laravel 12 · PHP 8.2+ · PostgreSQL**, with a modern, professional storefront and a full admin dashboard.

## Features

**Storefront**
- Home page with hero, category tiles, featured products and new arrivals
- Shop page with category filter, search and sorting, pagination
- Product pages with stock status, discount badges and related products
- Session cart (live prices & stock from the database), free-shipping progress bar
- Checkout for guests and customers, **cash on delivery**, transactional stock locking
- Customer registration / login / logout, "My orders" history and order detail
- Responsive, no build step needed (plain CSS, Inter font)

**Admin dashboard** (`/admin`, admin users only)
- Dashboard: revenue, orders, pending, customers, 7-day sales chart, stock alerts, recent orders
- Products: create / edit / delete, image upload (or external URL), SKU, discounts, featured flag, search
- Categories: create / edit / delete (protected while they contain products)
- Orders: search & status filter, detail view, order + payment status updates (cancelling restocks items)
- Customers: list with order counts and total spent

**Security basics included**: CSRF on all forms, hashed passwords, login/register/checkout rate limiting, admin middleware, mass-assignment protection (`is_admin` can't be set from forms), private order confirmation pages, server-side price & stock validation.

## Requirements
- PHP **8.2+** with extensions: `pdo_pgsql`, `mbstring`, `xml`, `ctype`, `fileinfo`, `openssl`, `tokenizer` (+ `pdo_sqlite` only for running tests)
- Composer 2
- PostgreSQL **14+** (or Docker, see below)

## Setup

```bash
# 1. Install PHP dependencies
composer install

# 2. Create your environment file and app key
cp .env.example .env          # Windows: copy .env.example .env
php artisan key:generate

# 3. Start PostgreSQL and create the database (choose ONE)
#    a) Docker (uses docker-compose.yml, matches .env.example):
docker compose up -d
#    b) Existing PostgreSQL:
#       psql -U postgres -c "CREATE DATABASE shop_online_official;"
#       then set DB_USERNAME / DB_PASSWORD in .env

# 4. Create tables and sample data, link public storage for image uploads
php artisan migrate --seed
php artisan storage:link

# 5. Run the site
php artisan serve
```

Open **http://127.0.0.1:8000**

> Shortcut for steps 2 + 4: `composer run setup` (after PostgreSQL is running and `.env` DB values are correct).

### Demo accounts (seeded)
| Role | Email | Password |
|------|-------|----------|
| Admin | `admin@shoponline.test` | `ChangeMe123!` |
| Customer | `customer@shoponline.test` | `Customer123!` |

Admin login redirects to **/admin**. The admin credentials come from `SEED_ADMIN_EMAIL` / `SEED_ADMIN_PASSWORD` in `.env`. **Change them before any real deployment.**

### Creating another admin
```bash
php artisan tinker
>>> $u = App\Models\User::where('email','someone@example.com')->first(); $u->is_admin = true; $u->save();
```

## Configuration
Shop settings live in `config/shop.php` and can be overridden in `.env`:

| Setting | Env var | Default |
|---------|---------|---------|
| Currency symbol | `SHOP_CURRENCY_SYMBOL` | `$` |
| Flat shipping fee | `SHOP_SHIPPING_FLAT` | `5.00` |
| Free shipping from | `SHOP_FREE_SHIPPING_OVER` | `50.00` |
| Support email | `SHOP_SUPPORT_EMAIL` | `support@shoponline.test` |

## Project structure
```
app/
  Http/Controllers/
    StorefrontController.php   home, shop listing, product, category
    CartController.php         add / update / remove
    CheckoutController.php     checkout + order creation (DB transaction, row locks)
    AuthController.php         login / register / logout
    AccountController.php      customer order history
    Admin/                     Dashboard, Product, Category, Order, Customer controllers
  Http/Middleware/EnsureAdmin.php
  Models/                      User, Category, Product, Order, OrderItem
  Services/Cart.php            session cart service
  helpers.php                  money(), like_operator()
bootstrap/app.php              routing + `admin` middleware alias
config/                        app, database (pgsql default), shop, ...
database/
  migrations/                  users, categories, products, orders (+ order_items)
  seeders/DatabaseSeeder.php   admin, demo customer, 4 categories, 12 products, 7 demo orders
public/css/shop.css            storefront + admin theme
resources/views/
  layouts/                     store.blade.php, admin.blade.php
  store/ auth/ account/        customer-facing pages
  admin/                       dashboard, products, categories, orders, customers
routes/web.php                 all routes
tests/Feature/                 storefront, cart/checkout, auth, admin tests
```

## Database schema (PostgreSQL)
- **users** – id, name, email (unique), password, `is_admin`, timestamps
- **categories** – id, name, slug (unique), description, is_active
- **products** – id, category_id → categories, name, slug (unique), sku (unique), description, price, compare_at_price, stock_quantity, image_path, image_url, is_featured, is_active
- **orders** – id, user_id → users (nullable, guest checkout allowed), order_number (unique), customer_name/email/phone, address, notes, subtotal, shipping_fee, total, status, payment_status, payment_method
- **order_items** – id, order_id → orders, product_id → products (nullable), product_name, unit_price, quantity, line_total (name & price are snapshotted so history survives product edits/deletes)

Order statuses: `pending → processing → shipped → completed`, or `cancelled`. Payment: `unpaid`, `paid`, `refunded`.

## Main routes
| URL | Purpose |
|-----|---------|
| `/`, `/shop`, `/categories/{slug}`, `/products/{slug}` | Storefront |
| `/cart`, `/checkout` | Cart & checkout |
| `/login`, `/register`, `/account/orders` | Customer accounts |
| `/admin`, `/admin/products`, `/admin/categories`, `/admin/orders`, `/admin/customers` | Admin dashboard |

## Tests
```bash
composer test        # uses in-memory SQLite, does not touch your PostgreSQL data
```

## Troubleshooting
- **`could not find driver`** – enable `pdo_pgsql` in `php.ini` (`extension=pdo_pgsql`, `extension=pgsql`).
- **Connection refused / auth failed** – check `DB_*` in `.env`; run `php artisan config:clear`.
- **Uploaded images not showing** – run `php artisan storage:link`, and make sure `APP_URL` matches the URL you browse.
- **419 Page Expired** – clear cookies, run `php artisan key:generate` if `APP_KEY` is empty.
- **Permission errors on Linux** – `chmod -R ug+rw storage bootstrap/cache`.

## Before going live
This is a solid starter, not a finished payment-enabled product. Before launch add:
- Online payments through a provider's **hosted checkout** (Stripe Checkout, PayPal…); never handle raw card numbers
- Email: order confirmations, password reset, email verification
- Tax rules, shipping zones/carriers, refund workflow, inventory history
- Production settings: `APP_ENV=production`, `APP_DEBUG=false`, HTTPS, strong admin password, regular DB backups, `php artisan config:cache route:cache view:cache`
- Point your web server's document root at `public/`
