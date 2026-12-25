# Language Courses

![Language Courses: a picture of the project above a band with its logo, its name and languagecourses.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/LanguageCourses-Project-Laravel/images/banner.jpg)

Language Courses is a course enrolment platform built with Laravel and Blade. Visitors browse the course offer and open a course to see its lessons and teacher. A signed-in user adds courses to a basket with a chosen start date; checkout turns the basket into enrolments stored against the user, each with a lesson date and a status.

An admin area behind an `IsAdmin` middleware manages courses, lessons, teachers, users and enrolments.

**Video demo:** [YouTube walkthrough](https://youtu.be/Rjnw00AN1Xw)

## Features

- Course catalogue and course page with lessons and teacher
- Session basket with a start date per course (today up to six months ahead)
- Checkout that creates an `Enrollment` per course (status `pending`, `approved` or `completed`) linked to lessons
- User profile with avatar upload, name change and password change
- Admin area: users, courses, lessons, teachers, enrolments (edit and delete)
- Generated `sitemap.xml` and `robots.txt`
- Docker setup in `.tools/docker`
- An accessibility panel on every page (text size, contrast, font, motion)

## Tech stack

| Part | Technology |
| --- | --- |
| Backend | PHP ^8.2, Laravel ^12.0 (lockfile: 12.x), Blade views |
| Frontend build | Vite 7, laravel-vite-plugin, axios |
| Database | MySQL (default connection in `.env.example`) |
| Tests | PHPUnit 11 |
| Local stack | Docker Compose (PHP-FPM + Nginx, MySQL 8, Redis, phpMyAdmin) |

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

## License

Application code: MIT, see [LICENSE](https://github.com/dawidolko/LanguageCourses-Project-Laravel/blob/main/LICENSE). Course flag images (Wikimedia Commons, public domain) and fonts are listed in [CREDITS.md](https://github.com/dawidolko/LanguageCourses-Project-Laravel/blob/main/CREDITS.md).
