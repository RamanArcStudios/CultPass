## Quick orientation for AI coding agents

This repo is an Expo (React Native) app with a small Express backend. Be concise and make edits that follow existing patterns in the codebase. Reference the files named below when you need to understand behavior or extend features.

- Architecture (big picture)
  - Frontend: `app/` (expo-router pages + platform-specific web assets). UI components live in `components/`.
  - Backend: `server/` (Express app). Entry: `server/index.ts`. Routes: `server/routes.ts`.
  - Database: Drizzle + Postgres. Schema & types: `shared/schema.ts`. Storage abstraction used by routes: `server/storage.ts`.
  - Types/data constants used by UI: `lib/data.ts`.
  - Static web landing & Expo manifests: `static-build/` produced by `scripts/build.js` and served by `server/index.ts` using `server/templates/landing-page.html`.

- Key workflows / commands
  - Start backend in dev: npm run server:dev  (uses `tsx server/index.ts`). Ensure env: DATABASE_URL, SESSION_SECRET, REPLIT_DOMAINS / REPLIT_DEV_DOMAIN when relevant.
  - Start Expo dev (local): npm run expo:dev  (sets REPLIT_* env and runs `npx expo start --localhost`).
  - Build static Expo web bundle: npm run expo:static:build then static output is placed in `static-build/` and served by Express.
  - Build server for production: npm run server:build then npm run server:prod
  - Apply DB migrations from schema: npm run db:push (drizzle-kit).
  - Lint: npm run lint (or npm run lint:fix).

- Project-specific conventions
  - API endpoints: client calls `/api/*` routes; server distinguishes `/api` vs static web routes in `server/index.ts`.
  - Sessions: `express-session` + `connect-pg-simple` storing session in Postgres. Session user id available at `req.session.userId` (see `server/routes.ts`).
  - Stripe: `stripe-replit-sync` is used; Stripe webhook expects raw body and signature (see `server/index.ts` and `/api/stripe/webhook`). Use the existing `WebhookHandlers` in `server/webhookHandlers.ts`.
  - DB types: prefer the typed Drizzle schemas in `shared/schema.ts` and the insert schemas from `drizzle-zod` (e.g. `insertEventSchema`) when writing storage code.
  - Unique IDs/Cross-refs: many tables include a `cpid` field — this is unique and used for external mapping; preserve its uniqueness when creating records.

- Patterns & examples to follow
  - Route -> storage layer: `server/routes.ts` routes call `storage.*` methods. Example: `await storage.getEvents({...})` for `/api/events`.
  - Error handling: routes typically catch and return { error: err.message }. Use the same shape for API errors unless changing the API intentionally.
  - Logging: request logging middleware only logs API paths (`/api`) (see `setupRequestLogging` in `server/index.ts`).

- Integration points to be careful with
  - Static web manifests: `server/index.ts` serves manifest files from `static-build/*` based on the `expo-platform` header — changing this behavior affects Expo web clients.
  - Env-driven CORS & domains: REPLIT_DOMAINS and REPLIT_DEV_DOMAIN are used to whitelist origins in `setupCors`.
  - Stripe webhook URL generation uses REPLIT_DOMAINS. Changing URL construction or webhook flow requires care.

- Quick checklist when making changes
  - Update `shared/schema.ts` for DB changes and run `npm run db:push` (drizzle-kit).
  - If routes change, update `server/routes.ts` and ensure `server/storage.ts` implements the backing logic.
  - For API contract changes, adjust TypeScript types in `lib/data.ts` and Drizzle types in `shared/schema.ts` where applicable.
  - Run `npm run lint` and (if relevant) start the server (`npm run server:dev`) and Expo dev (`npm run expo:dev`) to smoke test behavior.

If anything above is unclear or you want more examples (e.g., how storage methods are implemented, or where seed data lives), tell me which area to expand and I will update this file. 
