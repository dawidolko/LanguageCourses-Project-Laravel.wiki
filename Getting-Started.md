# Getting Started

## With Docker

```bash
git clone https://github.com/dawidolko/LanguageCourses-Project-Laravel.git
cd LanguageCourses-Project-Laravel/.tools/docker
docker compose up -d --build
```

The app is served on http://localhost:8001. The container installs dependencies, builds assets, generates the key, runs migrations and seeds on first boot. Details in [[Deployment]].

## Without Docker

Prerequisites: PHP 8.2 or newer with Composer (`"php": "^8.2"`), Node.js 18 and MySQL 8 (Node and MySQL versions from the README).

```bash
git clone https://github.com/dawidolko/LanguageCourses-Project-Laravel.git
cd LanguageCourses-Project-Laravel

composer install
npm install
npm run build

cp .env.example .env
php artisan key:generate
```

`.env.example` expects a MySQL database named `languageCourses` on `127.0.0.1:3306`. Create it, adjust the `DB_*` values, then:

```bash
php artisan storage:link
php artisan migrate --seed
php artisan serve        # http://127.0.0.1:8000
```

## Start scripts (XAMPP)

[`start.sh`](https://github.com/dawidolko/LanguageCourses-Project-Laravel/blob/main/start.sh) and [`start.bat`](https://github.com/dawidolko/LanguageCourses-Project-Laravel/blob/main/start.bat) create the `languageCourses` database with the XAMPP MySQL client, copy `.env.example` to `.env`, run `composer install`, `key:generate`, `storage:link`, `migrate:fresh --seed`, install and run `ide-helper:generate`, then start `php artisan serve` and open VS Code.

## Frontend

| Command | Script |
| --- | --- |
| `npm run dev` | `vite` |
| `npm run build` | `vite build` |

## Tests

```bash
php artisan test
```

Feature tests are in `tests/Feature` (`BugFixesTest`, `SeoTest`).

## Seeded data

`php artisan migrate --seed` fills roles, teachers, courses, lessons, users and enrolments. The demo accounts are in [`database/seeders/UsersSeeder.php`](https://github.com/dawidolko/LanguageCourses-Project-Laravel/blob/main/database/seeders/UsersSeeder.php).
