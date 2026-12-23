# Vivekanand Vighyaan Mahavidhyalaya

This workspace contains the React/Vite website, the Express API, and the preserved original HTML site.

## Project layout

- `frontend/` — React 19 and Vite website
- `backend/` — Express API, MongoDB models, authentication, and seed script
- `archive/rising-star-college/` — original standalone HTML version (preserved)

## Requirements

- Node.js 20.19+ (or 22.12+) and npm
- MongoDB for shared/production use; local development falls back to a persistent `mongodb-memory-server` database when `MONGO_URI` is blank or unavailable

## Install and configure

From the project root:

```sh
npm run setup
```

`backend/.env` is ignored by git. Create it from `backend/.env.example` if it is missing, then set a random `JWT_SECRET` of at least 32 characters. The local development configuration enables the memory database, so no external database setup is needed. The backend tries a configured MongoDB URI for up to five seconds before falling back. The first memory database run downloads the MongoDB binary. On Windows, the Microsoft Visual C++ 2015–2022 x64 runtime is also required by the MongoDB binary.

Configure these environment variables in `backend/.env` as needed:

| Variable | Purpose |
| --- | --- |
| `PORT` | API port (default `5000`) |
| `MONGO_URI` | MongoDB connection string; blank or unreachable enables the development memory database |
| `MEMORY_DB_ENABLED` | Permit development memory DB fallback (`true` by default) |
| `JWT_SECRET` | Random secret of at least 32 characters for signed sessions |
| `JWT_EXPIRES_IN` | JWT lifetime (default `7d`) |
| `CLIENT_URL` | Allowed frontend origin(s), comma-separated |
| `ADMIN_EMAIL` | Admin account email created by the seed command |
| `ADMIN_PASSWORD` | Optional seed password; otherwise a strong password is generated and printed once |
| `AI_API_KEY` | Optional API key for the OpenAI-compatible chatbot provider |
| `AI_API_URL` | Optional compatible chat completions URL |
| `AI_MODEL` | Model name for the configured chat provider |
| `MAIL_HOST`, `MAIL_PORT`, `MAIL_SECURE`, `MAIL_USER`, `MAIL_PASSWORD`, `MAIL_FROM` | SMTP settings for password reset email delivery |
| `API_RATE_LIMIT` | General API requests per IP per 15 minutes |
| `AUTH_RATE_LIMIT` | Authentication requests per IP per 15 minutes |
| `SUBMISSION_RATE_LIMIT` | Public form/chat requests per IP per 15 minutes |

## How to run

```sh
npm run setup
npm run seed
npm run dev
```

- Website: `http://localhost:5173`
- API: `http://localhost:5000`
- Health checks: `http://localhost:5000/api/health` and `http://localhost:5173/api/health` through Vite

The seed command creates the `admin@vvmbetul.edu.in` administrator, sample notices, courses, faculty, and events. It prints a generated admin password on first creation. For repeatable local credentials, set `ADMIN_PASSWORD` in the ignored `.env` before seeding. Change the password and replace development settings before deployment.
When the development database is available, the backend also creates and prints a demo student account (`VVM-DEMO-001` / `DemoStudent123`). This account is development-only; never enable it in production.

The root `npm run dev` command starts the backend and waits for its health endpoint before starting or reusing the frontend. Run one side separately with `npm run dev:frontend` or `npm run dev:backend`. Vite proxies `/api` requests to port 5000.

## API endpoints

Unless marked public, the routes require `Authorization: Bearer <JWT>`. Admin routes additionally require the `admin` role. Responses use JSON with a `success` flag and data/message fields.

### Authentication

- `POST /api/auth/register` — create a student account and return a JWT session
- `POST /api/auth/login` — authenticate with student ID or email
- `GET /api/auth/me` — validate and refresh the current session
- `POST /api/auth/logout` — invalidate the current JWT
- `PATCH /api/auth/me` — update allowed student profile fields
- `POST /api/auth/change-password` — change password (invalidates prior sessions)
- `POST /api/auth/forgot-password` — request reset by email or student ID/mobile
- `POST /api/auth/reset-password` — reset using a single-use, expiring token

### Notices

- `GET /api/notices?page=&limit=&q=&category=` — public search, category filter, and pagination
- `POST /api/notices` — admin create
- `PUT /api/notices/:id` and `PATCH /api/notices/:id` — admin update
- `DELETE /api/notices/:id` — admin delete

### Admissions

- `POST /api/admissions` — public admission enquiry submission
- `GET /api/admissions/track/:reference?email=` — public status lookup
- `GET /api/admissions/admin?page=&limit=&status=&q=` — admin list
- `GET /api/admissions/admin/:id` — admin detail
- `PATCH /api/admissions/admin/:id/status` — admin status update

### Contact and Help Desk

- `POST /api/contact` — public ticket submission
- `GET /api/contact/track/:ticketId` — public ticket status lookup by ticket number
- `GET /api/contact/admin?page=&limit=&status=&q=` — admin ticket list
- `PATCH /api/contact/admin/:id/status` — admin resolve/close/update status

### Student portal

- `GET /api/student/profile`, `PATCH /api/student/profile` — own profile
- `GET /api/student/records` — own attendance, results, fees, and timetable records
- `GET /api/student/records/:type` — own records for `attendance`, `results`, `fees`, or `timetable`
- `GET /api/student/applications` — own admission enquiries and Help Desk tickets

### Content

- `GET /api/content/:type` — public published content, ordered by `order`
- `GET /api/content/:type/admin` — admin list, including unpublished items
- `POST /api/content/:type` — admin create
- `PUT /api/content/:type/:slug` — admin update
- `DELETE /api/content/:type/:slug` — admin delete

Supported content types include courses, faculty, events, gallery, facilities, clubs, testimonials, stats, milestones, values, departments, academic calendar, admission details, fees, FAQs, and social links.

### Chat and administration

- `POST /api/chat` — accepts `{ "messages": [{ "role": "user", "content": "..." }], "page": "/" }` and returns `{ "reply": "..." }`; uses configured AI when available, otherwise local college guidance and public notices
- `GET /api/admin/dashboard` — application, message, notice, and student counts
- `GET /api/admin/students?page=&limit=&q=` — admin student list
- `GET /api/admin/students/:id` — admin student profile
- `PATCH /api/admin/students/:id` — admin profile update
- `DELETE /api/admin/students/:id` — disable a student account
- `GET /api/admin/portal-records?page=&limit=&studentId=&type=` — admin portal records
- `POST /api/admin/portal-records` — admin create a student record
- `PATCH /api/admin/portal-records/:id` — admin update a student record
- `DELETE /api/admin/portal-records/:id` — admin delete a student record

## Other commands

```sh
npm run build
npm run lint
npm run test:backend
```

The frontend retains its existing static sample content as a fallback if the API is unavailable. Student passwords are bcrypt-hashed and never returned or stored in browser storage. Review the sample content and replace illustrative college details with verified information before production use. Configure the production MongoDB URI, random JWT secret, trusted client origin, SMTP, and any desired AI provider before deployment.
