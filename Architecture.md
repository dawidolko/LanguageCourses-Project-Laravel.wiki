# Architecture

A server-rendered Laravel application: routes in `routes/web.php`, controllers, Eloquent models and Blade views. There is no SPA layer.

## Folder structure

```text
LanguageCourses-Project-Laravel/
├── app/
│   ├── Http/Controllers/   # Home, Courses, Cart, Users, Admin, Auth, Sitemap
│   ├── Http/Middleware/    # IsAdmin, ShareDataToViews
│   └── Models/             # Course, Lesson, Teacher, Enrollment, EnrollmentLesson, User, Role
├── database/
│   ├── migrations/
│   └── seeders/
├── resources/views/        # courses, user, admin, auth, layouts
├── image/                  # course images, avatars, logo
├── public/                 # entry point, fonts, a11y panel, built assets
├── tests/Feature/
└── .tools/docker/          # Dockerfile, compose, nginx, entrypoint, image generator
```

## Main modules

- **CoursesController** - catalogue and course page.
- **CartController** - basket kept in the session (`cart`), date selection, checkout. Checkout validates that every course has a start date inside the booking window, then creates one `Enrollment` per course and links it to lessons through `enrollment_lesson`.
- **UsersController** - profile, settings, avatar, name and password changes.
- **AdminController** - users, courses, lessons, teachers and enrolments.
- **SitemapController** - `sitemap.xml` and `robots.txt`.
- **IsAdmin** middleware guards every `/admin` route.

## Data model

```mermaid
erDiagram
    TEACHER ||--o{ COURSE : teaches
    COURSE ||--o{ LESSON : contains
    USER ||--o{ ENROLLMENT : has
    ENROLLMENT }o--o{ LESSON : "enrollment_lesson"
    USER }o--|| ROLE : has
```

## Checkout flow

```mermaid
flowchart LR
    A[Course page] -->|POST /cart/add| B[Session basket]
    B -->|choose date| B
    B -->|POST /cart/checkout| C[CartController::checkout]
    C -->|validate dates| D[(enrollments)]
    D --> E[(enrollment_lesson)]
    D --> F[Profile and admin enrolment list]
```
