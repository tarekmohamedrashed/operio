# Operio | أوبريو

Bilingual (Arabic/English) web app for tracking contracting operations across departments, from technical approval to financial award.

**Live demo:** [operio-ebon.vercel.app](https://operio-ebon.vercel.app)

> The demo runs on free hosting, so the first load may take a few seconds. Demo accounts are listed below.

> **Note:** This is a training/portfolio project built with demo data. It is not affiliated with or endorsed by any government body. Names and logos are used for demonstration purposes only.

## Screenshots

| Login | Dashboard |
|---|---|
| ![Login](docs/screenshot-login.png) | ![Dashboard](docs/screenshot-dashboard.png) |

![Operation details](docs/screenshot-operation.png)

## Features

- Track contracting operations through defined stages, from technical approval to financial award
- Role-based access (super admin, sector manager and more)
- Arabic and English interface with RTL support, plus dark mode
- Alerts driven by stage timing rules
- Funding tranches and financial adjustments
- Audit log of changes
- Report export (Word / Excel)

## Tech Stack

- **Framework:** Next.js (App Router), React, TypeScript
- **Database:** PostgreSQL with Prisma ORM
- **Styling:** Tailwind CSS
- **Auth:** JWT sessions, bcrypt password hashing
- **Testing:** Node test runner (via tsx)

## Demo Accounts

After seeding the database, sign in with one of the demo accounts. All of them share the same password.

| Role | Email |
|---|---|
| Sector super admin | `admin@operio.local` |
| Sector manager | `sector@operio.local` |

**Password:** `Operio@2026`

More demo accounts are listed on the login page.

## Getting Started

**Requirements:** Node.js 22.12+ and a PostgreSQL database (a free [Neon](https://neon.com) project works well).

```bash
git clone https://github.com/tarekmohamedrashed/operio.git
cd operio
npm install
```

Create a `.env` file in the project root (you can copy `.env.example`) and set your own values:

```
DATABASE_URL=postgresql://user:password@host/dbname?sslmode=require
AUTH_SECRET=a-long-random-string
```

Create the tables, add demo data, and start the app:

```bash
npm run db:setup
npm run dev
```

Open http://localhost:3000 and sign in with a demo account.

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Generate Prisma client and build for production |
| `npm run db:setup` | Push the schema and seed demo data |
| `npm test` | Run unit tests |

## Documentation

- [Database ERD](docs/operio_erd.mermaid)
- [QA roles checklist](docs/qa-roles-checklist.md)

## Deployment

Designed to run on Vercel with a hosted PostgreSQL database such as Neon. Set `DATABASE_URL` and `AUTH_SECRET` as environment variables.

## Author

**Tarek Rashed**, Front-End Developer  
[LinkedIn](https://www.linkedin.com/in/tarek-rashed-3258582aa/) · [GitHub](https://github.com/tarekmohamedrashed)
