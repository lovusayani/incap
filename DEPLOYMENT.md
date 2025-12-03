# 🚀 Deployment Quick Reference

## Repository Structure
```
f:\app\tsts/                          ← Git root
├── .github/
│   └── copilot-instructions.md        ← Complete AI agent guide
├── suimfx/
│   ├── package.json
│   ├── pnpm-lock.yaml
│   └── incap/                         ← All services here
│       ├── forexuserapp/              (Port 8080 - Trading App + API)
│       ├── Admin-Dashboard_.../       (Port 3000 - Admin Panel)
│       ├── websiteapp/                (Port 3001 - Marketing Site)
│       └── finalwebsocket/            (Port 6020 - Price Feed)
├── database/
└── html/
```

## Before Deploying - Checklist

### 1. **Generate Secrets**
```bash
# Generate JWT_SECRET (use online generator or)
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"

# Generate NEXTAUTH_SECRET (same method)
```

### 2. **Prepare Environment Files**
Each service needs a `.env` file in its root:

**forexuserapp/.env**
```env
PORT=8080
NODE_ENV=production
DB_HOST=localhost
DB_PORT=3306
DB_USER=appuser
DB_PASSWORD=apppassword
DB_NAME=forex_final
JWT_SECRET=<your-generated-secret>
VITE_WEBSOCKET_URL=ws://157.245.109.48:6020
```

**Admin-Dashboard/.env.local**
```env
TURSO_CONNECTION_URL=libsql://your-db.turso.io
TURSO_AUTH_TOKEN=<your-token>
NEXTAUTH_SECRET=<your-generated-secret>
NEXTAUTH_URL=http://157.245.109.48:3000
NODE_ENV=production
```

**finalwebsocket/.env**
```env
PORT=6020
METAAPI_TOKEN=<your-metaapi-token>
METAAPI_ACCOUNT_ID=<your-account-id>
NODE_ENV=production
```

**websiteapp/.env**
```env
NODE_ENV=production
PORT=3001
NEXT_PUBLIC_API_URL=http://157.245.109.48:8080
JWT_SECRET=<your-jwt-secret>
```

## Deployment Steps on Digital Ocean

### 1. SSH & Clone
```bash
ssh root@157.245.109.48
cd /root
git clone https://github.com/lovusayani/incap.git
cd incap/suimfx/incap
```

### 2. Deploy Each Service (in order)

#### **Step A: WebSocket Server (Port 6020)** - Start first!
```bash
cd finalwebsocket
pnpm install
cp .env.example .env
# Edit .env with MetaAPI credentials
pnpm build
pm2 start "pnpm start" --name "websocket-server"
```

#### **Step B: Trading App (Port 8080)**
```bash
cd ../forexuserapp
pnpm install
cp env.example .env
# Edit .env with MySQL & JWT credentials
pnpm build
pm2 start dist/server/node-build.mjs --name "forexuserapp" --instances 2
```

#### **Step C: Admin Dashboard (Port 3000)**
```bash
cd ../Admin-Dashboard_-Business-Control-Panel-codebase
pnpm install
cp .env.example .env.local
# Edit .env.local with Turso credentials
pnpm build
pm2 start "pnpm start" --name "admin-dashboard" --cwd /root/incap/suimfx/incap/Admin-Dashboard_-Business-Control-Panel-codebase
```

#### **Step D: Website (Port 3001)**
```bash
cd ../websiteapp
pnpm install
cp .env.example .env
# Edit .env with API URL
pnpm build
pm2 start "pnpm start" --name "websiteapp" --cwd /root/incap/suimfx/incap/websiteapp
```

### 3. Verify All Services
```bash
pm2 status
pm2 logs
```

Expected output:
```
┌─────┬──────────────────┬──────┬──────┬────────┬─────────┐
│ id  │ name             │ mode │ ↺    │ status │ cpu     │
├─────┼──────────────────┼──────┼──────┼────────┼─────────┤
│ 0   │ websocket-server │ fork │ 0    │ online │ 0%      │
│ 1   │ forexuserapp     │ fork │ 0    │ online │ 0%      │
│ 2   │ forexuserapp     │ fork │ 0    │ online │ 0%      │
│ 3   │ admin-dashboard  │ fork │ 0    │ online │ 0%      │
│ 4   │ websiteapp       │ fork │ 0    │ online │ 0%      │
└─────┴──────────────────┴──────┴──────┴────────┴─────────┘
```

### 4. Setup Nginx Proxy Manager

Access: **http://157.245.109.48:81**

Create these proxy hosts:
- `yourdomain.com` → `localhost:3001` (website)
- `app.yourdomain.com` → `localhost:8080` (trading app)
- `admin.yourdomain.com` → `localhost:3000` (admin)
- `ws.yourdomain.com` → `localhost:6020` (websocket - enable Websockets Support)

Enable SSL for each via Let's Encrypt.

### 5. Enable PM2 Startup Hook
```bash
pm2 startup
pm2 save
```

## Troubleshooting

| Issue | Fix |
|-------|-----|
| Port already in use | `lsof -i :8080` then `kill -9 PID` |
| MySQL won't connect | Verify credentials in `.env` and MySQL is running |
| WebSocket connection fails | Check port 6020 is open; verify `VITE_WEBSOCKET_URL` |
| PM2 app crashes | `pm2 logs app-name` to see error details |
| Nginx won't proxy | Ensure backend port is listening: `netstat -tlnp \| grep 8080` |

## Post-Deployment

### Monitor Logs
```bash
pm2 logs                          # All services
pm2 logs forexuserapp --lines 100 # Last 100 lines of one service
pm2 monit                         # Real-time CPU/memory
```

### Update Code
```bash
cd /root/incap
git pull
cd suimfx/incap/forexuserapp
pnpm build
pm2 restart forexuserapp
```

### Restart All
```bash
pm2 restart all
```

## Important Notes

⚠️ **Never commit `.env` files** - they contain secrets

✅ **.env.example files are included** - use these as templates

🔒 **Change all default passwords** - especially for MySQL & admin

🌐 **Update DNS** - point your domains to `157.245.109.48`

📝 **Keep backups** - especially of `.env` files locally

## Need Help?

See `.github/copilot-instructions.md` for:
- Complete architecture explanation
- Code patterns & examples
- Development workflow
- Extended troubleshooting

---

**Repository**: https://github.com/lovusayani/incap  
**Droplet**: 157.245.109.48
