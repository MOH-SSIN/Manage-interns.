<div align="center">

# Manage Interns

**A PHP and MySQL web application to record internship defenses and generate printable evaluation sheets.**

![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

[Preview](#preview) ·
[Features](#features) ·
[How it works](#how-it-works) ·
[Getting started](#getting-started) ·
[Structure](#project-structure)

</div>

---

<div align="center">
  <img src="screenshots/sheet.jpg" alt="Generated evaluation sheet" width="60%">
</div>

## Overview

Manage Interns was built for the Ecole Supérieure de Technologie of Fkih Ben Salah to simplify the evaluation of **initiation, technical and professional internships and end-of-studies projects (PFE)**.

A jury member signs in, selects the student, enters the defense details, the grades and the jury, and the application produces a ready-to-print **evaluation sheet** with the final grade computed automatically.

---

## Preview

| Login | Evaluation form |
| :---: | :---: |
| <img src="screenshots/login.jpg" alt="Login page" width="480"> | <img src="screenshots/form.jpg" alt="Evaluation form" width="480"> |

The screenshots use sample data.

---

## Features

- **Jury member login.** Access with the email and the national ID (CIN) of a jury member stored in the database.
- **Cascading selection.** Choosing a field of study loads its academic years, then the internship types available for that year, then the students.
- **Defense details.** Date, time, room, project title and supervisor.
- **Jury management.** Up to 6 jury members per defense, each with a role. A member already chosen cannot be selected twice.
- **Automatic grading.** The final grade is a weighted average of the report, the oral presentation and the supervisor's grade. The weights are configured per field of study.
- **Printable evaluation sheet.** Official header, student and defense information, grade table, jury list and footer, ready to print.
- **Handwritten signatures.** Each jury member and the field coordinator can sign directly on the page with the mouse.
- **No duplicates.** A student can only be registered once for a given internship.

---

## How it works

```mermaid
flowchart LR
    A["Login<br/>email + CIN"] --> B["Evaluation form<br/>student, defense, grades, jury"]
    B --> C[("MySQL<br/>f_evaluation")]
    C --> D["Evaluation sheet<br/>final grade + signatures"]
    D --> E["Print"]
```

The final grade is computed on the server:

```
final grade = report × weight_report
            + oral presentation × weight_presentation
            + supervisor grade × weight_supervisor
```

For example, with weights of 40%, 40% and 20% and grades of 15, 16 and 17, the final grade is 15.8 / 20.

---

## Tech stack

| Area | Tools |
| --- | --- |
| Back end | PHP, `mysqli` |
| Database | MySQL |
| Front end | HTML5, CSS3, JavaScript |
| Icons and fonts | Font Awesome, Boxicons, Google Fonts (Poppins, Lato) |

---

## Getting started

### Prerequisites

- PHP 7 or later with the `mysqli` extension
- MySQL or MariaDB
- A local server such as XAMPP, WAMP or MAMP, or the PHP built-in server

### 1. Database

The application uses a database named `f_evaluation` with these tables:

| Table | Content |
| --- | --- |
| `Filiere` | Fields of study |
| `Annee_Scolaire` | Academic years, linked to a field of study |
| `Stage` | Internship types (for example PFE) |
| `Stage_Par_Annee_Scolaire` | Internship types available for each academic year |
| `Etudiant` | Students |
| `Membre_Jury` | Jury members and their login information |
| `Pourcentage` | Grade weights for each field of study |
| `Rapport` | Grades of each student |
| `Soutenance` | Defense date, time and room |
| `Jury_Soutenance` | Jury members and their role for each defense |

The SQL schema is not included in this repository. The table list above comes from the queries used in the code.

### 2. Connection settings

The settings are defined at the top of `login/login.php`, `form/form.php` and `generate_pdf/generate_pdf.php`:

```php
$servername = "localhost";
$username   = "root";
$password   = "";
$dbname     = "f_evaluation";
$port       = 3307;
```

> On macOS and Linux, `mysqli` connects through a Unix socket when the host is `localhost` and ignores the port. Use `127.0.0.1` instead if you get a connection error.
>
> Some queries use lowercase table names (`stage`, `annee_scolaire`). On a case-sensitive system, name the tables consistently or enable `lower_case_table_names=1`.

### 3. Run

```sh
git clone https://github.com/MOH-SSIN/Manage-interns.
cd Manage-interns.
php -S 127.0.0.1:8000
```

Then open `http://127.0.0.1:8000/login/login.php`.

---

## Project structure

```
.
├── login/
│   ├── login.php             Authentication
│   ├── login.css, login.js
│   └── image-1.jpg
├── form/
│   ├── form.php              Evaluation form and database insertion
│   ├── form.html             Static prototype of the form
│   ├── form.css, form.js
│   └── image-1.jpg
├── generate_pdf/
│   ├── generate_pdf.php      Evaluation sheet
│   ├── generate_signature.js Signature pads
│   ├── generate_pdf.js       Print button
│   ├── generate_pdf.css
│   └── *.png                 School and university logos
└── screenshots/              Images used in this README
```

---

## Possible improvements

- Use prepared statements everywhere. Several queries in `form.php` insert form values directly into the SQL, which exposes the application to SQL injection and breaks on a title containing an apostrophe.
- Check the session (`$_SESSION['logged_in']`) in `form.php` and `generate_pdf.php`, so the pages cannot be opened without signing in.
- Store a hashed password instead of using the CIN as the login secret.
- Move the database settings into a single configuration file.
- Add the SQL schema to the repository so the project can be installed in one step.

---

<div align="center">

Made by [**MOH-SSIN**](https://github.com/MOH-SSIN)

</div>
