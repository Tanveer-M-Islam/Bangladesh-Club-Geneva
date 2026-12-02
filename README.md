# Bangladesh Club Geneva

A community-focused, database-backed website for Bangladesh Club Geneva. The application provides a public-facing platform for club information, events, announcements, membership requests, and donation submissions, alongside an administrative dashboard for managing content and submissions.

**Repository:** https://github.com/Tanveer-M-Islam/Bangladesh-Club-Geneva

## Overview

The project brings common club activities into one web application. Visitors can learn about the organization, browse event photos and news, submit membership applications, contact the club, and provide donation details. Administrators can maintain site content and review submitted information through a Filament-powered panel.

This is a **full-stack Laravel project**. It does not currently claim an integrated AI feature.

## Features

### Public website
- **Home page:** configurable introductory content, hero slider, featured photo albums, and latest notice.
- **About the club:** organization information, committee/member listings, speeches, and membership policy.
- **Gallery:** event albums, album detail pages, and paginated browsing.
- **News and notices:** club updates with month/year filtering for news and paginated notices.
- **Membership application:** application form with field validation, member photo, and payment-proof upload.
- **Donation submission:** donation details form with amount validation and payment-proof upload.
- **Contact form:** validated visitor messages saved for administrative review.

### Administration
- Filament administration panel for managing website information and submitted records.
- Resources for membership applications, donations, contact messages, notices, albums, and website settings.
- Database-backed models, Laravel migrations, server-side validation, and file storage.

> **Payment note:** Donation and membership forms accept payment **proof uploads**. The repository does not implement an online payment gateway or automatic payment verification.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Backend | PHP 8.2+, Laravel 12 |
| Frontend | Laravel Blade, HTML, CSS, JavaScript, Tailwind CSS, Alpine.js |
| Administration | Filament 5 |
| Database | Eloquent ORM and Laravel migrations; SQLite in the example configuration |
| Assets and tooling | Vite, npm, Composer |
| Additional UI | GSAP animations |

## Project structure

```text
app/
  Http/Controllers/     # Public form and content controllers
  Models/               # Eloquent models
  Filament/Resources/    # Administrative CRUD resources
database/
  migrations/           # Database schema
  seeders/              # Seed data
resources/views/        # Blade pages and layouts
routes/web.php          # Public website routes
public/                 # Public assets
tests/                  # Laravel tests
```

## Getting started

### Prerequisites

- PHP **8.2 or newer** with the extensions required by Laravel
- Composer
- Node.js and npm
- SQLite (default configuration), or another database supported by Laravel

### 1. Clone and install dependencies

```bash
git clone https://github.com/Tanveer-M-Islam/Bangladesh-Club-Geneva.git
cd Bangladesh-Club-Geneva
composer install
npm install
```

### 2. Configure the environment

Copy `.env.example` to `.env` and generate an application key:

```bash
cp .env.example .env
php artisan key:generate
```

On Windows PowerShell, use `Copy-Item .env.example .env` instead of `cp` if preferred.

The example environment uses SQLite (`DB_CONNECTION=sqlite`). Create an empty `database/database.sqlite` file if one does not already exist. For MySQL or another supported database, update the `DB_*` settings in `.env` accordingly.

### 3. Initialize the database and storage

```bash
php artisan migrate
php artisan storage:link
```

The storage link is needed to display publicly stored uploads (such as application photos and proof images).

### 4. Run the application

Run these commands in **separate terminals**:

```bash
php artisan serve
```

```bash
npm run dev
```

Open **http://127.0.0.1:8000**.

For a production build of frontend assets, use `npm run build`.

### 5. Administrative access

The Filament panel is configured at:

**http://127.0.0.1:8000/filament**

Create an administrator account locally using the Filament CLI:

```bash
php artisan make:filament-user
```

Sign in with the account you created. Do not commit your `.env` file or real credentials to Git.

## Application flow

1. A visitor navigates the website and browses club information, notices, news, and albums.
2. A visitor may submit a membership form, donation details, or a contact message.
3. Laravel validates the submitted fields, stores the associated records, and saves permitted uploads.
4. Authorized staff can manage relevant data and website content through the Filament panel.

## Main routes

| Path | Purpose |
| --- | --- |
| `/` | Home |
| `/about-us` | About the organization |
| `/gallery` | Event albums |
| `/news` | News and archive filters |
| `/notice` | Notices |
| `/be-a-member` | Membership application |
| `/donation` | Donation information and submission |
| `/contact` | Contact form |
| `/filament` | Administrative panel |

## Testing

The repository includes a Laravel test directory. Run the available tests with:

```bash
php artisan test
```

A passing test result is **not** claimed here; run the suite in your environment to check the current implementation.

## Project focus

This project demonstrates end-to-end web development: server-rendered interfaces, backend routing, form handling and validation, data persistence, file uploads, content management, and an administrative workflow.

## License

This repository includes the Laravel framework's default licensing information. Check applicable licensing and ownership requirements before redistributing project-specific content or media.
