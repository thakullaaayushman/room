# RoomKhoj Nepal

A modern, production-ready room rental marketplace for Nepal — find and list rooms, flats, PG accommodations, and apartments across Kathmandu, Pokhara, and beyond.

## Tech Stack

- **Frontend:** Next.js 15, React, TypeScript, Tailwind CSS, ShadCN UI
- **Backend:** Next.js API Routes, PostgreSQL, Prisma ORM
- **Auth:** JWT with HTTP-only cookies

## Features

- Browse and search listings with filters (city, type, price, bedrooms)
- User registration with tenant/landlord roles
- Create and manage property listings
- Booking requests with landlord approval workflow
- Favorites / saved listings
- Reviews and ratings
- Fully responsive design
- Nepal-specific: NPR pricing, major cities and areas

## Getting Started

### Prerequisites

- Node.js 18+
- PostgreSQL database

### Setup

1. **Install dependencies**

```bash
npm install
```

2. **Configure environment**

```bash
cp .env.example .env
```

Edit `.env` with your PostgreSQL connection string and a secure JWT secret:

```
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/roomkhoj_nepal?schema=public"
JWT_SECRET="your-secure-random-string"
```

3. **Set up the database**

```bash
npx prisma migrate dev --name init
npx prisma db seed
```

4. **Run the development server**

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Demo Accounts

After seeding, use these accounts (password: `password123`):

| Role     | Email            |
|----------|------------------|
| Landlord | ram@example.com  |
| Landlord | sita@example.com |
| Tenant   | hari@example.com |

## Project Structure

```
src/
├── app/                  # Next.js App Router pages & API routes
│   ├── api/              # REST API endpoints
│   ├── listings/         # Browse, detail, create listing
│   ├── dashboard/        # User dashboard
│   └── ...
├── components/           # React components
│   ├── ui/               # ShadCN UI primitives
│   ├── layout/           # Header, footer
│   ├── listings/       # Listing-specific components
│   └── home/             # Homepage sections
└── lib/                  # Utilities, auth, Prisma client
prisma/
├── schema.prisma         # Database schema
└── seed.ts               # Sample data
```

## API Endpoints

| Method | Endpoint              | Description              |
|--------|-----------------------|--------------------------|
| POST   | /api/auth/register    | Create account           |
| POST   | /api/auth/login       | Log in                   |
| POST   | /api/auth/logout      | Log out                  |
| GET    | /api/auth/me          | Current user             |
| GET    | /api/listings         | Search listings          |
| POST   | /api/listings         | Create listing           |
| GET    | /api/listings/:id     | Listing detail           |
| POST   | /api/bookings         | Create booking request   |
| GET    | /api/favorites        | Get saved listings       |
| POST   | /api/reviews          | Submit review            |

## Scripts

```bash
npm run dev          # Start dev server
npm run build        # Production build
npm run start        # Start production server
npm run lint         # Run ESLint
npm run db:migrate   # Run Prisma migrations
npm run db:seed      # Seed sample data
npm run db:studio    # Open Prisma Studio
```

## License

MIT
