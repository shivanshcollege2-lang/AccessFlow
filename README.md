# AccessFlow — Anti-Proxy QR Gate Security & Automated Attendance Portal

AccessFlow is a full-stack Anti-Proxy QR Gate Security & Automated Attendance Portal designed to digitize student entry and exit processes, improve gate-level security, and automate attendance tracking.

The application provides dedicated interfaces for students, security personnel, faculty members, and administrators. It enables students to generate digital entry and exit passes, allows security personnel to verify passes through QR code scanning, and helps faculty monitor attendance records through a centralized platform.

Built using React.js, Node.js, Express.js, and MySQL, AccessFlow combines role-based access control, Google OAuth authentication, QR-based verification, and automated attendance management into a unified campus management solution.

---

## Key Features

### 1. Role-Based Authentication and Authorization
- Supports four user roles: Student, Security Guard, Teacher/Faculty, and Administrator.
- Integrates Google OAuth 2.0 authentication using Passport.js.
- Uses JSON Web Tokens (JWT) for authenticated application access.
- Implements role-based authorization to restrict access to role-specific functionalities.

### 2. Digital Entry and Exit Pass Management
- Enables students to generate digital entry and exit passes.
- Generates unique QR-based pass identifiers for verification.
- Supports time-bound and single-use passes.
- Eliminates the dependency on manual paper-based gate registers.
- Provides an automated pass-generation workflow without requiring manual administrative approval.

### 3. QR-Based Gate Verification
- Enables security personnel to scan digital passes using the application's QR scanning interface.
- Validates pass information against the campus database.
- Marks successfully used passes as consumed to prevent subsequent reuse.
- Displays registered student information, including profile photograph, roll number, course, branch, and section.
- Supports visual identity verification by security personnel before allowing campus entry or exit.

### 4. Automated Attendance Management
- Automatically records verified student gate entries as present for the corresponding date.
- Maintains gate-based attendance records.
- Provides faculty members with attendance monitoring functionality.
- Supports filtering attendance records by course, branch, section, and date.
- Helps faculty cross-reference gate entry records with classroom attendance.

### 5. Centralized Role-Specific Interfaces
- Provides dedicated interfaces for different user roles.
- Separates student pass generation, security verification, faculty attendance monitoring, and administrative operations.
- Enforces role-specific access restrictions across application workflows.

---

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React.js 18, Vite, React Router |
| Backend | Node.js, Express.js |
| Database | MySQL 8.0 |
| Authentication | Google OAuth 2.0, Passport.js, JWT |
| Password Security | bcryptjs |
| QR Generation | qrcode |
| QR Scanning | html5-qrcode |
| HTTP Client | Axios |
| Database Connectivity | mysql2 |
| Development Tools | Git, GitHub, VS Code |

---

## Application Architecture

AccessFlow follows a client-server architecture in which the React frontend communicates with the Express backend through REST APIs. The backend handles authentication, authorization, business logic, QR verification, and database operations.

```text
              USER INTERFACES
                     |
      +--------------+--------------+
      |              |              |
   Student       Security        Faculty
   Portal         Portal          Portal
      |              |              |
      +--------------+--------------+
                     |
               React Frontend
                     |
                REST APIs
                     |
             Node.js / Express
                     |
       +-------------+-------------+
       |             |             |
 Authentication  Authorization  Application
 (OAuth / JWT)   (Role-Based)    Logic
       |             |             |
       +-------------+-------------+
                     |
                 MySQL 8.0
                     |
         User / Pass / Attendance
                   Records
```

---

## Core Application Workflows

### Student Pass Generation

1. Student authenticates through the application.
2. Student accesses the entry or exit pass functionality.
3. The application generates a unique QR-based digital pass.
4. The pass is made available for gate verification.
5. The pass follows its defined validity and single-use rules.

### Security Gate Verification

1. Security personnel authenticate and access the verification interface.
2. The QR code presented by the student is scanned.
3. The backend validates the pass against the database.
4. The application retrieves the associated student information.
5. The security personnel visually verify the student's identity using the registered profile photograph.
6. A successfully verified pass is marked as used, preventing subsequent reuse.

### Faculty Attendance Monitoring

1. Verified gate entries are recorded in the attendance system.
2. Faculty members access the attendance interface.
3. Attendance records can be filtered by course, branch, section, and date.
4. Faculty members can review gate-based attendance information for monitoring purposes.

---

## Authentication and Security

AccessFlow incorporates authentication and authorization mechanisms to protect application resources and enforce role-specific operations.

- **Google OAuth 2.0:** Supports authentication through Google accounts.
- **JWT Authentication:** Uses signed tokens for authenticated API access.
- **Role-Based Access Control:** Restricts application functionality according to user roles.
- **Password Hashing:** Uses bcryptjs for password hashing.
- **Server-Side Validation:** Validates application requests on the backend.
- **Single-Use QR Verification:** Prevents the reuse of successfully consumed passes.

---

## Project Structure

The repository is organized into separate frontend and backend components, alongside database scripts.

```text
AccessFlow/
|
|-- client/
|   |-- src/
|   |-- public/
|   |-- package.json
|
|-- server/
|   |-- server.js
|   |-- package.json
|   |-- .env.example
|
|-- database/
|   |-- schema.sql
|   |-- upgrade_v2.sql
|
|-- package.json
|-- README.md
```

---

## Getting Started

Follow the instructions below to set up and run AccessFlow locally.

### Prerequisites

Ensure the following tools are installed:

- Node.js and npm
- MySQL 8.0
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/shivanshcollege2-lang/CampusPass.git

cd CampusPass
```

### 2. Install Dependencies

Install the root, frontend, and backend dependencies.

```bash
npm install

cd client
npm install

cd ../server
npm install

cd ..
```

### 3. Configure the MySQL Database

Create a MySQL database named `accessflow` and import the provided SQL scripts.

```sql
CREATE DATABASE accessflow;
```

Import the database schema and upgrade script:

- `database/schema.sql`
- `database/upgrade_v2.sql`

These scripts configure the database structure required by the application.

### 4. Configure Environment Variables

Create a `.env` file inside the `server` directory using the provided example:

```bash
cp server/.env.example server/.env
```

Configure the required environment variables:

```env
PORT=5000

JWT_SECRET=your_jwt_secret

CLIENT_URL=http://localhost:5173

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=accessflow

GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GOOGLE_CALLBACK_URL=http://localhost:5000/api/auth/google/callback
```

Replace the placeholder values with your local MySQL credentials, a secure JWT secret, and valid Google OAuth credentials.

### 5. Start the Application

From the project root, execute:

```bash
npm run dev
```

The application services will be available at:

| Service | Local URL |
|---|---|
| React Frontend | http://localhost:5173 |
| Express Backend | http://localhost:5000 |

---

## Project Highlights

AccessFlow demonstrates practical full-stack software development through:

- Building a multi-role campus management application.
- Implementing authentication and role-based authorization.
- Developing REST APIs using Node.js and Express.js.
- Integrating Google OAuth 2.0 authentication.
- Implementing QR-based digital pass generation and verification.
- Managing single-use pass validation through MySQL.
- Automating gate-based attendance recording.
- Developing role-specific application workflows.
- Integrating frontend and backend services.

---

## Repository

**Project:** AccessFlow — Campus Access Management and Attendance System

**Repository:** [GitHub – AccessFlow](https://github.com/shivanshcollege2-lang/CampusPass)
