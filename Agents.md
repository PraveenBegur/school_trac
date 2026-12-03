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
