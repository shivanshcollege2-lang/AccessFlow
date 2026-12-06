# AccessFlow — QR-Based Campus Gate Access and Attendance Portal

AccessFlow is a full-stack campus access-management application designed to digitize student entry and exit passes and record gate activity. It provides role-specific interfaces for students, security personnel, faculty members, and administrators.

Students can generate digital entry or exit passes with single-use QR codes. Security personnel scan and verify those passes against the MySQL database. Successful entry verification records gate attendance, while faculty members can review gate attendance by date and class attributes.

The application uses React for the frontend, Node.js and Express for the backend, MySQL for persistence, and JWT-based authentication with optional Google OAuth sign-in.

## Key Features

### 1. Role-Based Authentication and Authorization

- Supports Student, Security, Teacher, and Admin roles.
- Supports email/password registration and login.
- New public registrations are created with the `student` role.
- Uses bcryptjs for password hashing.
- Uses JWTs for authenticated API requests.
- Provides optional Google OAuth 2.0 authentication when valid OAuth credentials are configured.
- Protects role-specific routes through server-side authorization middleware.

### 2. Digital Entry and Exit Passes

- Allows authenticated students to generate Entry and Exit passes.
- Collects pass date, time, purpose, and destination.
- Generates a unique pass code and QR payload.
- Automatically creates new pass requests with an `approved` status in the current implementation.
- Sets pass expiry to 12 hours after the selected pass date/time when that date/time is valid.
- Displays a QR image for the student's generated passes.

**Approval behavior:** the current student pass-generation endpoint auto-approves a newly created pass. The Admin interface and review endpoint can update pass-request statuses, but the default student creation flow does not wait for manual approval.

### 3. QR-Based Gate Verification

- Provides a browser-based QR scanner using `html5-qrcode`.
- Allows security personnel to enter a pass code manually when needed.
- Validates the pass code and pass status against the MySQL database.
- Rejects unknown, expired, non-approved, or previously used passes.
- Records the security user, entry/exit action, and verification timestamp.
- Blocks a second scan of a pass that has already been verified.
- Displays the student's registered profile details and photo to support a human identity check.

**Identity-check clarification:** the current implementation displays the student's stored photo for the security operator to compare visually. It does not implement automated facial recognition or biometric face matching.

### 4. Gate Attendance Tracking

- Records an attendance row when a valid Entry pass is verified.
- Does not mark attendance for an Exit scan.
- Prevents duplicate attendance rows for the same student/pass/date through the database insert rule.
- Provides faculty and admin users with gate-attendance records.
- Supports filtering by date, course, branch, and section.

Gate attendance reflects successful gate entry verification. It is not a separate classroom-attendance or timetable system.

### 5. Student Profile Management

- Stores student roll number, course, branch, section, phone, and profile-photo URL/data.
- Allows students to update academic details.
- Displays the registered profile data to security personnel during pass verification.

### 6. Admin and Security Workspaces

- Admin users can view pass requests and approve or reject requests.
- Security users can scan and verify passes.
- Security and admin users can review recent gate-access records.
- Teacher and admin users can review gate attendance for selected dates and class filters.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 18, Vite, React Router |
| Backend | Node.js, Express.js |
| Database | MySQL 8.0 |
| Authentication | JWT, optional Google OAuth 2.0, Passport.js |
| Password Hashing | bcryptjs |
| QR Generation | `qrcode` |
| QR Scanning | `html5-qrcode` |
| HTTP Client | Axios |
| Database Driver | `mysql2` |
| Development Tools | Git, GitHub, VS Code, npm |

## Application Architecture

```text
                 React Frontend
                       |
        +--------------+----------------+
        |              |                |
     Student        Security          Faculty/Admin
     Portal          Portal              Portal
        |              |                |
        +--------------+----------------+
                       |
                 Axios / REST API
                       |
                Node.js / Express
                       |
        +--------------+----------------+
        |              |                |
    Authentication  Pass/QR Logic   Attendance Queries
      JWT/OAuth      Verification       and Review
        |              |                |
        +--------------+----------------+
                       |
                    MySQL 8
                       |
       Users / Pass Requests / Passes /
       Access Records / Campus Attendance
```

## Core Workflows

### Student Pass Generation

1. A student registers or signs in.
2. The student selects Entry or Exit and enters date, time, purpose, and destination.
3. The backend creates a pass request and unique pass code.
4. The current implementation marks the newly created request as approved.
5. The QR payload and expiry are stored in MySQL.
6. The student dashboard displays the generated pass and QR image.

### Security Gate Verification

1. A security user signs in and opens the scanner.
2. The QR code is scanned, or the pass code is entered manually.
3. The backend looks up the pass and checks its status and expiry.
4. A previously used pass is rejected and flagged as a duplicate scan.
5. A valid scan is recorded with the selected Entry or Exit action.
6. For an Entry action, a gate-attendance record is inserted.
7. The student's stored profile details and photo are displayed for a human identity check.

### Faculty Attendance Review

1. A teacher opens the attendance workspace.
2. The teacher selects a date and optionally filters by course, branch, and section.
3. The backend returns student records and whether an entry scan was recorded for that date.
4. The dashboard displays gate-entry status and scan time.

### Admin Review

1. An admin opens the pass-request workspace.
2. The admin can inspect stored pass requests.
3. The admin review endpoint can approve or reject a request.

Because new student requests are currently auto-approved, the admin queue will not normally contain new pending requests unless pending records are introduced through another workflow or database operation.

## Project Structure

```text
AccessFlow/
├── client/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   └── services/
│   ├── public/
│   ├── index.html
│   └── package.json
├── server/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── routes/
│   ├── services/
│   ├── .env.example
│   └── server.js
├── database/
│   ├── schema.sql
│   └── upgrade_v2.sql
├── package.json
├── package-lock.json
└── README.md
```

## Getting Started

### Prerequisites

- Node.js and npm
- MySQL 8.0
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/shivanshcollege2-lang/AccessFlow.git
cd AccessFlow
```

### 2. Install Dependencies

Install the root development dependency and the client/server dependencies:

```bash
npm install
npm run install:all
```

### 3. Create the MySQL Database

Create the database:

```sql
CREATE DATABASE accessflow;
```

Import the SQL scripts in the order supported by the repository:

- `database/schema.sql`
- `database/upgrade_v2.sql`

The backend expects the database name configured through `DB_NAME` (default: `accessflow`).

### 4. Configure Environment Variables

Create `server/.env` from the example file.

**Windows PowerShell:**

```powershell
Copy-Item server/.env.example server/.env
```

**macOS / Linux:**

```bash
cp server/.env.example server/.env
```

Configure the database credentials and replace the example JWT secret with a long, random, private value:

```env
PORT=5000
JWT_SECRET=replace_with_a_long_random_secret
CLIENT_URL=http://localhost:5173
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=accessflow
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_CALLBACK_URL=http://localhost:5000/api/auth/google/callback
```

Google OAuth variables are optional for local email/password testing. Configure valid Google OAuth credentials and callback settings before using Google sign-in. Do not commit `server/.env` or real credentials.

### 5. Start the Application

From the repository root:

```bash
npm run dev
```

The services are available at:

| Service | Local URL |
|---|---|
| React Frontend | `http://localhost:5173` |
| Express Backend | `http://localhost:5000` |
| Backend Health Check | `http://localhost:5000/api/health` |

The health endpoint reports database connectivity and whether Google OAuth configuration is enabled.

## Local Demo Accounts

The backend seeds four local demo roles on startup. The seed service uses the same demonstration password for these accounts:

| Role | Email |
|---|---|
| Student | `student@accessflow.local` |
| Admin | `admin@accessflow.local` |
| Security | `security@accessflow.local` |
| Teacher | `teacher@accessflow.local` |

**Local demo password:** `AccessFlow@123`

These credentials are for local evaluation only. Change or remove the demo seeding behavior before any real deployment, and never use the demonstration password for a real account.

## REST API Overview

### Authentication

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/api/auth/register` | Register a student account |
| `POST` | `/api/auth/login` | Log in with email and password |
| `GET` | `/api/auth/google` | Start optional Google OAuth flow |
| `GET` | `/api/auth/google/callback` | Handle Google OAuth callback |

### Passes and Profiles

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| `POST` | `/api/passes` | Student | Create an Entry or Exit pass |
| `GET` | `/api/passes/my` | Student | List the student's passes |
| `GET` | `/api/passes/profile` | Student | Retrieve student profile |
| `PUT` | `/api/passes/profile` | Student | Update student profile |
| `GET` | `/api/passes/admin/all` | Admin | List pass requests |
| `PATCH` | `/api/passes/admin/:id/review` | Admin | Approve or reject a request |

### Security and Attendance

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| `POST` | `/api/passes/security/verify` | Security | Verify an Entry or Exit pass |
| `GET` | `/api/passes/security/records` | Security/Admin | Retrieve gate-access records |
| `GET` | `/api/passes/teacher/attendance` | Teacher/Admin | Query attendance by date and class filters |

## Security and Scope Notes

- JWT signing uses `JWT_SECRET`; replace all example secrets before deployment.
- Database credentials must remain in the untracked `server/.env` file.
- Demo accounts are seeded with a shared local password and must not be used in production.
- The security interface displays a stored student photo for manual comparison; automated facial recognition is not implemented.
- The project records gate-entry attendance, not classroom attendance.
- The public repository does not include an automated test suite at this time. Run the app locally and verify each role-specific workflow before relying on changes.

## Future Improvements

- Add automated unit and integration tests for authentication, pass expiry, duplicate QR scans, role authorization, and attendance recording.
- Add rate limiting and stronger session/token lifecycle controls.
- Replace shared demo credentials with secure account provisioning.
- Add explicit QR pass expiration and revocation tests.
- Improve audit reporting and administrative filtering.
- Add a proper approval policy if manual approval is required instead of the current auto-approved pass flow.

## Author

**Shivansh Mittal**  
B.Tech — Computer Science and Engineering

**GitHub:** [shivanshcollege2-lang](https://github.com/shivanshcollege2-lang)

**Project Repository:** [AccessFlow](https://github.com/shivanshcollege2-lang/AccessFlow)
