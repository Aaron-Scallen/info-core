# InfoCore

**InfoCore** is a full-stack law enforcement resource management platform built to give agencies real-time visibility into their personnel, equipment, and daily operations — all from a single, role-aware web interface.

This project was built as a showcase of AI-assisted ("vibe coded") development, demonstrating how modern tooling can be used to rapidly design, build, and ship a production-grade application across the full stack.

---

## What It Does

Managing a law enforcement agency involves tracking a lot of moving pieces — officers, vehicles, body cameras, shift assignments, absences, and more. InfoCore centralizes all of that into one dashboard with granular access control so the right people see and do the right things.

### Core Features

**Personnel Management**
Create and maintain officer and employee records, including badge numbers, position IDs, photo URLs, and date of birth. Each employee can be linked to their assigned vehicle, bodycam, cell phone, and patrol location.

**Equipment & Asset Tracking**
Track the department's full inventory of police vehicles, body cameras, and cell phones. View what's assigned, what's unassigned, and drill into the details of any asset.

**Shift Roster**
Build and manage daily patrol rosters across A, B, and C shifts. Log patrol zones, vehicle assignments, key handoffs, and pass-along notes — all tied to a supervisor and a specific date.

**Assignment Management**
Define and update patrol assignments and location designations. Officers are linked to assignments, making it easy to see who is where.

**Absence Tracking**
Log and manage absences with covering officer information, notes, and timestamps. Dispatch and supervisors can create and update entries; only supervisors and above can delete them.

**Emergency Alerts**
Dispatch and command staff can trigger emergency alerts with priority levels (LOW, MEDIUM, HIGH, CRITICAL), a location, and a description. Alerts can be cancelled and the history is preserved.

**Role-Based Access Control**
Access is enforced at the API level using four role tiers:

| Role | Access |
|---|---|
| `officer` | Read-only: vehicles, assignments, bodycams, cell phones, absences |
| `dispatch` | All reads + create/update absences + emergency alerts |
| `supervisor` | All reads + create/update most resources + delete absences |
| `command_staff` | Full access including user management, reports, and all deletes |

**User Management & Reporting**
Command staff can manage system users, assign roles, and link accounts to employee records. A reports section provides CSV exports and printable command-staff views.

---

## Tech Stack

### Frontend
- **Next.js 16** with the App Router
- **React 19**
- **TypeScript**
- **Tailwind CSS v4**
- **SWR** for data fetching
- **lucide-react** for icons
- **next-themes** for dark mode support

### Backend
- **Node.js + Express 5**
- **TypeScript**
- **Drizzle ORM** with `drizzle-kit` for schema management and migrations
- **PostgreSQL** (local) / **Neon** (serverless cloud)
- **JWT** for stateless authentication
- **bcrypt** for password hashing

---

## Repository Structure

```
info-core-2/
├── client/     # Next.js frontend (App Router)
│   └── app/dashboard/
│       ├── employees/
│       ├── vehicles/
│       ├── bodycams/
│       ├── cellphones/
│       ├── assignments/
│       ├── absences/
│       ├── shift-roster/
│       ├── alerts/
│       ├── users/
│       └── reports/
└── server/     # Express API + Drizzle ORM
    ├── src/
    │   ├── controllers/
    │   ├── routes/
    │   ├── middleware/
    │   └── db/
    ├── drizzle/        # Migration files
    └── scripts/        # DB seed, export, import, reset utilities
```

---

## Running Locally

The project runs as two separate apps. Start the backend first, then the frontend.

**1. Install dependencies**
```bash
# In /server
npm install

# In /client
npm install
```

**2. Configure the backend**

Create a `.env` file in `/server`:
```env
DATABASE_URL=your_postgres_or_neon_connection_string
JWT_SECRET=your_secret_key
FRONTEND_URL=http://localhost:3000
```

**3. Push the database schema**
```bash
cd server
npx drizzle-kit push
```

**4. Seed demo users (optional)**
```bash
npx tsx scripts/seed-demo-users.ts
```

**5. Start both apps**
```bash
# Terminal 1 — backend on :3001
cd server && npm run dev

# Terminal 2 — frontend on :3000
cd client && npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Additional Documentation

The `/server` directory contains supporting docs:

- [`API_DOCUMENTATION.md`](server/API_DOCUMENTATION.md) — Full endpoint reference with request/response shapes
- [`CRUD_ROUTES_README.md`](server/CRUD_ROUTES_README.md) — CRUD implementation notes
- [`NEON_MIGRATION_GUIDE.md`](server/NEON_MIGRATION_GUIDE.md) — Guide for migrating to Neon serverless Postgres
- [`test-requests.http`](server/test-requests.http) — Sample HTTP requests for manual API testing

---

## Troubleshooting

- **Invalid credentials on demo login** — reseed demo users: `npx tsx scripts/seed-demo-users.ts`
- **Database connection error** — verify `DATABASE_URL` is set and your database is reachable
- **CORS errors** — confirm `FRONTEND_URL` in your `.env` matches your frontend origin exactly

---

## License

No license is currently defined. Add one before any public distribution.
