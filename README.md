# Academic Performance Calculator

A student-focused web application with tools for calculating SGPA, CGPA, and internal assessment marks. The repository also contains a small Express and MySQL signup/login prototype and dashboard.

## Features

- **SGPA calculator:** enter subjects, credits, and grade points
- **CGPA calculator:** add semesters and subjects to calculate a credit-weighted result
- **Internal marks calculator:** combine two AAT scores and two midterm scores
- **Signup/login prototype:** Express endpoints backed by a MySQL `users1` table
- **Dashboard:** links to the academic calculators

### Calculation rules

- Grade options map marks to grade points from 10 (90–100) down to 0 (fail).
- The intended SGPA/CGPA calculation is the sum of each subject's credits multiplied by its grade points, divided by total credits.
- Internal marks use the average of AAT-1 and AAT-2 (each out of 10), plus a midterm component. The higher midterm is weighted at 75% and the lower at 25%, scaled from 35 marks to 20; the combined result is rounded down.

> **Known limitation:** the current SGPA JavaScript does not add subject credits to its denominator, so its calculate action may show the validation alert instead of a result. The CGPA calculation does accumulate credits. The internal calculator expects AAT scores in the 0–10 range and each midterm in the 0–35 range.

## Technology

- Front end: HTML, CSS, and vanilla JavaScript
- Back end: Node.js, Express, `mysql2`, `dotenv`, and `cors`
- Database: MySQL
- No front-end build step or framework is used

## Requirements

- Git
- Node.js (current LTS recommended) and npm
- MySQL Server (only needed for the signup/login flow)

## Setup

### 1. Get the code

#### Windows (PowerShell)

```powershell
git clone https://github.com/chaitanya-kondemsetti/academic-performance-calculator.git
cd academic-performance-calculator
```

#### macOS (Terminal)

```bash
git clone https://github.com/chaitanya-kondemsetti/academic-performance-calculator.git
cd academic-performance-calculator
```

Install Node.js LTS and MySQL Server for your operating system if they are not already installed. The calculators can be served without MySQL; MySQL is required for account signup and login.

### 2. Install Node dependencies

Run this from the repository root on either platform:

```bash
npm install
```

### 3. Create the MySQL database (for signup/login)

Start MySQL, connect using MySQL Workbench or the `mysql` command-line client, and run:

```sql
CREATE DATABASE academic_performance;
CREATE USER 'academic_app'@'localhost' IDENTIFIED BY 'replace_with_a_local_password';
GRANT ALL PRIVILEGES ON academic_performance.* TO 'academic_app'@'localhost';

USE academic_performance;
CREATE TABLE users1 (
  id INT AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(255) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL
);
```

Choose a private local database password and use the same value in the `.env` file below. The application currently expects the database name `academic_performance` and the table name `users1`.

### 4. Configure environment variables

Create a file named `.env` in the repository root with your local MySQL connection details:

```dotenv
DB_HOST=localhost
DB_USER=academic_app
DB_PASSWORD=replace_with_a_local_password
DB_NAME=academic_performance
```

On Windows, create `.env` in the project folder using your editor or PowerShell. On macOS, you can create it with a text editor or `nano .env`. Do not commit real passwords or other secrets.

### 5. Start the application

From the repository root, run:

```bash
node server.js
```

The server listens on <http://localhost:3000> by default. Open these pages in your browser:

- Dashboard: <http://localhost:3000/dashboard>
- SGPA/CGPA calculator: <http://localhost:3000/grade.html>
- Internal marks calculator: <http://localhost:3000/internal-marks.html>
- Signup: <http://localhost:3000/signup.html>
- Login: <http://localhost:3000/login.html>

Stop the server with `Ctrl+C`. To use another port, set the `PORT` environment variable before starting the server.

## Repository layout

```text
academic-performance-calculator/
├── server.js             # Express server, static files, and auth routes
├── package.json           # Node dependencies
├── dashboard.html         # Main dashboard
├── grade.html             # SGPA/CGPA calculator interface
├── grade.js               # Grade calculations and dynamic subject/semester rows
├── internal-marks.html    # Internal marks calculator interface
├── internal-marks.js      # Internal marks calculation
├── login.html             # Login form
├── signup.html            # Signup form
├── *.css                  # Page styles
├── .env                   # Local database configuration (create locally)
└── LICENSE                # MIT License
```

## Security note

The signup/login backend is a learning prototype, not production authentication. It currently stores and compares passwords as plain text and does not implement password hashing, session management, or access control for the dashboard. Do not use real or reused passwords, expose this server publicly, or deploy it with real user data without first replacing this authentication design with a secure implementation.

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE) for details.
