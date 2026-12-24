# Local development

Use PHP and Composer with the requirements declared in [composer.json](composer.json), including the database driver and the GD, Fileinfo, XML, and ZIP extensions. The Vite toolchain requires Node.js 20.19+ on the Node 20 line, or 22.12+.

From the repository root, install dependencies and create a local application key.

```sh
composer install
npm ci
cp .env.example .env
php artisan key:generate
```

Create an empty `database/database.sqlite` for the default SQLite connection. For a local MySQL or MariaDB instance, set the database connection fields in your local `.env` and omit the SQLite file. When serving over plain HTTP on your machine, set `SESSION_SECURE_COOKIE=false` in your local `.env`.

```sh
php artisan migrate
php artisan storage:link
npm run build
php artisan serve
```

For live asset updates, run `npm run dev` in a separate terminal. The [environment example](.env.example) lists the local configuration fields. Keep credentials in your local environment.

## Checks

The [PHPUnit configuration](phpunit.xml) uses an in-memory SQLite database. The higher PHP memory limit allows the suite to exercise Filament’s booking export views.

```sh
php -d memory_limit=512M vendor/bin/phpunit
vendor/bin/pint --test
npm run build
```
