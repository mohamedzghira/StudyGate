# StudyGate

A web-based academic management platform for universities, built with Laravel 12. StudyGate replaces paper-based processes with one system where administrators run semesters and timetables, teachers manage courses and grades, and students register for subjects and follow their schedules.

The interface is mainly in Arabic.

## Features

**Administrators**
- Dashboard with student, teacher, subject and semester totals
- Create semesters and open or close enrollment
- Manage subjects, including credit units and prerequisites
- Assign teachers to the subjects offered each semester
- Build lecture and exam schedules, with a weekly matrix view
- Manage students, teachers and user accounts, with search and role filtering

**Teachers**
- Dashboard for the active semester
- Assigned subjects and enrolled student lists
- Weekly teaching timetable
- Grade entry: two midterms (20 points each) and a final exam (60 points)
- Notifications for new assignments and lectures

**Students**
- Semester registration
- Enroll in one or several subjects at once, or drop a subject
- Personal lecture and exam schedules
- Semester details and profile management

### Enrollment rules

The system checks these rules when a student enrolls or drops a subject:

| Rule | Default |
| --- | --- |
| Maximum units per semester | 18 |
| Minimum grade to satisfy a prerequisite | 60 |
| Drop deadline after the semester starts | 60 days |
| Enrollment must be open for the semester | Yes |

The numeric values are set in `config/academic.php`.

## Tech stack

- PHP 8.2+, Laravel 12
- Blade templates with AdminLTE
- SQLite by default, or MySQL

## Getting started

Requirements: PHP 8.2+, Composer, and the PHP extension for your database (SQLite or MySQL).

```bash
git clone https://github.com/USERNAME/studygate.git
cd studygate/Code/StudyGate

composer install
cp .env.example .env
php artisan key:generate
```

**SQLite (default):** create an empty file at `database/database.sqlite`.

**MySQL:** create a database and update `.env`:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=studygate
DB_USERNAME=root
DB_PASSWORD=
```

Then create the tables, load the sample data and start the server:

```bash
php artisan migrate --seed
php artisan serve
```

Open http://localhost:8000.

### Demo accounts

The seeder creates these accounts for local use only. They all use the password `12345678`.

| Role | Email |
| --- | --- |
| Admin | `admin@studygate.com` |
| Teacher | `ahmed.ali@studygate.com` |
| Student | `ali.ahmed@studygate.com` |

## Project structure

```text
Code/StudyGate/
├── app/Console/Commands/     # Artisan commands, e.g. deactivating past semesters
├── app/Http/Controllers/     # Admin, Teacher and Student controllers
├── app/Http/Middleware/      # Role checks
├── app/Models/               # Eloquent models
├── config/academic.php       # Academic rules
├── database/                 # Migrations and seeders
├── resources/views/          # Blade views
└── routes/web.php            # Routes
```

## Known limitations

- Most admin routes and the user management routes do not yet require an admin login. Add the `admin.only` middleware before deploying.
- Some controllers load views from `admin.*` while the folder is named `Admin`. This works on Windows but fails on Linux until the names match.
- Only the total grade is stored, not the separate midterm and final marks.
- Notifications are shared by all teachers rather than sent to one person.

## Background

Developed as a university team project at the College of Information Technology, University of Tripoli, in 2025.

## Credits

Admin interface based on [AdminLTE](https://adminlte.io).
