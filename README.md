# BanquetPK — Find. Book. Celebrate.

Venue discovery and booking marketplace for Pakistan (banquet halls, marquees, lawns, hotels). Three portals: **Customer**, **Venue Owner**, **Super Admin**.

Stack: React 19 + TypeScript + Tailwind + TanStack Query + Framer Motion (Vite) · Node + Express 5 + TypeScript · MongoDB/Mongoose · JWT · Socket.IO · Cloudinary · nodemailer.

## Quick start
```bash
# 1. MongoDB (local or Atlas)
cd backend && cp .env.example .env     # set MONGODB_URI and the two JWT secrets
npm install && npm run seed && npm run dev      # API on :4000
cd ../frontend && npm install && npm run dev    # app on :5173 (proxies /api, /uploads, /socket.io)
```
Seed creates categories, cities/areas, an admin (`ADMIN_EMAIL` / `ADMIN_PASSWORD`; default `admin@banquetpk.local` / `ChangeMe!123` in development only) and **demo listings**. Demo listings are flagged `isDemo` and shown with a "Demo listing" label; their prices, ratings and images are placeholders, not real venues.

## Scripts
| Where | Command | Purpose |
|---|---|---|
| backend | `npm run dev` / `build` / `start` | run with reload / compile / run compiled |
| backend | `npm run seed` | idempotent seed |
| backend | `npm run e2e` | 58 API checks against a running DB (auth, RBAC, approval, booking, concurrency, payments, admin) |
| backend/frontend | `npm run typecheck` | type check |
| frontend | `npm run build` | production bundle |

## Configuration (backend/.env)
See `backend/.env.example`. Required in production: `MONGODB_URI`, `CLIENT_URL`, `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`, `ADMIN_PASSWORD`. Optional: `CLOUDINARY_*` (without it uploads go to local disk `UPLOADS_DIR`), `SMTP_*` (without it emails are logged to the console), `PAYMENT_PROVIDER`, `PAYMENT_WEBHOOK_SECRET`. Secrets stay server side; the frontend has no keys. Maps use Google embed/links, so no key is needed.

## Architecture
- `backend/src`: `models` (Mongoose), `controllers`, `routes/index.ts`, `services` (booking engine, pricing, upload, mail, notify), `middleware` (auth/RBAC, errors), `sockets`, `scripts` (seed, e2e).
- `frontend/src`: `pages` (public, `account`, `owner`, `admin`), `components`, `layouts`, `services` (http client with refresh, API), `store`.
- Rules enforced on the server: owners touch only their own venues; only admin-approved venues are public; edits to name/description/address/media of an approved listing return it to review; pricing is computed only from owner-entered data; upload type is verified by file signature; booking dates are protected by a unique slot key.
- API reference: [docs/API.md](docs/API.md).

## Deployment
`docker compose up --build` starts MongoDB, the API and nginx (serves the SPA and proxies `/api`, `/uploads`, `/socket.io`) on port 8080. Put values in `backend/.env` first (`CLIENT_URL` = your public origin), then run `docker compose exec api node dist/scripts/seed.js`.
Production checklist: strong unique JWT secrets; set `ADMIN_PASSWORD`; terminate TLS in front of nginx (the refresh cookie is `secure` in production); use MongoDB Atlas or a replicated Mongo with backups; configure Cloudinary (local disk uploads need a persistent volume); configure SMTP; set the payment webhook secret if a provider is used.

## Known limits
- Payments are manual: customers submit a reference, the owner or admin verifies it; the webhook is ready for a provider but none is bundled.
- The demo images are low-resolution placeholders.
# banquet-pakistan
