# 🚛 Fleet Flow

<div align="center">

![Fleet Flow Banner](https://img.shields.io/badge/Fleet%20Flow-Fleet%20Management%20Platform-blue?style=for-the-badge&logo=truck&logoColor=white)

[![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=flat-square&logo=typescript)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-5.x-646CFF?style=flat-square&logo=vite)](https://vitejs.dev/)
[![Supabase](https://img.shields.io/badge/Supabase-Backend-3ECF8E?style=flat-square&logo=supabase)](https://supabase.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3.x-06B6D4?style=flat-square&logo=tailwindcss)](https://tailwindcss.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

**Fleet Flow** is a modern, full-stack fleet management platform built for operations teams who need complete visibility and control over their vehicle fleets, drivers, trips, maintenance, and expenses — all in one place.

[🚀 Features](#-features) · [🛠️ Tech Stack](#️-tech-stack) · [⚡ Quick Start](#-quick-start) · [🗺️ Architecture](#️-architecture) · [📸 Screenshots](#-screenshots) · [🤝 Contributing](#-contributing)

</div>

---

## 🌟 Features

### 📊 Dashboard & Analytics
- **Real-time KPI Cards** – Animated counters for active vehicles, on-trip drivers, fuel costs, and fleet health at a glance
- **AI Fleet Insights** – One-click AI-powered analysis of your entire fleet, returning a health score (0–100), actionable alerts, data-driven insights, and a top recommendation
- **Live Fleet Map** – Interactive Leaflet map showing real-time GPS positions of every vehicle, color-coded by status
- **GPS Simulation Mode** – Simulate vehicle movement on the map (vehicles update every 5 seconds) for demos and testing
- **Performance Charts** – Recharts-powered visualisations for fuel efficiency, cost trends, and fleet utilisation

### 🚗 Vehicle Management
- Add, edit, and archive vehicles with full spec sheets (make, model, year, VIN, license plate)
- Vehicle status tracking: `Available`, `On Trip`, `In Shop`, `Out of Service`
- Attach vehicles to drivers and trips seamlessly

### 🧑‍✈️ Driver Management
- Full driver profiles with license details, contact info, and assigned vehicle
- Document expiry tracking (license renewals, certifications)
- Driver performance scoring based on trip data

### 🗺️ Trip Tracking
- Log trips with origin, destination, distance (km), and duration
- Associate each trip with a vehicle and driver
- View historical trip data and export records

### 🛡️ Geofencing
- Define circular geofence zones on the live map
- Configure per-zone enter/exit alerts
- Real-time geofence breach notifications via toast alerts
- Full event log of all geofence crossings stored in Supabase

### 💰 Expense Logging
- Categorised expense tracking: fuel, tolls, repairs, and miscellaneous
- Link expenses to specific trips or vehicles
- Monthly cost summaries and trend analysis

### 🛠️ Maintenance Scheduling
- Log and schedule maintenance tasks (oil changes, tyre rotations, inspections)
- Set due dates and mark tasks complete
- Proactive alerts for upcoming or overdue maintenance

### 📈 Performance Analytics
- Deep-dive charts: fuel consumption per vehicle, cost per km, driver scores
- Filterable date ranges and vehicle/driver selectors
- Exportable data tables

### 🏆 Leaderboard
- Gamified driver performance leaderboard
- Rankings based on fuel efficiency, trip completion rate, and safety score
- Encourages healthy competition and improved driver behaviour

### 👥 User Management & RBAC
- Role-based access control: **Manager** and **Driver** roles
- Managers can access Maintenance, Expenses, Analytics, and User Management
- Route-level guards (`RoleGate`) enforce permissions across the app
- Supabase Auth with email/password, forgot-password, and reset-password flows

### 🔔 Real-time Notifications
- Live in-app notifications powered by Supabase Realtime subscriptions
- Instant alerts for geofence breaches, maintenance reminders, and system events

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Frontend Framework** | [React 18](https://reactjs.org/) + [TypeScript 5](https://www.typescriptlang.org/) |
| **Build Tool** | [Vite 5](https://vitejs.dev/) with SWC plugin |
| **Styling** | [Tailwind CSS 3](https://tailwindcss.com/) + [shadcn/ui](https://ui.shadcn.com/) (Radix UI primitives) |
| **Animations** | [Framer Motion 12](https://www.framer.com/motion/) |
| **Mapping** | [Leaflet 1.9](https://leafletjs.com/) + OpenStreetMap tiles |
| **Charts** | [Recharts 2](https://recharts.org/) |
| **Backend / DB** | [Supabase](https://supabase.com/) (PostgreSQL, Auth, Realtime, Storage, Edge Functions) |
| **State & Fetching** | [TanStack Query v5](https://tanstack.com/query/latest) |
| **Routing** | [React Router v6](https://reactrouter.com/) |
| **Forms** | [React Hook Form](https://react-hook-form.com/) + [Zod](https://zod.dev/) |
| **Icons** | [Lucide React](https://lucide.dev/) |
| **Testing** | [Vitest](https://vitest.dev/) + [Testing Library](https://testing-library.com/) |
| **Linting** | ESLint 9 + typescript-eslint |
| **Deployment** | [Vercel](https://vercel.com/) (see `vercel.json`) |

---

## 🗺️ Architecture

```
Fleet Flow
├── src/
│   ├── pages/           # Route-level page components
│   │   ├── Dashboard.tsx
│   │   ├── Vehicles.tsx
│   │   ├── Drivers.tsx
│   │   ├── Trips.tsx
│   │   ├── Performance.tsx
│   │   ├── Maintenance.tsx
│   │   ├── Expenses.tsx
│   │   ├── Analytics.tsx
│   │   ├── Leaderboard.tsx
│   │   ├── UserManagement.tsx
│   │   ├── Login.tsx
│   │   ├── ForgotPassword.tsx
│   │   └── ResetPassword.tsx
│   ├── components/      # Shared UI components
│   │   ├── AIInsightsWidget.tsx   # AI-powered fleet health analysis
│   │   ├── FleetMap.tsx           # Live Leaflet map + geofencing
│   │   ├── AppSidebar.tsx         # Collapsible navigation sidebar
│   │   ├── KPICard.tsx            # Animated metric cards
│   │   ├── RealtimeNotifications  # Supabase Realtime listener
│   │   ├── RoleGate.tsx           # RBAC route guard
│   │   ├── ThemeToggle.tsx        # Light / Dark mode toggle
│   │   └── modals/                # CRUD dialogs (Add/Edit/Delete)
│   ├── hooks/           # Custom React hooks
│   │   ├── useFleetData.ts        # Vehicles, trips, drivers queries
│   │   ├── useGeofences.ts        # Geofence CRUD + event logging
│   │   ├── useVehicleLocations.ts # Real-time GPS location subscriptions
│   │   └── useUserRole.ts         # Role resolution from Supabase profile
│   ├── contexts/
│   │   └── AuthContext.tsx        # Authentication state provider
│   ├── integrations/
│   │   └── supabase/              # Auto-generated Supabase client & types
│   └── lib/
│       └── utils.ts               # cn() helper and shared utilities
├── supabase/
│   ├── functions/
│   │   └── fleet-insights/        # Edge Function: AI fleet health analysis
│   └── migrations/                # 11 incremental SQL migration files
└── public/                        # Static assets
```

### Data Flow

```
Browser ──► React (TanStack Query) ──► Supabase JS Client
                                            │
                               ┌────────────┼────────────┐
                               ▼            ▼            ▼
                          PostgreSQL   Realtime     Edge Functions
                          (CRUD data)  (live GPS,   (AI insights via
                                       notifications) Gemini/OpenAI)
```

---

## ⚡ Quick Start

### Prerequisites

- **Node.js** v18 or higher ([download](https://nodejs.org/))
- **npm** v9+ or **bun** (bun.lockb is included)
- A free [Supabase](https://supabase.com/) project

### 1. Clone the Repository

```bash
git clone https://github.com/chetan2835/Fleet-Flow.git
cd Fleet-Flow
```

### 2. Install Dependencies

```bash
npm install
# or, if you prefer bun:
bun install
```

### 3. Configure Environment Variables

Create a `.env` file in the project root:

```env
VITE_SUPABASE_URL=https://<your-project-ref>.supabase.co
VITE_SUPABASE_ANON_KEY=<your-supabase-anon-key>
```

> **Where to find these values:**  
> Supabase Dashboard → Your Project → Project Settings → API → `URL` and `anon` / `public` key.

### 4. Apply Database Migrations

Using the [Supabase CLI](https://supabase.com/docs/guides/cli):

```bash
supabase login
supabase link --project-ref <your-project-ref>
supabase db push
```

This applies all 11 migration files located in `supabase/migrations/` and sets up:
- `vehicles`, `drivers`, `trips`, `expenses`, `maintenance_tasks` tables
- `vehicle_locations` (real-time GPS positions)
- `geofences` and `geofence_events` tables
- `profiles` and `user_roles` for RBAC
- Row Level Security (RLS) policies

### 5. Deploy Edge Functions *(optional — for AI Insights)*

```bash
supabase functions deploy fleet-insights
```

> The `fleet-insights` edge function calls an AI API (e.g., Google Gemini or OpenAI) to analyse fleet data and return health scores and recommendations. Set any required AI API keys as Supabase secrets:
> ```bash
> supabase secrets set GEMINI_API_KEY=<your-key>
> ```

### 6. Run the Development Server

```bash
npm run dev
```

Open [http://localhost:8080](http://localhost:8080) in your browser.

---

## 📜 Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the Vite dev server with HMR |
| `npm run build` | Build optimised production bundle to `dist/` |
| `npm run build:dev` | Build in development mode |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint across all source files |
| `npm run test` | Run the Vitest test suite once |
| `npm run test:watch` | Run tests in interactive watch mode |

---

## 🚀 Deployment

### Vercel (Recommended)

The project includes a `vercel.json` config for single-page app routing. Deploy in one click:

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/chetan2835/Fleet-Flow)

Set the following environment variables in your Vercel project settings:
- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY`

### Other Platforms

Build the static bundle and serve the `dist/` directory from any static host (Netlify, GitHub Pages, AWS S3 + CloudFront, etc.):

```bash
npm run build
```

---

## 🗃️ Database Schema (Overview)

| Table | Description |
|---|---|
| `profiles` | User profiles linked to Supabase Auth |
| `user_roles` | Role assignments (`manager` / `driver`) |
| `vehicles` | Fleet vehicle records with status |
| `drivers` | Driver profiles and licence details |
| `trips` | Trip logs (origin, destination, distance, cost) |
| `expenses` | Categorised expense entries |
| `maintenance_tasks` | Scheduled and completed maintenance records |
| `vehicle_locations` | Real-time GPS coordinates per vehicle |
| `geofences` | Circular geofence zone definitions |
| `geofence_events` | Log of all geofence enter/exit events |

All tables are protected by **Row Level Security (RLS)** policies that scope data access to authenticated users and their assigned roles.

---

## 🔐 Authentication & Roles

| Role | Access |
|---|---|
| **Manager** | Full access — Dashboard, Vehicles, Drivers, Trips, Performance, Maintenance, Expenses, Analytics, Leaderboard, User Management |
| **Driver** | Restricted access — Dashboard, Vehicles, Drivers, Trips, Performance, Leaderboard |

Auth flows supported:
- Email / password login
- Forgot password (sends reset email via Supabase Auth)
- Password reset (token-based, `/reset-password` route)

---

## 🤝 Contributing

Contributions, issues and feature requests are welcome!

1. **Fork** this repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m 'feat: add amazing feature'`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a **Pull Request**

Please follow the existing code style (ESLint + TypeScript strict mode) and add tests for new features where applicable.

---

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

---

<div align="center">

Made with ❤️ using React, Supabase & Vite

⭐ **Star this repo if you find it useful!** ⭐

</div>
