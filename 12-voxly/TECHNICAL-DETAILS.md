# Voxly — Creator Studio — Technical Details

## Technology Stack

- **Mobile:** Expo ~56 + React Native 0.85.3 + Expo Router
- **Web:** Next.js 16.2.9 + React 19.2.4 + Tailwind CSS v4
- **Monorepo:** Turborepo
- **Shared packages:** API client, React Query hooks, Zustand stores, shared UI components
- **Backend:** Node 20 + Express + TypeScript
- **Database:** PostgreSQL via Supabase + Prisma
- **Queue/cache:** Redis + BullMQ
- **AI:** Anthropic SDK, server-side
- **Auth:** JWT access/refresh + bcryptjs
- **Push:** Firebase Admin SDK + Expo Notifications
- **Billing:** Google Play billing integration

## Architecture / Implementation

The project is a Turborepo monorepo with separate mobile and web applications plus a standalone Node/Express backend. Shared packages provide API client logic, React Query hooks, Zustand stores, types and reusable UI components. The backend uses PostgreSQL/Supabase, Prisma, Redis/BullMQ and server-side Anthropic SDK integration.

## Challenges & Solutions

Cross-platform consistency and keeping AI credentials server-side are central architectural concerns. The project also pins newer framework versions, requiring version-specific documentation and installed-package references during development.

## Public Portfolio Boundary

The public portfolio should document the product, architecture, technology choices, and developer contribution without publishing the private source repository or sensitive configuration.
