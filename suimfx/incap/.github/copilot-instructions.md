# Copilot Instructions for Suimfx Codebase

## Project Overview

**Suimfx** is a comprehensive forex trading platform with three main applications:

1. **forexuserapp** (Primary) - Full-stack React/Express trading application with Vite, MySQL database, real-time trading via MetaAPI, and WebSocket support
2. **Admin-Dashboard** - Next.js admin control panel for platform management (SQLite + Drizzle ORM)
3. **websiteapp** - Next.js marketing/informational website
4. **finalwebsocket** - Standalone WebSocket service for MetaAPI integration on port 6020

## Architecture Patterns

### Monorepo Structure
- Each app is independent but shares common patterns
- **forexuserapp** uses: Vite (dev/build) + Express (backend) + React (frontend)
- **Admin-Dashboard** and **websiteapp** use: Next.js 15 with App Router
- Path aliases: `@/*` (client folder), `@shared/*` (shared types)

### Backend Services (forexuserapp)

**Express Server Architecture:**
- Single-port development (8080) with Vite integration
- API routes prefixed with `/api/`
- Server code: `server/index.ts` (routes setup), `server/routes/` (individual handlers)
- Database: MySQL (via `mysql2/promise` pool)
- Authentication: JWT tokens + bcrypt password hashing
- Middleware order: CORS → JSON parser → custom middleware

**Critical Routes:**
- Auth: `/api/auth/{register,login}`, `/api/auth/verify-token`
- Trading: `/api/positions/{open,create,update-pnl,close}`, `/api/trades/close`, `/api/history`
- Admin: `/api/admin/{users,stats,fund-requests,mam-pamm-accounts,trading-positions}`
- User: `/api/user/{balance,bank-accounts,fund-request,deduct-trade-charge}`

### Frontend Architecture (forexuserapp)

**React + Router 6 SPA:**
- Entry: `client/App.tsx` (defines all routes, protected routes via token check)
- Route pages: `client/pages/*.tsx` (Index.tsx = home)
- Protected routes check `localStorage.getItem("auth_token")`
- UI components: Radix UI + TailwindCSS 3 + Lucide icons
- State management: Zustand (see `client/state/`)
- Query management: TanStack React Query

**Styling System:**
- Base styles: `client/global.css` (TailwindCSS 3 theme configuration)
- Utility: `cn()` function from `client/lib/utils.ts` (clsx + tailwind-merge)
- Components: Pre-built library in `client/components/ui/`

### Database Design

**forexuserapp (MySQL):**
- Main tables: `users`, `positions`, `trades`, `fund_requests`, `bank_accounts`, `ib_accounts`, `ib_referrals`
- User password: hashed with bcrypt (10 salt rounds)
- Admin role system: `admin_users`, `admin_roles` (referenced in `shared/database.ts`)
- Trading data: Open/closed positions tracked with PNL calculations

**Admin-Dashboard (SQLite + Drizzle):**
- Schema: `src/db/schema.ts` (adminRoles, adminPermissions, rolePermissions, fundAccounts)
- ORM: Drizzle for type-safe queries
- Migrations: `drizzle/` folder

### Authentication & Security

- JWT tokens stored in `localStorage` (client-side)
- Token verification middleware: `verifyToken` in `server/routes/auth.ts`
- User ID extraction: `req.user.userId` (set by middleware)
- Password hashing: Always use bcrypt (never plaintext)

## Development Workflows

### Setup & Running

**forexuserapp:**
```bash
pnpm install
cp env.example .env  # Configure database credentials
pnpm dev             # Runs Vite + Express on http://localhost:8080
pnpm build           # Builds client + server
pnpm start           # Runs production build
```

**Admin-Dashboard & websiteapp:**
```bash
pnpm dev             # Next.js dev server on http://localhost:3000
pnpm build           # Next.js build
```

### Testing

**forexuserapp:**
```bash
pnpm test            # Runs Vitest (lib/utils.spec.ts example)
```
Tests use Vitest (not Jest). Spec files: `*.spec.ts`. Pattern: `describe()`, `it()`, `expect()`.

### Build Output

**forexuserapp:**
- Client: `dist/spa/` (static React build)
- Server: `dist/server/` (Node.js executable, ESM format)
- Binary packaging via `pkg` config in package.json

### Key Environment Variables

```
# Database (forexuserapp)
DB_HOST, DB_PORT (3306), DB_USER, DB_PASSWORD, DB_NAME=forex_final

# Server
PORT=8080, NODE_ENV, JWT_SECRET

# WebSocket
WS_PORT=6020, VITE_WEBSOCKET_URL

# External APIs
METAAPI_TOKEN, METAAPI_ACCOUNT_ID, OXAPAY_API_KEY, OXAPAY_MERCHANT_ID
```

## Project-Specific Conventions

### API Response Pattern
Routes return JSON with this structure (see `server/routes/`):
```typescript
// Success: direct data or { success: true, data: ... }
// Error: res.status(400+).json({ message: "error text" })
```

### Database Query Pattern
Uses `executeQuery()` helper in `shared/database.ts`:
```typescript
const result = await executeQuery(
  "SELECT * FROM users WHERE id = ?",
  [userId]
);
if (result.success) { /* use result.data */ }
```

### Route Handler Pattern
All handlers: `RequestHandler` type from Express, use `req.body`, `req.params`, `req.user` (for authenticated routes).

### Component Structure
- UI components: Controlled via props, no business logic
- Hooks: Custom hooks in `client/hooks/` (e.g., `use-mobile.tsx`, `useWalletSync.ts`)
- Pages: Import routes from `client/pages/`, logic in separate lib files

### Type Safety
- Shared types: `shared/api.ts` (used by both client & server)
- TypeScript strict mode disabled (check `tsconfig.json`): be explicit with types
- No null/undefined safety by default - test edge cases

## Integration Points & External Dependencies

### MetaAPI Integration
- **Service:** `server/routes/metaapi.ts`
- **WebSocket Bridge:** External service on port 6020 (`finalwebsocket/`)
- **Purpose:** Real-time forex price feeds & trading signals
- **Fallback:** Mock data in `/api/prices` endpoint

### WebSocket Communication
- **Library:** Socket.IO (client & server)
- **Usage:** Real-time trading updates, price streams
- **Client:** `client/hooks/useWalletSync.ts`, `client/lib/priceFeed.ts`
- **Server:** `server/websocket-server.ts` (commented out in main app, runs externally)

### OxaPay Integration
- **Purpose:** Payment processing
- **Webhook:** `/api/oxapay/callback`
- **Config:** Environment variables `OXAPAY_*`

### Referral System (IB)
- **Tables:** `ib_accounts`, `ib_referrals`
- **Flow:** User registers with `ibReferralCode` → linked to IB account
- **Tracking:** Commission calculations on trades

## Critical Files Reference

| File | Purpose |
|------|---------|
| `forexuserapp/server/index.ts` | Express app setup, all routes registered |
| `forexuserapp/server/database.ts` | MySQL pool, connection, query helpers |
| `forexuserapp/shared/database.ts` | Shared DB functions (user queries, lookups) |
| `forexuserapp/client/App.tsx` | React Router setup, protected routes |
| `forexuserapp/vite.config.ts` | Vite + Express middleware plugin |
| `Admin-Dashboard/src/db/schema.ts` | Drizzle ORM schema definitions |
| `finalwebsocket/standalone-websocket-metaapi.js` | MetaAPI WebSocket handler |

## Common Debugging Tips

1. **DB Connection Issues:** Check `env` file; MySQL must be running; test with `test-db-connection.js`
2. **CORS Errors:** Ensure `cors()` middleware in `server/index.ts` before routes
3. **JWT Token Missing:** Verify `localStorage.getItem("auth_token")` is set on login
4. **MetaAPI Prices Not Loading:** Check WebSocket service on port 6020 is running
5. **Port Conflicts:** 8080 (dev), 3000 (Next.js), 6020 (WebSocket), 3306 (MySQL)

## Notes for AI Agents

- **Do NOT** create endpoints unless logic must leave the server (private keys, DB-only operations)
- **Prefer** shared types in `shared/api.ts` for client-server communication
- **Always** hash passwords with bcrypt before storing
- **Use** path aliases (`@/`, `@shared/`) consistently
- **Test** database queries against actual schema before merging
- **Check** MySQL pool connections are released (avoid leaks)
