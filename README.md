<p align="center">
  <img src="assets/rakhtbhent-logo.png" alt="Rakht Bhent Logo" width="220" />
</p>

# Rakht Bhent — Blood Bank & Donor Management System

A PHP & MySQL web application for connecting blood donors with people in need, managing blood groups, donor registrations, search queries, and admin operations.

<p align="center">
  <img src="assets/donation-banner.jpg" alt="Blood Donation Banner" width="760" />
</p>

## Features

### User Portal (`bbdms/`)
- **Home (`index.php`)** — Carousel banner, blood group info, and featured donors
- **Become a Donor (`become-donar.php`)** — Register donor details and blood group
- **Search Blood (`search-donor.php`)** — Search available donors by blood group and location
- **Dynamic Pages (`page.php`)** — *About Us* and *Why Become a Donor* content managed from the database
- **Contact (`contact.php`)** — Submit inquiries to administrators

### Admin Panel (`bbdms/admin/`)
- Secure login (`index.php`) and password management (`change-password.php`)
- Dashboard overview (`dashboard.php`)
- Add, list, and manage blood groups (`add-bloodgroup.php`, `manage-bloodgroup.php`)
- Add, view, and export donor records (`add-donor.php`, `donor-list.php`, `download-records.php`)
- Manage contact queries, contact info, and static pages (`manage-conactusquery.php`, `update-contactinfo.php`, `manage-pages.php`)

## Project Structure

```text
rakhtbhent/
├── assets/                  # Custom Rakht Bhent logos & banner graphics
├── bbdms/                   # Main PHP web application
│   ├── admin/               # Admin dashboard & management pages
│   ├── includes/            # DB config (PDO), header, footer, slider
│   ├── css/ js/ vendor/     # Bootstrap, jQuery, Tether & custom styles
│   └── images/              # Carousel & donor card images
└── sqlfile/
    └── bbdms.sql            # MariaDB / MySQL schema & sample seed data
```

## Local Setup (XAMPP / WAMP / LAMP)

> **Environment note:** Originally built for **PHP 7.4** and **MariaDB 10.4 / MySQL**.

1. **Copy the project** into your web server root (e.g., `htdocs/rakhtbhent/` on XAMPP).
2. **Create a database** named `bbdms` in phpMyAdmin or MySQL.
3. **Import** [`sqlfile/bbdms.sql`](./sqlfile/bbdms.sql) into the `bbdms` database.
4. **Verify database credentials** in both:
   - `bbdms/includes/config.php`
   - `bbdms/admin/includes/config.php`
   *(Defaults: `DB_HOST=localhost`, `DB_USER=root`, `DB_PASS=''`, `DB_NAME=bbdms`)*
5. **Start Apache and MySQL**, then open:
   - Public site: `http://localhost/rakhtbhent/bbdms/`
   - Admin panel: `http://localhost/rakhtbhent/bbdms/admin/`

> **Security note:** This repository preserves an academic/college PHP project built on a classic BloodBank & Donor Management System (`bbdms`) template. Before deploying anywhere publicly, change the default admin credentials, replace `md5` password hashing with `password_hash()`, tighten PDO/error handling, and use environment variables for database credentials.

## Verification Note

A static integrity check was run across all **25 PHP files** confirming balanced `<?php ... ?>` tags and valid `include()` / image paths. Live execution and `php -l` syntax linting require a PHP runtime (not installed on the machine where this repo was prepared).
