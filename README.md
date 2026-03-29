# Certificate Verification System

A full-stack web application that enables students to upload certificates and faculty to review, approve, or reject them — with built-in automatic verification for online certificates.

---

## Abstract

The Certificate Verification System streamlines the process of submitting and validating academic and professional certificates within an institution. Students upload their certificates (PDF, JPG, PNG), which are then queued for faculty review. For PDF certificates, the system automatically attempts to verify authenticity by extracting embedded URLs and QR codes, cross-referencing them against 20+ known certificate providers (Coursera, AWS, Google, NPTEL, etc.), and using a headless browser to confirm the certificate is reachable and matches the student's name. Faculty can then approve or reject submissions with remarks, and a full status history is maintained for every certificate.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 19, TypeScript, Vite, TailwindCSS v4, shadcn/ui |
| Routing | React Router v7 |
| Forms | React Hook Form + Zod |
| HTTP Client | Axios |
| Backend | Node.js, Express v5 |
| Database | MongoDB + Mongoose |
| Auth | JWT (jsonwebtoken) + bcryptjs |
| File Uploads | Multer |
| PDF Parsing | pdf-parse, pdf-to-img |
| QR Decoding | jsQR, pngjs |
| URL Verification | Puppeteer |
| Excel Import | xlsx |
| Validation | Zod |

---

## Project Structure

```
/
├── client/                  # React frontend
│   └── src/
│       ├── api/             # Axios API call functions
│       ├── components/      # Reusable UI components (shadcn/ui + custom)
│       │   └── layout/      # AppLayout, sidebar, nav
│       ├── contexts/        # AuthContext (global auth state)
│       ├── hooks/           # Custom React hooks
│       ├── lib/             # Axios instance, utility functions
│       ├── pages/
│       │   ├── faculty/     # Faculty-specific pages
│       │   └── student/     # Student-specific pages
│       └── types/           # TypeScript type definitions
│
└── server/                  # Express backend
    └── src/
        ├── config/          # DB connection, env config
        ├── constants/       # Roles, certificate statuses
        ├── controllers/     # Route handler functions
        ├── middlewares/     # Auth, role, validation, error
        ├── models/          # Mongoose schemas
        ├── routes/          # Express routers
        ├── scripts/         # Seed scripts (admin)
        ├── services/        # Business logic layer
        ├── utils/           # API response, file upload, PDF verification
        └── validations/     # Zod schemas for request validation
```

---

## Database Design

### Collections & Schemas

#### `users`
| Field | Type | Notes |
|---|---|---|
| `_id` | ObjectId | Primary key |
| `name` | String | Required |
| `email` | String | Unique, lowercase |
| `passwordHash` | String | Null until student registers |
| `role` | String | `STUDENT` or `FACULTY` |
| `rollNo` | String | Enrollment number (students) |
| `departmentId` | ObjectId | Ref → `departments` |
| `phone` | String | |
| `alternateEmail` | String | |
| `gender` | String | `MALE` or `FEMALE` |
| `profileImage` | String | Relative path to upload |
| `semester` | Number | 1–8 (students) |
| `grNo` | String | GR number (students) |
| `dob` | Date | |
| `isActive` | Boolean | Default: true |
| `createdAt` | Date | |

#### `certificates`
| Field | Type | Notes |
|---|---|---|
| `_id` | ObjectId | Primary key |
| `studentId` | ObjectId | Ref → `users` |
| `name` | String | Name as on certificate |
| `title` | String | Certificate title |
| `description` | String | Optional |
| `subjectId` | ObjectId | Ref → `subjects` (optional) |
| `subjectDate` | Date | |
| `fileUrl` | String | Path to uploaded file |
| `fileType` | String | MIME type |
| `status` | String | `PENDING`, `APPROVED`, `REJECTED` |
| `verifiedBy` | ObjectId | Ref → `users` (faculty) |
| `remarks` | String | Faculty remarks |
| `autoVerification` | Object | `{ status, verificationUrl, provider, checkedAt }` |
| `statusHistory` | Array | Embedded history entries |
| `createdAt` | Date | |

**statusHistory entry:**
| Field | Type |
|---|---|
| `status` | String |
| `changedBy` | ObjectId → `users` |
| `changedAt` | Date |
| `comment` | String |

#### `departments`
| Field | Type | Notes |
|---|---|---|
| `_id` | ObjectId | Primary key |
| `name` | String | Unique |

#### `subjects`
| Field | Type | Notes |
|---|---|---|
| `_id` | ObjectId | Primary key |
| `name` | String | Required |
| `subjectCode` | String | Unique, uppercase |
| `departmentId` | ObjectId | Ref → `departments` |

### Entity Relationships

```
Department ──< Subject
Department ──< User (students & faculty)
User (student) ──< Certificate
User (faculty) ──< Certificate (as verifiedBy)
Subject ──< Certificate
```

---

## Application Flow

### User Onboarding

```
Faculty adds student (name, email, rollNo, dept)
        │
        ▼
Student receives email → visits /register
        │
        ▼
Student sets password → account activated
        │
        ▼
Student logs in → JWT issued → stored in localStorage
```

Faculty accounts are created directly by an admin/seed script and log in with existing credentials.

### Certificate Lifecycle

```
Student uploads certificate (PDF/JPG/PNG)
        │
        ▼
Server saves file → creates Certificate (status: PENDING)
        │
        ▼ (PDF only)
Auto-verification runs asynchronously:
  1. Extract text + QR codes from PDF
  2. Check for W3C Verifiable Credentials in QR
  3. Extract URLs → match against 20+ provider patterns
  4. Puppeteer opens URL → checks page text for student name
  5. Result saved: VERIFIED / FAILED / NOT_FOUND
        │
        ▼
Faculty reviews pending certificates
        │
        ├── Approve (with remarks) → status: APPROVED
        └── Reject (with remarks)  → status: REJECTED
                │
                ▼
        Status history entry appended
        Student can view updated status on /certificates
```

### Authentication Flow

```
POST /api/auth/login
        │
        ▼
Validate credentials → bcrypt.compare()
        │
        ▼
Generate JWT (userId payload, 7d expiry)
        │
        ▼
Client stores token in localStorage
        │
        ▼
All subsequent requests: Authorization: Bearer <token>
        │
        ▼
authenticate middleware: verify JWT → fetch user → check isActive
        │
        ▼
authorize middleware: check role against allowed roles
```

---

## API Reference

### Auth — `/api/auth`
| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/register` | Public | Activate student account |
| POST | `/login` | Public | Login, returns JWT |

### Users — `/api/users`
| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/me` | Any | Get own profile |
| PATCH | `/me` | Any | Update own profile + avatar |
| POST | `/` | Faculty | Create a user |
| POST | `/bulk` | Faculty | Bulk import students from Excel |
| GET | `/` | Faculty | List all students |
| GET | `/faculty` | Faculty | List all faculty |
| GET | `/:id` | Faculty | Get user by ID |
| PATCH | `/:id` | Faculty | Update user |

### Certificates — `/api/certificates`
| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/` | Student | Upload certificate |
| GET | `/my` | Student | Get own certificates |
| GET | `/pending` | Faculty | Get pending certificates |
| GET | `/all` | Faculty | Get all certificates (paginated) |
| GET | `/:id` | Any | Get certificate by ID |
| PATCH | `/:id` | Student | Update certificate (PENDING only) |
| DELETE | `/:id` | Student | Delete certificate (not APPROVED) |
| POST | `/:id/verify` | Faculty | Approve or reject certificate |

### Departments — `/api/departments`
| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/` | Faculty | Create department |
| GET | `/` | Any | List all departments |

### Subjects — `/api/subjects`
| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/` | Faculty | Create subject |
| GET | `/` | Any | List all subjects |

---

## Frontend Pages

| Route | Role | Page |
|---|---|---|
| `/login` | Public | Login form |
| `/register` | Public | Student account activation |
| `/dashboard` | Any | Profile view & edit |
| `/certificates/upload` | Student | Upload a certificate |
| `/certificates` | Student | View own certificates & status |
| `/certificates/pending` | Faculty | Review pending submissions |
| `/certificates/all` | Faculty | All certificates with search/filter/pagination |
| `/students` | Faculty | Manage students (add, bulk import, edit) |
| `/faculty` | Faculty | Manage faculty accounts |
| `/departments` | Faculty | Manage departments |
| `/subjects` | Faculty | Manage subjects |

---

## Auto-Verification Providers

The system recognizes verification URLs from the following providers:

Coursera, Credly, Udemy, Cisco, Google, AWS, Microsoft, Accredible, Acclaim, Badgr, Udacity, LinkedIn Learning, HackerRank, freeCodeCamp, Skilljar, Simplilearn, Infosys Springboard, NPTEL, IBM, Oracle

It also handles **W3C Verifiable Credentials** embedded directly in QR codes (e.g., Infosys Springboard).

---

## Setup & Running

### Prerequisites
- Node.js 18+
- MongoDB instance
- Bun (optional, used for client lockfile)

### Server

```bash
cd server
cp .env.example .env
# Fill in MONGO_URL, JWT_SECRET, BASE_URL
npm install
npm run dev
```

### Client

```bash
cd client
npm install
npm run dev
```

### Environment Variables (server)

| Variable | Description |
|---|---|
| `PORT` | Server port (default: 3000) |
| `MONGO_URL` | MongoDB connection string |
| `JWT_SECRET` | Secret key for JWT signing |
| `BASE_URL` | Base URL for building file URLs (e.g. `http://localhost:3000`) |

### Seed Admin / Faculty

```bash
cd server
node src/scripts/seedAdmin.js
```
