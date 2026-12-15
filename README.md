# Aumana Commerce Admin

A Laravel administration panel and API for product options, shopping carts, checkout and order management.

**Stack** · Laravel 9 · PHP 8.0.2+

## Follow the code

- [`routes/api.php`](routes/api.php) defines the API entry points.
- [`app/Http/Controllers/Api/CartController.php`](app/Http/Controllers/Api/CartController.php) manages cart requests.
- [`app/Http/Controllers/Api/CheckoutController.php`](app/Http/Controllers/Api/CheckoutController.php) handles checkout.
- [`app/Http/Controllers/Admin/OrderController.php`](app/Http/Controllers/Admin/OrderController.php) provides the administrative view of orders.

## Local walkthrough

Use a fresh database and fictional customer details. Trace a sample order from cart to checkout, then review the corresponding administrative route. Use migrations for setup and avoid importing historical data.

## Development setup

Use a compatible PHP runtime with Composer and a disposable database. Review the project scripts before installing dependencies. Copy the example environment file only on a fresh checkout.

```sh
composer install
cp .env.example .env
php artisan key:generate
```

Point the local environment at the empty database. Use synthetic records and keep external services disconnected.

```sh
php artisan migrate
php artisan route:list
php artisan serve
```

Run `php artisan test` with a separate test database. Keep local credentials and database exports outside version control.
