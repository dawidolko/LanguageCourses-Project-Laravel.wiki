# Deployment

There is no CI workflow or hosting config in the repository. The project runs locally; it is shown in a [video demo on YouTube](https://youtu.be/Rjnw00AN1Xw).

## Local Docker stack

[`.tools/docker/docker-compose.yml`](https://github.com/dawidolko/LanguageCourses-Project-Laravel/blob/main/.tools/docker/docker-compose.yml) starts:

| Service | Image | Host port |
| --- | --- | --- |
| `app` | built from `.tools/docker/Dockerfile` (PHP-FPM, Nginx, Supervisor) | 8001 |
| `db` | mysql:8.0 | 3308 |
| `redis` | redis:7-alpine | 6380 |
| `phpmyadmin` | phpmyadmin/phpmyadmin | 8081 |

[`entrypoint.sh`](https://github.com/dawidolko/LanguageCourses-Project-Laravel/blob/main/.tools/docker/entrypoint.sh) copies `.tools/docker/.env.docker` to `.env` if missing, installs Composer and npm dependencies, builds assets, generates course images with `generate-images.php` (GD), generates the app key, waits for MySQL, migrates, links storage and seeds when the database is empty. [`manage.sh`](https://github.com/dawidolko/LanguageCourses-Project-Laravel/blob/main/.tools/docker/manage.sh) wraps start, stop, logs, shell, seed and reset commands; see the [Docker README](https://github.com/dawidolko/LanguageCourses-Project-Laravel/blob/main/.tools/docker/README.md).

## Environment variables

From [`.env.example`](https://github.com/dawidolko/LanguageCourses-Project-Laravel/blob/main/.env.example) (standard Laravel set):

| Name | Purpose |
| --- | --- |
| `APP_NAME`, `APP_ENV`, `APP_KEY`, `APP_DEBUG`, `APP_URL`, `APP_TIMEZONE` | Application basics |
| `APP_LOCALE`, `APP_FALLBACK_LOCALE`, `APP_FAKER_LOCALE` | Language (default `pl`) |
| `APP_MAINTENANCE_DRIVER`, `APP_MAINTENANCE_STORE` | Maintenance mode |
| `BCRYPT_ROUNDS` | Password hashing cost |
| `LOG_CHANNEL`, `LOG_STACK`, `LOG_DEPRECATIONS_CHANNEL`, `LOG_LEVEL` | Logging |
| `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` | MySQL connection |
| `SESSION_DRIVER`, `SESSION_LIFETIME`, `SESSION_ENCRYPT`, `SESSION_PATH`, `SESSION_DOMAIN` | Sessions (default `database`, which also holds the basket) |
| `CACHE_STORE`, `CACHE_PREFIX` | Cache (default `database`) |
| `BROADCAST_CONNECTION`, `FILESYSTEM_DISK`, `QUEUE_CONNECTION` | Laravel drivers |
| `MEMCACHED_HOST`, `REDIS_CLIENT`, `REDIS_HOST`, `REDIS_PASSWORD`, `REDIS_PORT` | Optional cache backends |
| `MAIL_MAILER`, `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_ENCRYPTION`, `MAIL_FROM_ADDRESS`, `MAIL_FROM_NAME` | Mail |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_DEFAULT_REGION`, `AWS_BUCKET`, `AWS_USE_PATH_STYLE_ENDPOINT` | Optional S3 storage |
| `VITE_APP_NAME` | App name exposed to Vite |
