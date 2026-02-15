# LanguageCourses Project Laravel

[![Build](https://img.shields.io/github/actions/workflow/status/dawidolko/LanguageCourses-Project-Laravel/Build.yml?label=build&logo=github)](https://github.com/dawidolko/LanguageCourses-Project-Laravel/actions)
[![License](https://img.shields.io/github/license/dawidolko/LanguageCourses-Project-Laravel)](https://github.com/dawidolko/LanguageCourses-Project-Laravel/blob/main/LICENSE)
[![Stars](https://img.shields.io/github/stars/dawidolko/LanguageCourses-Project-Laravel?style=social)](https://github.com/dawidolko/LanguageCourses-Project-Laravel/stargazers)

## Overview

A comprehensive language learning platform built with Laravel framework, featuring course management, student enrollment, progress tracking, and interactive learning materials. This full-stack application provides a complete e-learning solution for language schools and individual tutors.

### Key Features

- 📚 **Course Management** - Create and manage language courses
- 👨‍🎓 **Student Enrollment** - Registration and course booking system
- 📊 **Progress Tracking** - Monitor student learning progress
- 🎯 **Interactive Lessons** - Engaging learning materials
- 👥 **User Roles** - Admin, teacher, and student permissions
- 💳 **Payment Integration** - Secure course payment processing
- 📱 **Responsive Design** - Optimized for all devices
- 🔐 **Authentication** - Secure login and user management

## Technology Stack

- **Laravel** - PHP framework
- **MySQL** - Database management
- **Blade** - Templating engine
- **JavaScript** - Frontend interactivity
- **CSS3** - Styling and layout
- **Bootstrap** - UI components

## Project Structure

```
LanguageCourses-Project-Laravel/
├── app/
│   ├── Http/
│   ├── Models/
│   └── Services/
├── resources/
│   ├── views/
│   ├── js/
│   └── css/
├── database/
├── routes/
└── README.md
```

## Quick Start

```bash
# Clone repository
git clone https://github.com/dawidolko/LanguageCourses-Project-Laravel.git

# Navigate to project
cd LanguageCourses-Project-Laravel

# Install dependencies
composer install

# Copy environment file
cp .env.example .env

# Generate application key
php artisan key:generate

# Run migrations
php artisan migrate

# Start development server
php artisan serve
```

## Author

**Dawid Olko**
- GitHub: https://github.com/dawidolko

## License

This project is licensed under the MIT License - see the LICENSE file for details.