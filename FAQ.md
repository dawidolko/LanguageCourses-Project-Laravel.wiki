# FAQ

### Which Laravel version is it?

`composer.json` requires `laravel/framework ^12.0` and the lockfile resolves to 12.x. The README badge says Laravel 11.

### Can I fill the basket without an account?

No. The README says browsing the basket does not need an account, but every `/cart` route sits inside the `auth` middleware group in `routes/web.php`. Sign in first.

### Why does checkout reject my basket?

Each course needs a start date between today and six months ahead (`Enrollment::BOOKING_WINDOW_MONTHS = 6`). Checkout validates this on the server, so a date outside the window is refused even if the form sent it.

### What port does the app use?

`php artisan serve` uses 8000. The Docker stack uses 8001 for the app, 8081 for phpMyAdmin, 3308 for MySQL and 6380 for Redis, so it can run next to the RentalVOD stack.

### Course names appear in Polish.

A migration (`2026_12_05_000000_translate_course_languages_to_polish.php`) maps the English seed names (English, German, ...) to Polish labels. `APP_LOCALE` defaults to `pl`.

### Where do the course images come from?

Some are flags from Wikimedia Commons (see `CREDITS.md`). The Docker entrypoint also runs `.tools/docker/generate-images.php`, which draws placeholder images with GD; a failure there only prints a warning.

### The start script cannot find mysql.

`start.sh` and `start.bat` call the XAMPP MySQL client by absolute path as `root`. Without XAMPP, create the `languageCourses` database yourself. Note that the scripts run `migrate:fresh --seed`, which drops all tables.

### Is Stripe used?

`stripe/stripe-php` is in `composer.json`, but the app code does not call it. Checkout creates enrolments without payment.
