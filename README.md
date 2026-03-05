Last updated: 3/5/2026

# CivicKit

CivicKit is an open source civic engagement platform where users can report local issues, browse nearby reports, and organize community action.

## Project Status

In development (Capstone II, Spring 2026).

## Team

- Briana Huelsman (Project Lead)
- Erin Kelley
- Leah Bragg

## Short Project Summary

This repository contains:
- A Node.js + Express backend API with Prisma and PostgreSQL/PostGIS.
- A React Native (Expo) mobile app for issue reporting and browsing.
- A planned web dashboard (not yet implemented in this repository).
- Documentation for setup, contribution workflow, security, and user flows.

## Tech Stack

- Mobile: React Native, Expo, TypeScript
- Backend: Node.js, Express, TypeScript, Prisma
- Database: PostgreSQL + PostGIS (via Docker)
- Media: Cloudinary
- Auth: JWT-based auth flow

## Required Dependencies

Install these before running the project:

- Node.js 18+ (Node 20 LTS recommended)
- npm
- Docker Desktop (for the backend database container)
- Git
- Expo Go app (for testing on a physical mobile device)
- `jq` (required if you use `mobile/startMac.sh` or `mobile/startWin.sh`)

## Environment Variables (Backend)

Create `backend/.env` from `backend/.env.example`:

```bash
cp backend/.env.example backend/.env
```

Required keys:

```env
PG_USER=postgres
DATABASE_URL="postgresql://postgres:password@localhost:5432/civickit"
JWT_SECRET="your-super-secret-jwt-key-change-this"
CLOUDINARY_CLOUD_NAME="your-cloud-name"
CLOUDINARY_API_KEY="your-api-key"
CLOUDINARY_API_SECRET="your-api-secret"
PORT=3000
```

## Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/oss-slu/civickit.git
cd civickit
```

### 2. Backend setup and run

```bash
cd backend
cp .env.example .env
npm install
npm run db:setup
npm run dev
```

Backend default URL: `http://localhost:3000`

### 3. Mobile setup and run

```bash
cd mobile
npm install
```

Run with helper scripts:

```bash
chmod +x startMac.sh startWin.sh
./startMac.sh ip
```

or

```bash
./startMac.sh localhost
```

You can also run Expo directly:

```bash
npm run start
```

## Scripts

### Backend (`backend/package.json`)

- `npm run dev`: Start backend in watch mode
- `npm run build`: TypeScript build to `dist/`
- `npm run start`: Run built backend
- `npm run test`: Run tests (Vitest)
- `npm run test:integration`: Run integration tests
- `npm run db:setup`: Start DB container + Prisma push + Prisma client generate
- `npm run db:up`: Start DB container
- `npm run db:down`: Stop DB container
- `npm run db:studio`: Open Prisma Studio

### Mobile (`mobile/package.json`)

- `npm run start`: Start Expo development server
- `npm run android`: Run Android app
- `npm run ios`: Run iOS app
- `npm run web`: Run Expo web mode

## Repository Structure

```text
civickit/
├── backend/
│   ├── docker-compose.yml        # PostGIS/PostgreSQL local DB container
│   ├── prisma/
│   │   ├── schema.prisma         # Data model + enums
│   │   └── migrations/
│   ├── src/
│   │   ├── controllers/          # Request handlers
│   │   ├── middleware/           # Auth/upload middleware
│   │   ├── repositories/         # DB access layer
│   │   ├── routes/               # Express route definitions
│   │   ├── services/             # Business logic
│   │   ├── types/                # Shared TS types
│   │   ├── utils/                # Helpers (Cloudinary, etc.)
│   │   └── server.ts             # API entry point
│   └── package.json
├── mobile/
│   ├── assets/                   # App assets
│   ├── src/
│   │   ├── components/           # Reusable UI components
│   │   ├── config/               # Environment config
│   │   ├── screens/              # App screens
│   │   └── types/                # Mobile TS types
│   ├── App.tsx                   # Mobile app root
│   ├── startMac.sh               # Sets env.local.json + starts Expo (macOS)
│   ├── startWin.sh               # Sets env.local.json + starts Expo (Windows)
│   └── package.json
├── docs/
│   ├── CONTRIBUTING.md
│   ├── REPOSITORY_STRUCTURE.md
│   ├── SECURITY.md
│   ├── SETUP.md
│   └── USER_FLOWS.md
├── .github/workflows/
│   └── backend.yml
└── README.md
```

## Documentation

- [Setup Guide](docs/SETUP.md)
- [Repository Structure](docs/REPOSITORY_STRUCTURE.md)
- [User Flows](docs/USER_FLOWS.md)
- [Contributing](docs/CONTRIBUTING.md)
- [Security](docs/SECURITY.md)

## License

MIT License
