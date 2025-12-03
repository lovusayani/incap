# Suimfx Forex Trading Platform - AI Agent Instructions

## Architecture Overview

**Suimfx** is a **monorepo with four independent services** for a forex trading platform. Each service runs on a separate port with independent build/deployment cycles.

### Service Breakdown
| Service | Tech Stack | Port | Purpose | Database |
|---------|-----------|------|---------|----------|
| `forexuserapp/` | React 18 Vite SPA + Express | 8080 | Trading platform & API | MySQL (forex_final) |
| `Admin-Dashboard_...` | Next.js 15 + Drizzle ORM | 3000 | Admin control panel | Turso (separate) |
| `websiteapp/` | Next.js 15 | 3001 | Marketing website | None |
| `finalwebsocket/` | Node.js + Socket.IO | 6020 | Live price feeds (MetaAPI) | None |

**Key**: User app controls one MySQL database shared across all features. Admin uses separate Turso.

## Critical Architecture Decisions

### 1. **User App Data Layer (No ORM)**
**Why direct MySQL?** - Maximum control over transaction-like operations; simpler for trading logic requiring atomicity.

- **Implementation**: `mysql2/promise` pool in `server/database.ts`
- **Query pattern**: Export async functions like `getUsers()`, `createPosition()`, `addFundsToUser()`
- **Multi-step safety**: Operations like "deposit + log transaction" happen in one route handler, ensuring atomicity
- **Table structure**: `users`, `trading_accounts`, `positions`, `trading_history`, `fund_requests`, `wallet_transactions`, `notifications`
- **Foreign keys**: user_id references users.id; account_id references trading_accounts.id

### 2. **Authentication: JWT for Users, better-auth for Admin**
- **User app JWT**: Stored in localStorage as `auth_token`
  - Created on `/api/auth/login` with `userId` payload
  - Verified by `verifyToken` middleware attaching `req.user.userId`
  - All protected routes check middleware before executing
- **Admin app**: Uses `better-auth` (Next.js built-in auth) + Drizzle ORM
  - **Never mix**: Admin doesn't verify forexuserapp JWT; user routes don't check admin auth
  - Separate auth tables in Turso database

### 3. **Real-time WebSocket Architecture**
- **Standalone server** (`finalwebsocket/`) runs independently on port 6020 - **not embedded in Express**
- **MetaAPI integration**: Connects to broker for live forex prices; broadcasts via Socket.IO events
- **Fallback mechanism**: If Socket.IO unavailable, `/api/prices` endpoint returns mock data (always exists)
- **Client subscription**: React app connects via `socket.io-client`, subscribes to pairs like 'EURUSD', 'GBPUSD'
- **Event pattern**: Server emits `price-update` with `{symbol, bid, ask, spread, time}`

### 4. **UI: Radix + Tailwind + Pre-built Components**
- **Component library**: Pre-built Radix UI + TailwindCSS 3 in `client/components/ui/`
- **Routing**: React Router 6 SPA mode - no server-side rendering
- **Layout system**: Separate layout components in `client/components/layout/` for different sections (trading, settings)
- **Styling**: TailwindCSS utility-first with theme config in `client/global.css`

## Development Workflow

### Starting All Services
```bash
cd forexuserapp && pnpm dev                     # Port 8080
cd Admin-Dashboard_-Business-Control-Panel-codebase && pnpm dev  # Port 3000
cd websiteapp && pnpm dev                       # Port 3001
cd finalwebsocket && node app.js               # Port 6020 (or npm start if package.json has script)
```

### Build Process
| Service | Build Command | Output | Start Command |
|---------|---------------|--------|---------------|
| forexuserapp | `pnpm build` | `dist/spa/` (client) + `dist/server/` (backend) | `pnpm start` (runs node-build.mjs) |
| Admin Dashboard | `pnpm build` | `.next/` standard Next.js | `pnpm start` |
| websiteapp | `pnpm build` | `.next/` standard Next.js | `pnpm start` |

### Type Checking
- `pnpm typecheck` in each service (TypeScript strict mode)
- Path aliases: `@` = client folder, `@shared` = shared folder (forexuserapp only)

## Code Patterns for Common Tasks

### Add Trading Feature to User App

**Step 1: MySQL helper in `server/database.ts`**
```typescript
export async function getTraderStats(userId: string) {
  const query = 'SELECT COUNT(*) as total_trades FROM trading_history WHERE user_id = ?';
  const result = await executeQuery(query, [userId]);
  return result.success ? result.data[0] : null;
}
```

**Step 2: Register route in `server/index.ts`**
```typescript
import { getTraderStats } from './database';

app.get("/api/trader-stats", verifyToken, async (req, res) => {
  const stats = await getTraderStats(req.user.userId);
  res.json(stats || { total_trades: 0 });
});
```

**Step 3: React page in `client/pages/TraderStats.tsx`**
```typescript
import { useEffect, useState } from 'react';

export default function TraderStats() {
  const [stats, setStats] = useState(null);
  const token = localStorage.getItem('auth_token');
  
  useEffect(() => {
    fetch('/api/trader-stats', {
      headers: { 'Authorization': `Bearer ${token}` }
    }).then(r => r.json()).then(setStats);
  }, [token]);
  
  return stats ? <div>Total Trades: {stats.total_trades}</div> : <p>Loading...</p>;
}
```

**Step 4: Add route to `client/App.tsx`**
```typescript
<Route path="/trader-stats" element={<ProtectedRoute><TraderStats /></ProtectedRoute>} />
```

### Add Admin Page (Next.js + Drizzle)

1. **Create page**: `src/app/users/page.tsx` (Next.js App Router structure)
2. **Define schema**: Add table to `src/db/schema.ts` using `sqliteTable()` (NOT MySQL)
3. **Query data**: Use Drizzle ORM - import from `src/db/index.ts` client
4. **Render**: Standard Next.js component with auth check via `better-auth`

**Example:**
```typescript
// src/app/users/page.tsx
import { db } from '@/db/index';
import { adminUsers } from '@/db/schema';
export default async function UsersPage() {
  const users = await db.select().from(adminUsers);
  return <div>{users.map(u => <p>{u.name}</p>)}</div>;
}
```

### WebSocket Price Real-time Updates

```typescript
import io from 'socket.io-client';

// Initialize connection
const socket = io(import.meta.env.VITE_WEBSOCKET_URL || 'ws://localhost:6020');

// Listen for price updates
socket.on('price-update', (data) => {
  console.log(`${data.symbol}: Bid ${data.bid}, Ask ${data.ask}`);
  updateChartData(data); // Your UI update logic
});

// Subscribe to pairs
socket.emit('subscribe', ['EURUSD', 'GBPUSD']);

// Cleanup on unmount
return () => socket.disconnect();
```

## Database Patterns (MySQL User App)

### Reuse Connection Pool
```typescript
// ✅ Correct: One query per call
const [rows] = await pool.execute('SELECT * FROM users WHERE id = ?', [userId]);

// ❌ Wrong: Batching inside loops exhausts pool
for (const user of users) {
  await pool.execute(...); // Don't do this - batch queries instead
}
```

### Transaction-like Multi-Step Operations
Since mysql2 doesn't have explicit transaction support in current setup, ensure related steps happen in same route handler:

```typescript
export async function depositFunds(userId: string, amount: number) {
  // Step 1: Get account
  const accountResult = await executeQuery(
    'SELECT id, balance FROM trading_accounts WHERE user_id = ?', [userId]
  );
  const account = accountResult.data[0];
  
  // Step 2: Update balance
  await executeQuery(
    'UPDATE trading_accounts SET balance = ? WHERE id = ?',
    [account.balance + amount, account.id]
  );
  
  // Step 3: Log transaction
  await executeQuery(
    'INSERT INTO wallet_transactions (user_id, amount, type) VALUES (?, ?, ?)',
    [userId, amount, 'DEPOSIT']
  );
  
  // All 3 steps atomic from user perspective (single route call)
  return { success: true };
}
```

### Query Pattern for Admin Stats
```typescript
export async function getPlatformStats() {
  const stats: any = {};
  
  const queries = {
    totalUsers: 'SELECT COUNT(*) as count FROM users WHERE user_type = "user"',
    totalPositions: 'SELECT COUNT(*) as count FROM positions WHERE status = "OPEN"',
    totalBalance: 'SELECT SUM(balance) as total FROM trading_accounts'
  };
  
  for (const [key, query] of Object.entries(queries)) {
    const result = await executeQuery(query);
    stats[key] = result.data[0];
  }
  
  return stats;
}
```

## File Organization Reference

**forexuserapp/**
```
server/
  ├─ index.ts                 # All route definitions & middleware setup
  ├─ database.ts              # MySQL pool + query functions
  ├─ routes/                  # Route handlers (auth.ts, positions.ts, admin.ts)
  ├─ websocket-server.ts      # Socket.IO setup (mostly commented out)
  └─ node-build.ts            # Production entry point

client/
  ├─ App.tsx                  # React Router setup + ProtectedRoute
  ├─ pages/                   # Page components (Markets.tsx, Portfolio.tsx, etc.)
  ├─ components/
  │  ├─ ui/                   # Radix UI pre-built components
  │  ├─ layout/               # Layout wrappers
  │  └─ trading/              # Trading-specific components
  ├─ hooks/                   # Custom React hooks
  ├─ lib/                     # Utility functions
  └─ global.css               # TailwindCSS config + theme

shared/
  └─ api.ts                   # Shared TypeScript interfaces
```

**Admin Dashboard /**
```
src/
  ├─ app/                     # Next.js App Router pages
  ├─ db/
  │  ├─ index.ts              # Drizzle client init
  │  └─ schema.ts             # Drizzle ORM tables (Turso/SQLite)
  ├─ components/              # React components
  └─ lib/                     # Utilities

drizzle.config.ts             # Drizzle ORM config
```

## Environment Variables

**forexuserapp .env**
```
# MySQL
DB_HOST=localhost
DB_PORT=3306
DB_USER=fx
DB_PASSWORD=your_password
DB_NAME=forex_final

# Server
PORT=8080
NODE_ENV=development
JWT_SECRET=your_jwt_secret

# WebSocket
VITE_WEBSOCKET_URL=ws://localhost:6020
```

**finalwebsocket .env**
```
METAAPI_TOKEN=your_token
METAAPI_ACCOUNT_ID=your_account_id
PORT=6020
```

**Admin Dashboard .env.local**
```
TURSO_CONNECTION_URL=libsql://...
TURSO_AUTH_TOKEN=your_token
NEXTAUTH_SECRET=your_secret
NEXTAUTH_URL=http://localhost:3000
```

## Common Pitfalls & Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| MySQL connection fails | DB credentials mismatch | Verify DB_HOST, DB_USER, DB_PASSWORD match server setup |
| JWT token invalid after login | Secret mismatch | Ensure JWT_SECRET same for signing (login) and verifying (middleware) |
| WebSocket won't connect | Port 6020 blocked | Check firewall; verify VITE_WEBSOCKET_URL matches server |
| Price updates not appearing | MetaAPI credentials invalid | Fallback to `/api/prices` endpoint; check MetaAPI creds in finalwebsocket .env |
| Admin can't create user | Wrong endpoint | Use `/api/admin/users` POST route, not `/api/auth/register` |
| React Router shows blank page | Protected route auth missing | Check localStorage has auth_token; verify ProtectedRoute wrapping |

## Key Files to Understand

**Understand data flow:**
1. `server/index.ts` - See all routes and how requests flow
2. `server/database.ts` - Learn MySQL pool patterns and query helpers
3. `client/App.tsx` - See React Router setup and ProtectedRoute implementation

**Understand authentication:**
- `server/routes/auth.ts` - Login creates JWT, Register creates user
- `client/pages/Login.tsx` - Stores token in localStorage
- `server/routes/` - All protected routes use `verifyToken` middleware

**Understand WebSocket:**
- `finalwebsocket/app.js` - Server broadcasts price updates
- `client/pages/Markets.tsx` or similar - Client subscribes and renders prices

**Admin Dashboard specific:**
- `src/db/schema.ts` - Define Drizzle tables (separate from MySQL)
- `src/app/` - Next.js pages using App Router

## Notes
- **No .env files in git** - Ensure .env/.env.local are in .gitignore
- **TypeScript strict mode** - Enforced; write proper types
- **Database isolation**: MySQL for user app, Turso for admin - never share queries
- **Package manager**: Use `pnpm` (not npm/yarn) to match lockfiles
- **Production ports**: Nginx reverse proxy routes domain / to 8080, /admin/ to 3000
