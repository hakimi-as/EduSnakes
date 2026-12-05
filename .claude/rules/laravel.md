---
paths:
  - "**/*.php"
  - "**/*.blade.php"
  - "composer.json"
  - "database/**/*"
  - "routes/**/*"
---

# Laravel (PHP 8.x, Livewire, Blade, Tailwind, Pest)

Check `composer.json` for the installed Laravel and Livewire versions before using version-specific APIs.

## Structure
- Thin controllers and Livewire components; business logic in models, actions or services.
- Validate with Form Requests (or Livewire `#[Validate]`), never inline in controllers.
- Eloquent relationships and query scopes over raw SQL. Eager load (`with()`) to avoid N+1.
- Authorization via policies or gates plus middleware. Admin routes sit behind admin middleware; hiding a menu item is not authorization.

## Data
- Schema changes are migrations, plus a seeder or factory for realistic data. Never edit the database by hand.
- Set `$fillable` (or guard deliberately) and `$casts`. Add foreign keys and indexes for columns used in lookups.
- Money is stored as integer minor units or `decimal`, never float.

## Safety
- Output with `{{ }}`. `{!! !!}` only for content you generated and sanitised.
- Every form has `@csrf`. File uploads validate mime type and size; production needs `php artisan storage:link`.
- Secrets live in `.env` and are read via `config()`, not `env()` outside config files.

## Tests
New behaviour ships with Pest feature tests (routes, auth, authorization, happy path and failure path). Run them before reporting done.

```bash
composer install && npm install
cp .env.example .env && php artisan key:generate
php artisan migrate --seed
php artisan serve              # and: npm run dev
php artisan test
```
