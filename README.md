# IrisHR — Human Resource Management System

A web-based HR management system with built-in cybersecurity enhancements — built with PHP, MySQL, HTML, CSS, and JavaScript, and running on a local XAMPP server.

Built as a CST14 final project by Bai Fatima Andong, Christian James Cahilig, and Karylle Mish Gellica, University of Mindanao.

---

## What This Does

IrisHR gives organizations a centralized platform to manage employee records, track attendance, process payroll, handle recruitment, and review leave requests — all from one dashboard.

The project didn't just build an HR system from scratch. It started with an existing system, ran a full security analysis on it, identified its vulnerabilities, and then implemented practical cybersecurity fixes — things like secure login mechanisms, session management, input validation, and role-based access control — without breaking any of the core HR functionality.

---

## Security Vulnerabilities Addressed

| Vulnerability | Risk Level | Fix Implemented |
|---|---|---|
| No login attempt limit (brute-force) | High | Rate limiting + account lockout after 5 attempts |
| SQL Injection via unsanitized inputs | High | Prepared statements throughout |
| Cross-Site Scripting (XSS) | High | Input sanitization via `htmlspecialchars()` |
| Session hijacking | High | Session regeneration + IP verification + timeout |
| Weak password policy | High | Enforced complexity requirements |
| No activity logging | High | Audit log system with CSV export |
| Insufficient access control | High | Role-Based Access Control (RBAC) |
| Insecure file uploads | Medium | File type and size validation |

All identified threats were rated High risk due to the sensitivity of HR data — employee records, payroll details, and personally identifiable information.

---

## Features

### HR Management
- Employee record management (add, update, archive)
- Recruitment and applicant tracking
- Attendance monitoring and clock-in/out logging
- Payroll processing and payslip generation
- Leave request submission and approval workflow

### Security
- Password hashing for stored credentials
- Login rate limiting (5 attempts within 15 minutes, then auto-lockout)
- Automatic account unlock after 15 minutes
- Session timeout after 15 minutes of inactivity
- IP address verification to detect session hijacking
- Role-based dashboards — Administrators and Employees see only what they're allowed to
- Audit logs that track every create, update, and delete action with timestamps and IP addresses

---

## User Roles

The system has two roles with clearly separated access:

**Administrator** — Full system access. Manages employee records, payroll, recruitment, system settings, and can view the audit log.

**Employee (User)** — Self-service access only. Can view their own profile, attendance history, payslips, and submit leave or other requests. Cannot access other employees' data or any admin controls.

---

## The Dataset / Stack

This is a web application, not a data science project, so there's no training dataset involved. The system is built entirely on:

- **PHP** — server-side logic, authentication, session handling, and database interaction
- **MySQL** — stores employee records, payroll data, attendance logs, audit entries, and user credentials
- **HTML / CSS / JavaScript** — front-end interface and client-side validation
- **XAMPP** — local development environment (Apache + MySQL bundled together)

---

## Installing and Running Locally

This project runs locally using XAMPP. Follow the steps below — no prior experience needed.

### What You'll Need First

- **XAMPP** — Download from [apachefriends.org](https://www.apachefriends.org). It's free and bundles everything you need (Apache, MySQL, PHP).
- **Git** *(optional)* — Download from [git-scm.com](https://git-scm.com/downloads) if you want to clone instead of downloading a ZIP.

---

### Step 1 — Get the Project Files

**Option A — Download as ZIP (easiest):**
Click the green **Code** button at the top of this page → **Download ZIP** → extract the folder somewhere you can find it.

**Option B — Clone with Git:**
```
git clone https://github.com/christianj-cc/Iris-HR.git
```

---

### Step 2 — Start XAMPP

Open the XAMPP Control Panel and click **Start** next to both **Apache** and **MySQL**. Both status indicators should turn green. If something doesn't start, make sure no other program is using ports 80 or 3306.

---

### Step 3 — Move the Project into XAMPP

Copy the `Iris-HR` folder into XAMPP's web root:

- **Windows:** `C:\xampp\htdocs\`
- **Mac:** `/Applications/XAMPP/htdocs/`

Your final path should look like `C:\xampp\htdocs\Iris-HR\`.

---

### Step 4 — Set Up the Database

1. Open your browser and go to [http://localhost/phpmyadmin](http://localhost/phpmyadmin)
2. Click **New** in the left sidebar, name the database `irishr_db`, and click **Create**
3. With `irishr_db` selected, click the **Import** tab at the top
4. Click **Choose File** and select `irishr_db.sql` from the project folder
5. Click **Import** at the bottom

You should see a success message. The database is now ready.

---

### Step 5 — Check the Database Connection

Open `INCLUDES/db_connection.php` in a text editor and confirm the credentials match your XAMPP setup (the defaults below are standard for XAMPP):

```php
$host     = "localhost";
$user     = "root";       // default XAMPP username
$password = "";           // default XAMPP password is blank
$database = "irishr_db";
```

Save if you changed anything.

---

### Step 6 — Open the App

Go to [http://localhost/Iris-HR](http://localhost/Iris-HR) in your browser. You should see the IrisHR home page. Click **Login** and sign in using the credentials seeded in the database — you can check the `users` table in phpMyAdmin to find them.

---

## Project Structure

```
Iris-HR/
├── ADMIN/          # Administrator pages and logic
├── USER/           # Employee-facing pages
├── ASSETS/         # Images and media
├── STYLES/         # CSS stylesheets
├── INCLUDES/       # Shared PHP files (DB connection, session handling, etc.)
├── DATABASE/       # Database-related files
├── screenshots/    # UI screenshots
├── index.php       # Home/landing page
├── login.php       # Login page
├── scripts.js      # JavaScript
└── irishr_db.sql   # MySQL dump — import this to set up the database
```

---

## Limitations

- The system was developed and tested in a local XAMPP environment, so behavior on a live production server may differ depending on server configuration
- Security enhancements cover common web vulnerabilities but do not include advanced protections like 2FA, CSRF tokens, or HTTPS/TLS — these are noted as future improvements
- The effectiveness of security controls also depends on proper server setup and user behavior, which are outside the system's direct control

---

## Authors

**Bai Fatima A. Andong** — b.andong.545438@umindanao.edu.ph  
**Christian James C. Cahilig** — c.cahilig.544797@umindanao.edu.ph  
**Karylle Mish T. Gellica** — k.gellica.544337@umindanao.edu.ph

BS Computer Science, University of Mindanao — CST14 Final Project, March 2026

---

## License

This project is for academic and educational purposes only.
