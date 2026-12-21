# Music Distributor SaaS

## Live Demo
[https://music-distributor-saas.vercel.app/](https://music-distributor-saas.vercel.app/)

---

A full-stack music distribution platform inspired by tools like DistroKid.

Built with modern SaaS architecture using:

- Next.js (App Router)
- TypeScript
- Tailwind CSS
- Supabase (Auth + PostgreSQL)
- Recharts (dashboard charts)
- Prisma (schema + migrations drafted; not yet wired into the app)

---

## Overview

Music Distributor is a secure web application where artists can:

- Authenticate securely
- View a streaming analytics dashboard
- Manage account settings
- Prepare releases for distribution
- Explore simulated earnings and platform growth (dashboard uses sample data)

This project demonstrates real-world SaaS engineering patterns including authentication flows, database modeling, and protected routes.

---

## Architecture

**Frontend**
- React Server + Client Components
- Shared layout architecture
- Reusable UI system

**Backend**
- Supabase Auth (email/password sign-up, email verification, password reset)
- Supabase Postgres, queried with the Supabase client (`profiles`, `user_settings`)
- Session cookies handled by `@supabase/ssr`, refreshed in Next.js middleware
- Server-side auth checks on the Profile and Settings pages

---

## Security

- Auth validated on the server with `supabase.auth.getUser()`
- Email links exchanged for a session in server route handlers (`/auth/confirm`, `/auth/reset`)
- Secrets kept in environment variables, never committed
- Client-side throttling on sign-up, resend and reset requests

---

## Future Improvements

- Real file upload pipeline (upload flow currently saves a draft in the browser)
- Wire Prisma in as the typed data layer for releases and settings
- Protect every app route in middleware
- Stripe payouts
- Role-based access control
- Real analytics integration

---

## Screenshots

<img width="1440" height="778" alt="dashboard-preview" src="https://github.com/user-attachments/assets/54d47f32-8121-4bfe-bad5-df1af27607d3" />


