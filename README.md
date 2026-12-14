# Job & Application Tracker Portal

## Project Overview

A full-stack web application for tracking job opportunities and applications, developed as part of my Full-Stack Web Developer Internship.

## Technology Stack

- PHP: 8.3.37
- Laravel: 13.46.0
- Laravel Breeze: 2.4.3
- Vue 3
- Inertia.js
- Tailwind CSS
- MySQL: 8.4.3
- Node.js: 22.23.5
- NPM: 10.9.9
- Composer: 2.10.1
- Git: 2.51.2
- Local Environment: Laragon

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/TalalKhan445/placement-job-portal.git
cd placement-job-portal
git checkout develop
```

### 2. Install dependencies

```bash
composer install
npm install
```

### 3. Configure environment

On Windows:

```cmd
copy .env.example .env
```

On Mac/Linux:

```bash
cp .env.example .env
```

Generate the application key:

```bash
php artisan key:generate
```

### 4. Configure MySQL database

Start MySQL and create a database named:

```sql
CREATE DATABASE placement_job_portal;
```

Update the database settings in the .env file:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=placement_job_portal
DB_USERNAME=root
DB_PASSWORD=
```

Use your own local database credentials if different.

Run database migrations:

```bash
php artisan migrate
```

### 5. Build frontend assets

```bash
npm run build
```

### 6. Start the application

```bash
php artisan serve
```

Open http://127.0.0.1:8000 in your browser.

## Git Branching Strategy

- main: Main project branch
- develop: Development branch
- feat/w1-project-bootstrap: Week 1 bootstrap feature branch

## Setup Verification

- Composer dependencies installed successfully.
- NPM dependencies installed successfully.
- Frontend build completed successfully.
- MySQL connection and migrations verified.
- User registration and dashboard tested successfully.

## Setup Issues Resolved

- Configured PHP, Composer, Node.js and MySQL using Laragon.
- Resolved missing PATH configuration.
- Resolved PowerShell NPM execution restriction using Command Prompt.
- Resolved GitHub authentication permission error.

## Security

- The .env file is excluded from version control.
- vendor and node_modules directories are excluded.
- Only fake or sample data is used for testing.
- No real passwords or private credentials are committed.

## Project Status

Week 1 - Project Bootstrap and Local Environment Setup.

## Author

Talal Khan
