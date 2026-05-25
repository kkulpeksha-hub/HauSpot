[hauspot_complete_v1.zip](https://github.com/user-attachments/files/28217215/hauspot_complete_v1.zip)

version: '3.9'

services:
  # ── PostgreSQL + PostGIS ────────────────────────────────────────────────
  postgres:
    image: postgis/postgis:16-3.4
    container_name: hauspot-db
    restart: unless-stopped
    environment:
      POSTGRES_DB: hauspot
      POSTGRES_USER: hauspot
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-hauspot_secret}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U hauspot -d hauspot"]
      interval: 10s
      timeout: 5s
      retries: 5

  # ── Redis ──────────────────────────────────────────────────────────────
  redis:
    image: redis:7-alpine
    container_name: hauspot-redis
    restart: unless-stopped
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      retries: 3

  # ── FastAPI backend ────────────────────────────────────────────────────
  backend:
    build:
      context: ./hauspot-api
      dockerfile: Dockerfile
    container_name: hauspot-api
    restart: unless-stopped
    environment:
      DATABASE_URL: postgresql+asyncpg://hauspot:${POSTGRES_PASSWORD:-hauspot_secret}@postgres:5432/hauspot
      REDIS_URL: redis://redis:6379/0
      SECRET_KEY: ${SECRET_KEY:-change_me_in_production}
      CORS_ORIGINS: '["http://localhost:3000","https://${VERCEL_URL:-localhost:3000}"]'
    ports:
      - "8000:8000"
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy

  # ── Next.js frontend ───────────────────────────────────────────────────
  frontend:
    build:
      context: .
      dockerfile: Dockerfile.frontend
    container_name: hauspot-web
    restart: unless-stopped
    environment:
      NEXT_PUBLIC_API_URL: http://localhost:8000
      NEXT_PUBLIC_WS_URL: ws://localhost:8000
    ports:
      - "3000:3000"
    depends_on:
      - backend

volumes:
  postgres_data:

FROM node:20-alpine AS base

# Dependencies
FROM base AS deps
RUN apk add --no-cache libc6-compat
WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm ci

# Builder
FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
ENV NEXT_TELEMETRY_DISABLED 1
RUN npm run build

# Runner
FROM base AS runner
WORKDIR /app
ENV NODE_ENV production
ENV NEXT_TELEMETRY_DISABLED 1
RUN addgroup --system --gid 1001 nodejs && adduser --system --uid 1001 nextjs
COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static
USER nextjs
EXPOSE 3000
ENV PORT 3000
CMD ["node", "server.js"]

/** @type {import('next').NextConfig} */
const nextConfig = {
  output: 'standalone',
  images: {
    remotePatterns: [
      { protocol: 'https', hostname: 'images.unsplash.com' },
      { protocol: 'https', hostname: 'placedog.net' },
    ],
  },
  async headers() {
    return [{
      source: '/api/:path*',
      headers: [
        { key: 'Access-Control-Allow-Origin', value: '*' },
        { key: 'Access-Control-Allow-Methods', value: 'GET,POST,PUT,DELETE,PATCH,OPTIONS' },
        { key: 'Access-Control-Allow-Headers', value: 'Content-Type, Authorization' },
      ],
    }]
  },
}
module.exports = nextConfig

{
  "name": "hauspot",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint"
  },
  "dependencies": {
    "next": "14.2.5",
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "framer-motion": "^11.3.8",
    "leaflet": "^1.9.4",
    "react-leaflet": "^4.2.1",
    "lucide-react": "^0.400.0"
  },
  "devDependencies": {
    "@types/leaflet": "^1.9.12",
    "@types/node": "^20.14.11",
    "@types/react": "^18.3.3",
    "@types/react-dom": "^18.3.0",
    "typescript": "^5.5.3"
  }
}

# 🐾 HauSpot — Bezpieczne Spacery z Psem

Aplikacja dla właścicieli psów z geofencingiem zagrożeń, Dog-Tinder i czatem real-time.

## ✨ Funkcje

- 🗺️ **Mapa geofencingowa** — CartoDB dark theme, alerty zagrożeń w promieniu 500m
- 🐾 **Dog-Tinder** — swipe karty psów z animacjami framer-motion
- 💬 **Czat real-time** — WebSocket z polling fallback, wskaźnik typing
- 👤 **Profil** — zarządzanie profilem psa i ustawieniami

---

## 🚀 Deploy na Vercel (ZALECANY — 5 minut)

### 1. Przygotowanie

```bash
# Upewnij się, że masz Node.js 20+ i Git
node --version
git --version
```

### 2. Wgraj projekt na GitHub

```bash
git init
git add .
git commit -m "HauSpot v1.0"
gh repo create hauspot --public --push
# lub użyj GitHub Desktop
```

### 3. Deploy na Vercel

1. Wejdź na **vercel.com** → "New Project"
2. Importuj repozytorium z GitHub
3. Framework: **Next.js** (auto-detected)
4. Kliknij **Deploy** — gotowe!

> **Tryb demo**: Aplikacja działa bez backendu używając mock danych.  
> Dane nie są zapisywane między sesjami, ale wszystkie funkcje są widoczne.

### Opcjonalnie — backend na Railway

```bash
# 1. Zainstaluj Railway CLI
npm install -g @railway/cli

# 2. Zaloguj się
railway login

# 3. Deploy całego stacku
railway up --docker-compose docker-compose.yml
```

---

## 💻 Lokalne uruchomienie

```bash
# Zainstaluj zależności
npm install

# Uruchom w trybie dev
npm run dev

# Otwórz http://localhost:3000
```

### Z pełnym backendem (FastAPI + PostgreSQL)

```bash
# Wymagania: Docker Desktop

cp .env.example .env.local
# Edytuj .env.local i ustaw hasła

docker compose up -d
# Frontend: http://localhost:3000
# Backend API: http://localhost:8000
# API docs: http://localhost:8000/docs
```

---

## 📁 Struktura projektu

```
hauspot/
├── app/
│   ├── map/          # Mapa z geofencingiem
│   ├── match/        # Dog-Tinder
│   ├── chat/         # Lista czatów + okno czatu
│   ├── profile/      # Profil psa
│   └── api/          # Next.js API routes (mock backend)
├── components/
│   ├── map/          # HauSpotMap, DogMarker, DangerMarker
│   ├── tinder/       # DogTinder, DogCard, MatchModal
│   ├── chat/         # ChatWindow, ChatList
│   └── layout/       # BottomNav (AppShell)
├── hooks/
│   ├── useGeolocation.ts   # GPS + geofencing
│   ├── useDogTinder.ts     # Stan swipe'owania
│   └── useWebSocket.ts     # WS + polling fallback
└── lib/
    ├── api.ts          # Warstwa API
    ├── constants.ts    # Kolory, stałe
    └── mock-data.ts    # Dane demo
```

---

## 🛠️ Stack technologiczny

| Warstwa   | Technologia                           |
|-----------|---------------------------------------|
| Frontend  | Next.js 14, React 18, TypeScript      |
| Mapa      | Leaflet + react-leaflet (CartoDB)     |
| Animacje  | Framer Motion                         |
| Czat      | WebSocket + polling fallback          |
| Backend   | FastAPI + SQLAlchemy + asyncpg        |
| Baza      | PostgreSQL 16 + PostGIS 3.4           |
| Cache/WS  | Redis (pub/sub)                       |
| Deploy    | Vercel (frontend) + Railway (backend) |

---

## 🔑 Zmienne środowiskowe

```env
# Opcjonalne — bez nich działa tryb demo
NEXT_PUBLIC_API_URL=https://twoj-backend.railway.app
NEXT_PUBLIC_WS_URL=wss://twoj-backend.railway.app
```

---

## 📸 Design System

- **Kolor główny**: `#F97316` (hau-orange)
- **Tło**: `#0F172A` (dark slate)
- **Font**: Nunito (Google Fonts)
- **Mapa**: CartoDB Dark tiles
- **Promień geofencingu**: 500m

---

*HauSpot — Projekt zaliczeniowy* 🐾

{
  "compilerOptions": {
    "target": "ES2017",
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "plugins": [{ "name": "next" }],
    "paths": { "@/*": ["./*"] }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}

{
  "framework": "nextjs",
  "buildCommand": "npm run build",
  "devCommand": "npm run dev",
  "installCommand": "npm install",
  "regions": ["fra1"]
}
