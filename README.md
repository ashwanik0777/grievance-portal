# SmartCityFix - Grievance Portal

SmartCityFix is a Next.js-based civic grievance portal where citizens can report public issues, track resolution progress, and earn points through a gamified community system. The project also includes an admin control panel for managing reports, users, analytics, and platform settings.

## Table of Contents
- [Overview](#overview)
- [Core Features](#core-features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Application Routes](#application-routes)
- [API Endpoints](#api-endpoints)
- [Environment Variables](#environment-variables)
- [Getting Started](#getting-started)
- [Data Model (Collections)](#data-model-collections)
- [Scripts](#scripts)
- [Deployment Notes](#deployment-notes)
- [Known Implementation Notes](#known-implementation-notes)

## Overview
The portal is built for two user roles:
- **Citizen/User**: sign up, log in, submit grievance reports with image uploads, view profile, check leaderboard, and engage with mini-games.
- **Admin**: log in with admin credentials, monitor system metrics, manage reports and users, adjust settings, and view analytics.

## Core Features
- User authentication (signup/login/logout)
- Admin authentication (separate login flow)
- Report submission workflow with:
  - title, description, category
  - location (manual or browser geolocation)
  - image upload via Cloudinary
- User profile with points and report history
- Leaderboard based on user points
- Mini-games page with point-award integration
- Admin dashboard with system statistics
- Admin report moderation (status update/delete)
- Admin user management (role update/ban)
- Admin settings persistence

## Tech Stack
- **Framework**: Next.js 16 (App Router)
- **Language**: TypeScript
- **UI**: React 19, Tailwind CSS, Radix UI
- **Database**: MongoDB
- **File Storage**: Cloudinary
- **Auth Mechanism**: Cookie-based session indicators (`userId`, `userRole`, `session`)

## Project Structure

```text
grievance-portal/
├── app/                     # Next.js App Router pages and APIs
│   ├── api/                 # Route handlers (auth, reports, admin, cloudinary)
│   ├── admin/               # Admin dashboard pages
│   ├── dashboard/           # Legacy/admin dashboard-style page
│   ├── games/               # Gamification page
│   ├── leaderboard/         # Leaderboard page
│   ├── login/               # User/Admin login UI
│   ├── profile/             # User profile page
│   ├── report/              # Report submission page
│   └── signup/              # User registration page
├── components/              # Reusable React components
├── lib/                     # DB, auth helpers, cloudinary utility
├── scripts/                 # Migration/seed script
├── styles/                  # Global styles
└── types/                   # Shared TypeScript types
```

## Application Routes

### Public/User Routes
- `/` - Landing page
- `/signup` - User registration
- `/login` - User/Admin login selector
- `/report` - Submit grievance report (auth required)
- `/profile` - User profile and recent reports (auth required)
- `/leaderboard` - User ranking by points
- `/games` - Mini-games and points rewards

### Admin Routes
- `/admin/dashboard` - Admin overview and quick actions
- `/admin/reports` - Manage reports
- `/admin/users` - Manage users
- `/admin/categories` - Category management UI
- `/admin/settings` - System settings
- `/admin/analytics` - Analytics dashboard

## API Endpoints

### Authentication
- `POST /api/auth/signup` - Create user account
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - Logout (clears auth cookies)
- `GET /api/auth/me` - Get current authenticated user
- `POST /api/admin/login` - Admin login

### User & Reporting
- `GET /api/user/profile` - Get current user profile
- `GET /api/user/reports` - Health/info response
- `POST /api/user/reports` - Create report (cookie-authenticated)
- `POST /api/user/points` - Add points to user (games flow)
- `GET /api/leaderboard` - Get ranked users

### Report APIs
- `GET /api/reports` - List reports (in-memory mock route)
- `POST /api/reports` - Create report (in-memory mock route)
- `POST /api/reports/create` - Create DB-backed report and award points

### Admin APIs
- `GET /api/admin/stats` - Aggregate system stats
- `GET /api/admin/reports` - List all reports (admin only)
- `PUT /api/admin/reports` - Update report status (admin only)
- `DELETE /api/admin/reports` - Delete report (admin only)
- `GET /api/admin/users` - List users (admin only)
- `PUT /api/admin/users` - Update user role/status (admin only)
- `GET /api/admin/settings` - Get settings (admin only)
- `POST /api/admin/settings` - Save settings (admin only)

### Cloudinary
- `GET /api/cloudinary/sign` - Generate upload signature metadata
- `POST /api/cloudinary/upload` - Upload base64 image via server

## Environment Variables
Create a `.env.local` file in the project root with:

```env
# MongoDB
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster>/<database>

# Cloudinary
NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME=<your_cloud_name>
CLOUDINARY_API_KEY=<your_api_key>
CLOUDINARY_API_SECRET=<your_api_secret>

# Admin login
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=strong-admin-password
```

## Getting Started

### 1) Install dependencies
```bash
npm install
```

### 2) Configure environment variables
Create `.env.local` as shown above.

### 3) Run development server
```bash
npm run dev
```

### 4) Open in browser
- App: `http://localhost:3000`

## Data Model (Collections)
The project uses the following MongoDB collections:
- `users`
- `reports`
- `points_history` / `pointsHistory` (both appear in different routes)
- `settings`
- `categories` (used by migration script)

## Scripts
Available npm scripts:
- `npm run dev` - Start local development server
- `npm run build` - Create production build
- `npm run start` - Start production server
- `npm run lint` - Run ESLint

Migration utility:
- `/scripts/migrate-data.ts` seeds collections, indexes, demo users, and categories.

## Deployment Notes
- Ensure MongoDB and Cloudinary credentials are configured in environment variables.
- In production, cookies are configured with secure mode when `NODE_ENV=production`.
- Review and align auth/session cookie strategy before production hardening.

## Known Implementation Notes
- Some routes use different report/points patterns (`/api/reports`, `/api/reports/create`, `/api/user/reports`) and may need consolidation.
- `lib/mongodb.ts` currently uses a fixed connection string and DB name constants; align this with environment-based configuration for production readiness.
- Collection naming differs in places (`points_history` vs `pointsHistory`) and should be standardized.
