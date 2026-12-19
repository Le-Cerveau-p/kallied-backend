# K-Allied API

K-Allied API is a modular backend for an operations and project-management platform, with authenticated workflows for clients, staff, administrators, projects, procurement, notifications, chat, audit history, document storage, and invoices.

## Highlights

- JWT authentication with role-based authorization
- Client, staff, user, company, and admin management
- Project tracking, assignments, updates, and documents
- Procurement approval/rejection workflows
- Real-time chat through Socket.IO
- Notifications, audit logging, S3-compatible storage, PDF generation, and email

## Stack

NestJS 11 · TypeScript · Prisma · PostgreSQL · Socket.IO · JWT/Passport · AWS S3 SDK · Nodemailer · Jest

## Run locally

```bash
npm install
npx prisma generate
npm run start:dev
```

Configure database, JWT, storage, mail, and application settings in a local `.env` file. Use `npm run build`, `npm test`, `npm run test:e2e`, and `npm run test:cov` for verification.

Feature modules live under `src/`, with shared storage, mail, PDF, and Prisma services in supporting modules.
