# AI Coding Agent Instructions for Suimfx Forex Platform

## Project Overview

**Suimfx** is a **monorepo with four independent services** for a forex trading platform. Each service is self-contained with separate deployments, databases, and technology stacks.

| Service | Tech | Port | Purpose | Database |
|---------|------|------|---------|----------|
| **forexuserapp** | React 18 + Express + Vite | 8080 | Trading UI + API server | MySQL (`forex_final`) |
| **Admin-Dashboard** | Next.js 15 + Drizzle ORM | 3000 | Admin control panel | Turso/SQLite |
| **websiteapp** | Next.js 15 | 3001 | Marketing website | None |
| **finalwebsocket** | Node.js + Socket.IO | 6020 | Live MetaAPI price feeds | None |

## Architecture Patterns

### Critical Design Decisions

1. **User App: Direct MySQL (No ORM)**
   - **Why**: Maximum control over multi-step transactions (deposit → balance update → log transaction as single atomic operation)
   - **Implementation**: `mysql2/promise` pool in `server/database.ts` with helper functions
   - **Pattern**: All multi-step operations execute in same route handler to ensure consistency
   - **Tables**: `users`, `trading_accounts`, `positions`, `trading_history`, `wallet_transactions`, `fund_requests`
   - Foreign key: `user_id` references `users.id`, `account_id` references `trading_accounts.id`

2. **Dual Authentication Systems (Never Mix)**
   - **User app**: JWT tokens in localStorage, verified by `verifyToken` middleware (attaches `req.user.userId`)
   - **Admin app**: `better-auth` + Drizzle ORM (completely separate auth tables in Turso)
   - **Critical**: User routes never check admin auth; admin routes never verify user JWT

3. **WebSocket Architecture (External Service)**
   - **Standalone**: `finalwebsocket/` runs independently on port 6020, NOT embedded in Express
   - **MetaAPI**: Connects to broker for live prices, broadcasts via Socket.IO events
   - **Client subscription**: React app imports `socket.io-client`, subscribes to pairs: `socket.emit('subscribe', ['EURUSD', 'GBPUSD'])`
   - **Fallback**: If WebSocket unavailable, `/api/prices` endpoint returns mock data (always exists)
   - **Event format**: Server emits `price-update` with `{symbol, bid, ask, spread, time}`

4. **UI System: Radix + Tailwind**
   - **Component library**: Pre-built Radix UI components in `client/components/ui/`
   - **Styling**: TailwindCSS 3 utility-first with theme in `client/global.css`
   - **Utility function**: `cn()` from `client/lib/utils.ts` combines `clsx` + `tailwind-merge`
   - **Routing**: React Router 6 SPA mode, all routes defined in `client/App.tsx`

## Development Workflow

### Starting Services

```bash
# Terminal 1: forexuserapp (8080)
cd suimfx/incap/forexuserapp
pnpm install
cp env.example .env  # Configure DB credentials
pnpm dev

# Terminal 2: Admin Dashboard (3000)
cd suimfx/incap/Admin-Dashboard_-Business-Control-Panel-codebase
pnpm dev

# Terminal 3: WebSocket server (6020)
cd suimfx/incap/finalwebsocket
pnpm dev

# Terminal 4: Website (3001)
cd suimfx/incap/websiteapp
pnpm dev
```

### Build Process

```bash
# forexuserapp: Builds both client (Vite) and server (Node.js)
pnpm build           # Output: dist/spa/ + dist/server/
pnpm start           # Runs dist/server/node-build.mjs (production)

# Admin/Website: Standard Next.js
pnpm build
pnpm start
```

### Type Checking

```bash
pnpm typecheck  # Run in each service (TypeScript strict mode enforced)
```

**Path aliases**:
- `@/*` → `client/` folder
- `@shared/*` → `shared/` folder (forexuserapp only)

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
app.get("/api/trader-stats", verifyToken, async (req, res) => {
  const stats = await getTraderStats(req.user.userId);
  res.json(stats || { total_trades: 0 });
});
```

**Step 3: Create React page `client/pages/TraderStats.tsx`**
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

1. **Create page**: `src/app/users/page.tsx` (Next.js App Router)
2. **Define schema**: Add table to `src/db/schema.ts` using `sqliteTable()`
3. **Query data**: Use Drizzle ORM imported from `src/db/index.ts`
4. **Auth**: Use `better-auth` middleware (separate from user app)

```typescript
// src/app/users/page.tsx
import { db } from '@/db/index';
import { adminUsers } from '@/db/schema';

export default async function UsersPage() {
  const users = await db.select().from(adminUsers);
  return <div>{users.map(u => <p>{u.name}</p>)}</div>;
}
```

### Real-time Price Updates via WebSocket

```typescript
import io from 'socket.io-client';

const socket = io(import.meta.env.VITE_WEBSOCKET_URL || 'ws://localhost:6020');

// Listen for updates
socket.on('price-update', (data) => {
  console.log(`${data.symbol}: ${data.bid} / ${data.ask}`);
  updateChartData(data);
});

// Subscribe to pairs
socket.emit('subscribe', ['EURUSD', 'GBPUSD']);

// Cleanup
return () => socket.disconnect();
```

## Database Patterns

### MySQL Query Helper (forexuserapp)

```typescript
// Always use executeQuery() helper in server/database.ts
const result = await executeQuery(
  'SELECT * FROM users WHERE id = ?',
  [userId]
);
if (result.success) {
  const user = result.data[0];
}
```

### Multi-Step Atomicity Pattern

Since explicit transactions aren't used, group related operations in one route handler:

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
  
  // All 3 steps atomic from user perspective
  return { success: true };
}
```

## File Organization Reference

### forexuserapp
```
server/
  ├─ index.ts              # All route definitions
  ├─ database.ts           # MySQL pool + query helpers
  ├─ routes/               # Route handlers (auth.ts, positions.ts, etc)
  └─ node-build.ts         # Production entry point

client/
  ├─ App.tsx               # React Router setup + ProtectedRoute
  ├─ pages/                # Page components (Index.tsx, Markets.tsx)
  ├─ components/ui/        # Radix UI pre-built library
  ├─ hooks/                # Custom React hooks
  ├─ lib/                  # Utilities (utils.ts with cn())
  └─ global.css            # TailwindCSS theme

shared/
  └─ api.ts                # Shared TypeScript interfaces
```

### Admin-Dashboard
```
src/
  ├─ app/                  # Next.js App Router pages
  ├─ db/
  │  ├─ index.ts           # Drizzle client initialization
  │  └─ schema.ts          # Drizzle ORM tables (SQLite)
  ├─ components/           # React components
  └─ lib/                  # Utilities

drizzle/                   # Migrations folder
```

## Environment Variables

### forexuserapp .env
```
DB_HOST=localhost
DB_PORT=3306
DB_USER=fx
DB_PASSWORD=your_password
DB_NAME=forex_final
PORT=8080
NODE_ENV=development
JWT_SECRET=your_jwt_secret
VITE_WEBSOCKET_URL=ws://localhost:6020
```

### finalwebsocket .env
```
METAAPI_TOKEN=your_token
METAAPI_ACCOUNT_ID=your_account_id
PORT=6020
```

### Admin-Dashboard .env.local
```
TURSO_CONNECTION_URL=libsql://...
TURSO_AUTH_TOKEN=your_token
NEXTAUTH_SECRET=your_secret
NEXTAUTH_URL=http://localhost:3000
```

## Common Pitfalls & Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| MySQL won't connect | Wrong credentials | Verify `DB_HOST`, `DB_USER`, `DB_PASSWORD` in `.env` |
| JWT token invalid after login | Secret mismatch | Ensure `JWT_SECRET` identical in login/verify routes |
| WebSocket won't connect | Port 6020 blocked | Check firewall; verify `VITE_WEBSOCKET_URL` matches server |
| Price updates not appearing | MetaAPI credentials invalid | Fallback endpoint `/api/prices` exists; check MetaAPI creds |
| Blank React page | Protected route auth missing | Check `localStorage.getItem('auth_token')` is set |
| Admin can't access routes | Wrong auth system | Admin uses `better-auth` (NOT user JWT) |

## Production Deployment on Digital Ocean Droplet

### Server Configuration
- **Droplet IP**: 157.245.109.48
- **OS**: Ubuntu 20.04/22.04
- **Firewall**: UFW (ports 22, 80, 81, 443 open)
- **Node.js**: Latest LTS via NodeSource
- **PM2**: Installed globally
- **MySQL**: Running with root password, database `forex_final`
- **Docker & Nginx Proxy Manager**: Installed at `/opt/npm` (dashboard on port 81)

### Step-by-Step Deployment

#### 1. SSH into Droplet
```bash
ssh root@157.245.109.48
```

#### 2. Clone Repository
```bash
cd /root
git clone https://github.com/lovusayani/incap.git
cd suimfx/suimfx/incap
```

#### 3. Setup forexuserapp (Port 8080)
```bash
cd forexuserapp
pnpm install

# Create .env with production values
cat > .env << 'EOF'
PORT=8080
NODE_ENV=production
DB_HOST=localhost
DB_PORT=3306
DB_USER=appuser
DB_PASSWORD=apppassword
DB_NAME=forex_final
JWT_SECRET=your_strong_jwt_secret_here
VITE_WEBSOCKET_URL=ws://157.245.109.48:6020
EOF

# Build production bundle
pnpm build

# Start with PM2
pm2 start dist/server/node-build.mjs --name "forexuserapp" --instances 2
```

#### 4. Setup Admin Dashboard (Port 3000)
```bash
cd ../Admin-Dashboard_-Business-Control-Panel-codebase
pnpm install

# Create .env.local
cat > .env.local << 'EOF'
TURSO_CONNECTION_URL=libsql://your-turso-db.turso.io
TURSO_AUTH_TOKEN=your_token
NEXTAUTH_SECRET=your_strong_secret_here
NEXTAUTH_URL=http://157.245.109.48:3000
NODE_ENV=production
EOF

pnpm build
pm2 start "pnpm start" --name "admin-dashboard" --cwd /root/incap/suimfx/incap/Admin-Dashboard_-Business-Control-Panel-codebase
```

#### 5. Setup WebSocket Server (Port 6020)
```bash
cd ../finalwebsocket
pnpm install

cat > .env << 'EOF'
PORT=6020
METAAPI_TOKEN=your_metaapi_token
METAAPI_ACCOUNT_ID=your_account_id
NODE_ENV=production
EOF

pm2 start "pnpm start" --name "websocket-server"
```

#### 6. Setup Website (Port 3001)
```bash
cd ../websiteapp
pnpm install

pnpm build
pm2 start "pnpm start" --name "websiteapp" --cwd /root/incap/suimfx/incap/websiteapp
```

#### 7. Verify All Services Running
```bash
pm2 status
pm2 logs

# Expected output:
# forexuserapp → localhost:8080
# admin-dashboard → localhost:3000
# websocket-server → localhost:6020
# websiteapp → localhost:3001
```

#### 8. Setup Nginx Proxy Manager (Via Dashboard)

Access Nginx Proxy Manager dashboard: **http://157.245.109.48:81**

Create proxy hosts:
| Domain | Target | Port |
|--------|--------|------|
| `yourdomain.com` | `localhost` | `3001` (website) |
| `app.yourdomain.com` | `localhost` | `8080` (trading app) |
| `admin.yourdomain.com` | `localhost` | `3000` (admin dashboard) |
| `ws.yourdomain.com` | `localhost` | `6020` (WebSocket) |

**For each:**
1. Go to "Proxy Hosts" → "Add Proxy Host"
2. Enter domain name
3. Set scheme: `http`, forward hostname/IP: `127.0.0.1`, port as above
4. Enable "Block Common Exploits"
5. Switch to "SSL" tab → "Request new SSL Certificate" → Let's Encrypt
6. Save

#### 9. Configure Firewall Rules
```bash
# Verify UFW is active
sudo ufw status

# Should show:
# 22/tcp    ALLOW
# 80/tcp    ALLOW
# 81/tcp    ALLOW
# 443/tcp   ALLOW
```

#### 10. PM2 Startup Hook
```bash
pm2 startup
pm2 save

# This ensures apps restart after droplet reboot
```

#### 11. Monitor Logs in Real-time
```bash
# All services
pm2 logs

# Specific service
pm2 logs forexuserapp
pm2 logs websocket-server
```

### Troubleshooting Production Deployment

| Issue | Solution |
|-------|----------|
| Ports already in use | `lsof -i :8080` to find process; `kill -9 PID` to stop |
| MySQL connection fails | Verify credentials match `.env`; check MySQL is running: `sudo systemctl status mysql` |
| PM2 app crashes immediately | `pm2 logs app-name` to see error; check build output |
| WebSocket won't connect | Verify firewall allows port 6020; check `VITE_WEBSOCKET_URL` in client `.env` |
| NPM dashboard inaccessible | Verify Docker is running: `docker ps`; restart: `docker restart npm` |
| SSL certificate fails | Ensure domain DNS points to `157.245.109.48`; wait 5-10 min for propagation |

### Maintenance Commands
```bash
# Pull latest code updates
cd /root/incap
git pull

# Rebuild specific service
cd suimfx/incap/forexuserapp
pnpm build
pm2 restart forexuserapp

# View app memory/CPU
pm2 monit

# Restart all PM2 apps
pm2 restart all

# Stop specific app
pm2 stop forexuserapp

# Delete app from PM2
pm2 delete forexuserapp
```

## Key Insights for AI Agents

- **No .env files in git**: Ensure `.env/.env.local` in `.gitignore`
- **TypeScript strict mode**: Enforced; write explicit types
- **Database isolation**: MySQL for users, Turso for admin—never share queries
- **Package manager**: Use `pnpm` (not npm/yarn) to match lockfiles
- **Minimize endpoints**: Only create API routes if logic must leave server (auth, DB-only operations)
- **Connection pooling**: MySQL pool in `server/database.ts` handles connections; don't create new pools
- **Password hashing**: Always use bcrypt (10 rounds) before storing
- **Port conflicts**: 8080 (dev), 3000 (Next.js), 6020 (WebSocket), 3306 (MySQL)
- **Production droplet**: Use PM2 to manage all Node.js apps; Nginx Proxy Manager for routing; UFW for firewall
