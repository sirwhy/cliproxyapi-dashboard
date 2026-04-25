# CLIProxyAPI Dashboard — Railway Deployment

Dashboard Next.js lengkap untuk CLIProxyAPI.  
Fitur: multi-user, custom providers, OAuth (Claude/Gemini/Kiro/Copilot), usage stats, backup, sync.

---

## 🚀 Cara Deploy ke Railway

### Step 1 — Buat PostgreSQL di Railway dulu

1. Railway → project kamu → **New Service** → **Database** → **PostgreSQL**
2. Setelah dibuat, klik PostgreSQL service → tab **Variables**
3. Copy nilai `DATABASE_URL` (format: `postgresql://...`)

### Step 2 — Push repo ini ke GitHub

```bash
git remote add origin https://github.com/USERNAME/cliproxyapi-dashboard.git
git push -u origin main
```

### Step 3 — Buat Service Dashboard di Railway

1. Railway → **New Service** → **GitHub Repo** → pilih repo ini
2. Railway otomatis detect Dockerfile

### Step 4 — Set Variables di Railway

Buka Dashboard Service → **Variables**, tambahkan semua ini:

| Variable | Contoh / Cara dapat | Keterangan |
|----------|---------------------|------------|
| `DATABASE_URL` | Dari PostgreSQL service Railway | **WAJIB** — koneksi database |
| `JWT_SECRET` | String random 32+ karakter | **WAJIB** — enkripsi session |
| `MANAGEMENT_API_KEY` | String random bebas | **WAJIB** — key komunikasi ke CLIProxyAPI |
| `CLIPROXYAPI_MANAGEMENT_URL` | `https://<cli-proxy-railway-url>/v0/management` | **WAJIB** — URL CLIProxyAPI kamu |
| `COLLECTOR_API_KEY` | String random | Opsional — cron usage collector |
| `BACKUP_SCHEDULER_KEY` | String random | Opsional — cron backup scheduler |
| `LOG_LEVEL` | `info` | Opsional — level log (info/debug/error) |
| `ALLOW_LOCAL_PROVIDER_URLS` | `false` | Opsional — izinkan provider localhost |
| `TZ` | `Asia/Jakarta` | Opsional — timezone |

> **Cara generate secret random:**  
> Ketik sembarang string panjang, contoh: `my-jwt-secret-cliproxy-2026-aman`  
> Atau pakai: https://1password.com/password-generator/

### Step 5 — Set `MANAGEMENT_API_KEY` di CLIProxyAPI juga

Di service CLIProxyAPI Railway → Variables, tambahkan:
```
MANAGEMENT_API_KEY = (nilai yang sama dengan di dashboard)
```

Ini supaya dashboard bisa berkomunikasi dengan CLIProxyAPI.

### Step 6 — Akses Dashboard

Setelah deploy selesai (~3-5 menit build):
```
https://<dashboard-railway-url>/
```

Login dengan akun yang dibuat pertama kali (auto-register user pertama sebagai admin).

---

## ⚙️ Build & Start Commands

### Dashboard (Next.js)

| | Command |
|--|---------|
| **Build Command** | `npm run build` |
| **Start Command** | `./entrypoint.sh` |
| **Dev Command** | `npm run dev` |

Build sudah handle otomatis oleh Dockerfile:
1. `npm ci` — install dependencies
2. `npx prisma generate` — generate Prisma client
3. `npm run build` — Next.js build
4. `./entrypoint.sh` — migrate DB + start server

### Lokal Development

```bash
# Copy env
cp ../.env.example .env
# Edit .env — isi DATABASE_URL, JWT_SECRET, dll

npm install
npm run dev
# Buka http://localhost:3000
```

---

## 🗄️ Database (PostgreSQL)

Dashboard butuh PostgreSQL. Di Railway:
1. **New Service → Database → PostgreSQL** (gratis di hobby plan)
2. Copy `DATABASE_URL` dari Variables PostgreSQL service
3. Paste ke Variables dashboard service

Schema dibuat otomatis saat pertama kali start (`entrypoint.sh` handle migration).

---

## 🔌 Hubungkan ke CLIProxyAPI

Dashboard ini adalah **frontend** untuk CLIProxyAPI. Keduanya harus jalan:

```
CLIProxyAPI service  ←→  Dashboard service
(proxy API)               (web UI)
```

Set di Dashboard Variables:
```
CLIPROXYAPI_MANAGEMENT_URL = https://<cli-proxy-url>/v0/management
MANAGEMENT_API_KEY = key-yang-sama-di-kedua-service
```

Set di CLIProxyAPI Variables (atau config.yaml):
```
MANAGEMENT_API_KEY = key-yang-sama
```

---

## 🤖 Fitur Dashboard

- **Multi-user** dengan role Admin/User
- **AI Providers** — Gemini, Claude, OpenAI, Custom (Cline, Fireworks, dll)
- **OAuth Login** — Claude Code, Gemini CLI, Codex, Kiro, GitHub Copilot, Cursor
- **Usage Statistics** — chart token, cost, trends per provider
- **Quota Management** — monitor sisa quota per akun
- **Auth Files** — manage OAuth session tokens
- **Backup & Restore** — scheduled backup database
- **Cloud Sync** — sinkronisasi config antar device
- **Custom Providers** — tambah endpoint OpenAI-compatible apapun
- **Model Preferences** — exclude model tertentu per user
