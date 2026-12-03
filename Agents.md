# Project Context: School Management System (SMS)

## Tech Stack
- **Frontend:** Next.js (App Router), TypeScript, Tailwind CSS, Shadcn UI
- **Backend/API:** Next.js Server Actions & REST API routes
- **Database:** PostgreSQL with Prisma ORM
- **Auth & RBAC:** Auth.js (NextAuth) with Role-Based Access Control

## User Roles & Permissions
1. **SUPER_ADMIN / PRINCIPAL:** Full CRUD across all modules, financial reports, system settings.
2. **TEACHER:** View assigned classes, mark daily attendance, enter exam grades, view student profiles (read-only).
3. **STUDENT:** View own timetable, attendance record, grades, and notices.
4. **PARENT:** View linked children's attendance, grades, fee invoices, and pay fees.

## Core Modules
- **Academics:** Academic years, classes/sections, subjects, timetable scheduler.
- **People:** Student admissions, teacher profiles, parent-student linking.
- **Operations:** Daily attendance tracking, exam & report card generator.
- **Finance:** Fee structures, invoice generation, payment receipts.

## Coding Conventions
- Use strict TypeScript; avoid `any`.
- Validate all inputs on both client and server using `zod`.
- Keep database queries inside `/src/services/`—never call Prisma directly inside UI components.
- Always use server-side session checks before executing mutations.


# Strict Guardrails

## Data Privacy & Security (Critical)
- **Zero PII Exposure:** Never log student names, addresses, grades, or parent phone numbers to the console or error trackers.
- **Authorization First:** Every Server Action and API route MUST verify the user's session and role before querying or mutating data. A Teacher must NEVER be able to query another teacher's unassigned class data.
- **No Hardcoded Secrets:** Never write API keys, database URLs, or JWT secrets into source files. Always reference `process.env`.

## Database & Destructive Actions
- **No Destructive Commands:** Never run `prisma migrate reset`, `prisma db push --force-reset`, or `rm -rf` without explicit user confirmation.
- **Soft Deletes Only:** Never permanently `DELETE` student, fee, or attendance records. Use an `isActive: boolean` or `deletedAt: DateTime?` flag for audit trails.
- **Financial Precision:** Store all currency/fee amounts as integers (in cents/paise) or Prisma `Decimal`—never use floating-point numbers (`Float`).

## Execution Discipline
- Do not install new npm packages unless necessary; check `package.json` first.
- Run `npm run typecheck` and `npm run lint` after completing any feature module.

