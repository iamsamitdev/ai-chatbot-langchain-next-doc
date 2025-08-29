# 🚀 Deployment Guide

คู่มือการ Deploy AI Chatbot ไปยัง Production Environment

## 📋 สารบัญ

1. [Vercel Deployment](#-vercel-deployment)
2. [Docker Container Deployment](#-docker-container-deployment)
3. [Environment Variables](#-environment-variables)
4. [Database Setup](#-database-setup)
5. [Performance Optimization](#-performance-optimization)
6. [Monitoring & Maintenance](#-monitoring--maintenance)
7. [Troubleshooting](#-troubleshooting)

---

## 🌐 Vercel Deployment

### Prerequisites
- ✅ Vercel Account
- ✅ GitHub/GitLab Repository
- ✅ Supabase Project
- ✅ OpenAI API Key

### 🚀 **Method 1: Deploy from GitHub (Recommended)**

#### Step 1: Push Code to GitHub
```bash
# เชื่อมต่อกับ GitHub repository
git remote add origin https://github.com/yourusername/my-langchain-chatbot.git
git push -u origin main
```

#### Step 2: Connect to Vercel
1. ไปที่ [vercel.com](https://vercel.com)
2. Login ด้วย GitHub account
3. คลิก "New Project"
4. เลือก repository "my-langchain-chatbot"
5. Configure settings:

```yaml
Framework Preset: Next.js
Root Directory: ./
Build Command: npm run build
Output Directory: .next
Install Command: npm install
```

#### Step 3: Environment Variables
เพิ่ม Environment Variables ใน Vercel Dashboard:

```env
# OpenAI Configuration
OPENAI_API_KEY=sk-your-openai-api-key

# Supabase Configuration
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key

# PostgreSQL Configuration (Supabase)
PG_HOST=your-db-host.supabase.co
PG_PORT=5432
PG_USER=postgres
PG_PASSWORD=your-db-password
PG_DATABASE=postgres

# Next.js Configuration
NEXTAUTH_URL=https://your-app-name.vercel.app
NEXTAUTH_SECRET=your-nextauth-secret
```

#### Step 4: Deploy
- คลิก "Deploy"
- รอประมาณ 2-3 นาที
- เสร็จแล้ว! 🎉

### 🔧 **Method 2: Deploy with Vercel CLI**

#### Step 1: Install Vercel CLI
```bash
npm install -g vercel
```

#### Step 2: Login
```bash
vercel login
```

#### Step 3: Deploy
```bash
# ไปที่ project directory
cd my-langchain-chatbot

# Deploy
vercel

# หรือ deploy production
vercel --prod
```

### ⚙️ **Vercel Configuration**

สร้างไฟล์ `vercel.json`:

```json
{
  "framework": "nextjs",
  "buildCommand": "npm run build",
  "devCommand": "npm run dev",
  "installCommand": "npm install",
  "functions": {
    "src/app/api/**/*.ts": {
      "maxDuration": 60
    }
  },
  "env": {
    "OPENAI_API_KEY": "@openai-api-key",
    "NEXT_PUBLIC_SUPABASE_URL": "@supabase-url",
    "NEXT_PUBLIC_SUPABASE_ANON_KEY": "@supabase-anon-key"
  },
  "regions": ["sin1"],
  "rewrites": [
    {
      "source": "/api/(.*)",
      "destination": "/api/$1"
    }
  ]
}
```

### 🎯 **Vercel Optimizations**

#### Performance Settings
```javascript
// next.config.ts
/** @type {import('next').NextConfig} */
const nextConfig = {
  experimental: {
    serverActions: {
      allowedOrigins: ["localhost:3000", "*.vercel.app"]
    }
  },
  images: {
    domains: ['your-domain.com']
  },
  env: {
    CUSTOM_KEY: process.env.CUSTOM_KEY,
  },
  // Enable compression
  compress: true,
  // Optimize fonts
  optimizeFonts: true,
  // Enable SWC minification
  swcMinify: true
}

module.exports = nextConfig
```

---

## 🐳 Docker Container Deployment

### 📦 **Dockerfile**

สร้างไฟล์ `Dockerfile`:

```dockerfile
# Use Node.js 18 Alpine as base image
FROM node:18-alpine AS base

# Install dependencies only when needed
FROM base AS deps
# Check https://github.com/nodejs/docker-node/tree/b4117f9333da4138b03a546ec926ef50a31506c3#nodealpine to understand why libc6-compat might be needed.
RUN apk add --no-cache libc6-compat
WORKDIR /app

# Install dependencies based on the preferred package manager
COPY package.json package-lock.json* ./
RUN npm ci --only=production

# Rebuild the source code only when needed
FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .

# Next.js collects completely anonymous telemetry data about general usage.
# Learn more here: https://nextjs.org/telemetry
# Uncomment the following line in case you want to disable telemetry during the build.
ENV NEXT_TELEMETRY_DISABLED 1

RUN npm run build

# Production image, copy all the files and run next
FROM base AS runner
WORKDIR /app

ENV NODE_ENV production
# Uncomment the following line in case you want to disable telemetry during runtime.
ENV NEXT_TELEMETRY_DISABLED 1

RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

COPY --from=builder /app/public ./public

# Set the correct permission for prerender cache
RUN mkdir .next
RUN chown nextjs:nodejs .next

# Automatically leverage output traces to reduce image size
# https://nextjs.org/docs/advanced-features/output-file-tracing
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs

EXPOSE 3000

ENV PORT 3000
# set hostname to localhost
ENV HOSTNAME "0.0.0.0"

# server.js is created by next build from the standalone output
# https://nextjs.org/docs/pages/api-reference/next-config-js/output
CMD ["node", "server.js"]
```

### 🐳 **Docker Compose**

สร้างไฟล์ `docker-compose.yml`:

```yaml
version: '3.8'

services:
  # Main Application
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - OPENAI_API_KEY=${OPENAI_API_KEY}
      - NEXT_PUBLIC_SUPABASE_URL=${NEXT_PUBLIC_SUPABASE_URL}
      - NEXT_PUBLIC_SUPABASE_ANON_KEY=${NEXT_PUBLIC_SUPABASE_ANON_KEY}
      - SUPABASE_SERVICE_ROLE_KEY=${SUPABASE_SERVICE_ROLE_KEY}
      - PG_HOST=${PG_HOST}
      - PG_PORT=${PG_PORT}
      - PG_USER=${PG_USER}
      - PG_PASSWORD=${PG_PASSWORD}
      - PG_DATABASE=${PG_DATABASE}
    depends_on:
      - postgres
    networks:
      - app-network
    restart: unless-stopped

  # PostgreSQL Database (Optional - use if not using Supabase)
  postgres:
    image: pgvector/pgvector:pg15
    environment:
      - POSTGRES_DB=chatbot
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=your_password
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql
    networks:
      - app-network
    restart: unless-stopped

  # Redis (Optional - for caching)
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    networks:
      - app-network
    restart: unless-stopped

volumes:
  postgres_data:
  redis_data:

networks:
  app-network:
    driver: bridge
```

### 📝 **Environment File**

สร้างไฟล์ `.env.production`:

```env
# Application
NODE_ENV=production
PORT=3000

# OpenAI
OPENAI_API_KEY=sk-your-openai-api-key

# Supabase
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key

# PostgreSQL
PG_HOST=postgres
PG_PORT=5432
PG_USER=postgres
PG_PASSWORD=your_password
PG_DATABASE=chatbot

# Redis (Optional)
REDIS_URL=redis://redis:6379
```

### 🚀 **Deployment Commands**

#### Build และ Run
```bash
# Build Docker image
docker build -t my-langchain-chatbot .

# Run container
docker run -p 3000:3000 --env-file .env.production my-langchain-chatbot

# หรือใช้ Docker Compose
docker-compose up -d
```

#### Production Deployment
```bash
# Build for production
docker-compose -f docker-compose.yml -f docker-compose.prod.yml up -d

# Check logs
docker-compose logs -f app

# Scale application
docker-compose up -d --scale app=3
```

### 🔧 **Docker Compose Override for Production**

สร้างไฟล์ `docker-compose.prod.yml`:

```yaml
version: '3.8'

services:
  app:
    restart: always
    environment:
      - NODE_ENV=production
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.app.rule=Host(`yourdomain.com`)"
      - "traefik.http.routers.app.tls=true"
      - "traefik.http.routers.app.tls.certresolver=letsencrypt"

  # Load Balancer (Traefik)
  traefik:
    image: traefik:v2.10
    command:
      - "--api.dashboard=true"
      - "--providers.docker=true"
      - "--entrypoints.web.address=:80"
      - "--entrypoints.websecure.address=:443"
      - "--certificatesresolvers.letsencrypt.acme.email=your-email@domain.com"
      - "--certificatesresolvers.letsencrypt.acme.storage=/letsencrypt/acme.json"
      - "--certificatesresolvers.letsencrypt.acme.httpchallenge=true"
      - "--certificatesresolvers.letsencrypt.acme.httpchallenge.entrypoint=web"
    ports:
      - "80:80"
      - "443:443"
      - "8080:8080"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - letsencrypt:/letsencrypt
    networks:
      - app-network

volumes:
  letsencrypt:
```

### 🌐 **Kubernetes Deployment (Advanced)**

สร้างไฟล์ `k8s/deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: langchain-chatbot
  namespace: default
spec:
  replicas: 3
  selector:
    matchLabels:
      app: langchain-chatbot
  template:
    metadata:
      labels:
        app: langchain-chatbot
    spec:
      containers:
      - name: chatbot
        image: your-registry/my-langchain-chatbot:latest
        ports:
        - containerPort: 3000
        env:
        - name: NODE_ENV
          value: "production"
        - name: OPENAI_API_KEY
          valueFrom:
            secretKeyRef:
              name: chatbot-secrets
              key: openai-api-key
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /api/health
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /api/health
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 5

---
apiVersion: v1
kind: Service
metadata:
  name: langchain-chatbot-service
spec:
  selector:
    app: langchain-chatbot
  ports:
  - protocol: TCP
    port: 80
    targetPort: 3000
  type: LoadBalancer
```

---

## 🔑 Environment Variables

### 📋 **Required Variables**

| Variable | Description | Example |
|----------|-------------|---------|
| `OPENAI_API_KEY` | OpenAI API Key | `sk-...` |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase Project URL | `https://xxx.supabase.co` |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase Anon Key | `eyJ...` |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase Service Role Key | `eyJ...` |
| `PG_HOST` | PostgreSQL Host | `db.xxx.supabase.co` |
| `PG_PORT` | PostgreSQL Port | `5432` |
| `PG_USER` | PostgreSQL User | `postgres` |
| `PG_PASSWORD` | PostgreSQL Password | `your_password` |
| `PG_DATABASE` | PostgreSQL Database | `postgres` |

### 🔒 **Optional Variables**

| Variable | Description | Default |
|----------|-------------|---------|
| `NEXTAUTH_SECRET` | NextAuth Secret | Auto-generated |
| `NEXTAUTH_URL` | Application URL | `http://localhost:3000` |
| `REDIS_URL` | Redis Connection URL | None |
| `NODE_ENV` | Environment | `development` |

### 🛡️ **Security Best Practices**

#### 1. Environment Variable Management
```bash
# Use different .env files for different environments
.env                 # Default
.env.local          # Local development (gitignored)
.env.development    # Development
.env.production     # Production
```

#### 2. Secret Management
```bash
# For Docker Secrets
echo "your-secret-key" | docker secret create openai_api_key -

# For Kubernetes
kubectl create secret generic chatbot-secrets \
  --from-literal=openai-api-key="sk-your-key" \
  --from-literal=supabase-key="your-key"
```

#### 3. Environment Validation
สร้างไฟล์ `src/lib/env.ts`:

```typescript
import { z } from 'zod'

const envSchema = z.object({
  OPENAI_API_KEY: z.string().min(1, "OpenAI API key is required"),
  NEXT_PUBLIC_SUPABASE_URL: z.string().url("Invalid Supabase URL"),
  NEXT_PUBLIC_SUPABASE_ANON_KEY: z.string().min(1, "Supabase anon key is required"),
  PG_HOST: z.string().min(1, "PostgreSQL host is required"),
  PG_PORT: z.coerce.number().default(5432),
  PG_USER: z.string().min(1, "PostgreSQL user is required"),
  PG_PASSWORD: z.string().min(1, "PostgreSQL password is required"),
  PG_DATABASE: z.string().min(1, "PostgreSQL database is required"),
})

export const env = envSchema.parse(process.env)
```

---

## 🗄️ Database Setup

### 🎯 **Supabase Setup (Recommended)**

#### 1. Create Supabase Project
1. ไปที่ [supabase.com](https://supabase.com)
2. สร้าง New Project
3. รอ setup เสร็จ (2-3 นาที)

#### 2. Enable pgvector Extension
```sql
-- ใน Supabase SQL Editor
CREATE EXTENSION IF NOT EXISTS vector;
```

#### 3. Run Database Migrations
```sql
-- Create tables for chat history
CREATE TABLE IF NOT EXISTS chat_sessions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title TEXT NOT NULL,
  user_id UUID NOT NULL,
  summary TEXT DEFAULT '',
  message_count INTEGER DEFAULT 0,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS chat_messages (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  session_id UUID NOT NULL REFERENCES chat_sessions(id) ON DELETE CASCADE,
  message JSONB NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Create tables for tool calling
CREATE TABLE IF NOT EXISTS products (
  id BIGINT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
  name TEXT NOT NULL,
  description TEXT,
  price DECIMAL(10,2) NOT NULL,
  stock INTEGER NOT NULL DEFAULT 0,
  category TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS sales (
  id BIGINT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
  product_id BIGINT NOT NULL REFERENCES products(id),
  quantity_sold INTEGER NOT NULL,
  unit_price DECIMAL(10,2) NOT NULL,
  total_price DECIMAL(10,2) NOT NULL,
  sale_date DATE NOT NULL DEFAULT CURRENT_DATE,
  customer_type TEXT DEFAULT 'retail',
  sales_channel TEXT DEFAULT 'online',
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Create table for vector embeddings
CREATE TABLE IF NOT EXISTS demo_documents (
  id BIGSERIAL PRIMARY KEY,
  content TEXT NOT NULL,
  metadata JSONB,
  embedding VECTOR(1536),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Create indexes
CREATE INDEX idx_chat_sessions_user_id ON chat_sessions(user_id);
CREATE INDEX idx_chat_messages_session_id ON chat_messages(session_id);
CREATE INDEX idx_products_name ON products USING gin(to_tsvector('simple', name));
CREATE INDEX idx_sales_product_id ON sales(product_id);
CREATE INDEX idx_sales_date ON sales(sale_date);

-- Vector search index
CREATE INDEX ON demo_documents 
USING ivfflat (embedding vector_cosine_ops)
WITH (lists = 100);

-- Metadata search index
CREATE INDEX idx_demo_documents_metadata 
ON demo_documents USING GIN (metadata);

-- RLS (Row Level Security)
ALTER TABLE chat_sessions ENABLE ROW LEVEL SECURITY;
ALTER TABLE chat_messages ENABLE ROW LEVEL SECURITY;
ALTER TABLE demo_documents ENABLE ROW LEVEL SECURITY;

-- Policies
CREATE POLICY "Users can see own sessions" ON chat_sessions
  FOR ALL USING (auth.uid() = user_id);

CREATE POLICY "Users can see own messages" ON chat_messages
  FOR ALL USING (auth.uid() IN (
    SELECT user_id FROM chat_sessions WHERE id = session_id
  ));

CREATE POLICY "Enable read access for all users" ON demo_documents
  FOR SELECT USING (true);

CREATE POLICY "Enable insert for authenticated users" ON demo_documents
  FOR INSERT WITH CHECK (true);
```

#### 4. Seed Sample Data
```sql
-- Insert sample products
INSERT INTO products (name, description, price, stock, category) VALUES
('MacBook Pro M3', 'แล็ปท็อปประสิทธิภาพสูงสำหรับมือโปร', 79900.00, 15, 'laptop'),
('iPhone 15 Pro Max', 'สมาร์ทโฟนรุ่นล่าสุดจาก Apple', 45900.00, 8, 'smartphone'),
('Gaming Mouse Pro', 'เมาส์เกมมิ่งไร้สาย ตอบสนองฉับไว', 2800.00, 50, 'gaming'),
('Monitor 4K 27"', 'จอมอนิเตอร์ 4K ขนาด 27 นิ้ว', 15900.00, 12, 'monitor'),
('Espresso Machine Deluxe', 'เครื่องชงกาแฟเอสเปรสโซ่อัตโนมัติ', 25900.00, 5, 'appliance');

-- Insert sample sales
INSERT INTO sales (product_id, quantity_sold, unit_price, total_price, sale_date, customer_type, sales_channel) VALUES
(1, 2, 79900.00, 159800.00, '2024-12-01', 'retail', 'online'),
(2, 1, 45900.00, 45900.00, '2024-12-01', 'wholesale', 'store'),
(3, 5, 2800.00, 14000.00, '2024-12-02', 'retail', 'online'),
(1, 1, 79900.00, 79900.00, '2024-12-15', 'retail', 'store'),
(4, 2, 15900.00, 31800.00, '2024-12-20', 'retail', 'online');
```

### 🐘 **Self-hosted PostgreSQL**

#### Docker Setup
```yaml
# In docker-compose.yml
services:
  postgres:
    image: pgvector/pgvector:pg15
    environment:
      POSTGRES_DB: chatbot
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: your_password
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql
```

#### Manual Setup
```bash
# Install PostgreSQL with pgvector
sudo apt update
sudo apt install postgresql postgresql-contrib

# Install pgvector extension
cd /tmp
git clone https://github.com/pgvector/pgvector.git
cd pgvector
make
sudo make install

# Create database
sudo -u postgres createdb chatbot
sudo -u postgres psql chatbot -c "CREATE EXTENSION vector;"
```

---

## ⚡ Performance Optimization

### 🚀 **Next.js Optimizations**

#### 1. Output Configuration
```javascript
// next.config.ts
module.exports = {
  output: 'standalone',
  experimental: {
    outputFileTracingRoot: path.join(__dirname, '../../'),
  },
  images: {
    unoptimized: true, // For static exports
  },
}
```

#### 2. Bundle Analysis
```bash
# Install bundle analyzer
npm install @next/bundle-analyzer

# Analyze bundle
ANALYZE=true npm run build
```

#### 3. Caching Strategy
```typescript
// src/lib/cache.ts
import { unstable_cache } from 'next/cache'

export const getCachedEmbeddings = unstable_cache(
  async (text: string) => {
    // Your embedding logic
  },
  ['embeddings'],
  { 
    revalidate: 3600, // 1 hour
    tags: ['embeddings'] 
  }
)
```

### 🐳 **Docker Optimizations**

#### 1. Multi-stage Build
```dockerfile
# Use specific Node version
FROM node:18.17.0-alpine AS base

# Enable corepack for package managers
RUN corepack enable

# Use BuildKit for faster builds
# syntax=docker/dockerfile:1.4
```

#### 2. Layer Caching
```dockerfile
# Copy package files first for better caching
COPY package*.json ./
COPY .npmrc ./
RUN npm ci --only=production

# Copy source code last
COPY . .
```

#### 3. Image Size Optimization
```bash
# Use Alpine Linux
FROM node:18-alpine

# Remove unnecessary packages
RUN apk del --purge alpine-sdk

# Use .dockerignore
echo "node_modules\n.git\n.next\nREADME.md" > .dockerignore
```

### 🌐 **Database Optimizations**

#### Connection Pooling
```typescript
// src/lib/db.ts
import { Pool } from 'pg'

const pool = new Pool({
  host: process.env.PG_HOST,
  port: Number(process.env.PG_PORT),
  user: process.env.PG_USER,
  password: process.env.PG_PASSWORD,
  database: process.env.PG_DATABASE,
  max: 20, // Maximum number of connections
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000,
})
```

#### Query Optimization
```sql
-- Add database indexes
CREATE INDEX CONCURRENTLY idx_chat_sessions_created_at 
ON chat_sessions(created_at DESC);

CREATE INDEX CONCURRENTLY idx_demo_documents_embedding_cosine 
ON demo_documents USING ivfflat (embedding vector_cosine_ops);

-- Analyze query performance
EXPLAIN ANALYZE SELECT * FROM chat_sessions WHERE user_id = $1;
```

---

## 📊 Monitoring & Maintenance

### 🔍 **Health Checks**

สร้างไฟล์ `src/app/api/health/route.ts`:

```typescript
import { NextResponse } from 'next/server'
import { createClient } from '@/lib/server'

export async function GET() {
  try {
    // Check database connection
    const supabase = await createClient()
    const { data, error } = await supabase
      .from('chat_sessions')
      .select('id')
      .limit(1)
    
    if (error) throw error

    // Check OpenAI API
    const openaiHealthy = !!process.env.OPENAI_API_KEY

    return NextResponse.json({
      status: 'healthy',
      timestamp: new Date().toISOString(),
      services: {
        database: 'healthy',
        openai: openaiHealthy ? 'healthy' : 'unhealthy',
      }
    })
  } catch (error) {
    return NextResponse.json(
      {
        status: 'unhealthy',
        error: error instanceof Error ? error.message : 'Unknown error'
      },
      { status: 500 }
    )
  }
}
```

### 📈 **Logging**

```typescript
// src/lib/logger.ts
export const logger = {
  info: (message: string, data?: any) => {
    console.log(`[INFO] ${new Date().toISOString()} - ${message}`, data)
  },
  error: (message: string, error?: any) => {
    console.error(`[ERROR] ${new Date().toISOString()} - ${message}`, error)
  },
  warn: (message: string, data?: any) => {
    console.warn(`[WARN] ${new Date().toISOString()} - ${message}`, data)
  }
}
```

### 🚨 **Error Tracking**

#### Sentry Integration
```bash
npm install @sentry/nextjs
```

```typescript
// sentry.client.config.ts
import * as Sentry from '@sentry/nextjs'

Sentry.init({
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
  environment: process.env.NODE_ENV,
  tracesSampleRate: 1.0,
})
```

### 📊 **Metrics Dashboard**

#### Prometheus + Grafana
```yaml
# docker-compose.monitoring.yml
services:
  prometheus:
    image: prom/prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml

  grafana:
    image: grafana/grafana
    ports:
      - "3001:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - grafana_data:/var/lib/grafana

volumes:
  grafana_data:
```

---

## 🔧 Troubleshooting

### ❌ **Common Issues**

#### 1. Build Failures

**Error**: `Module not found: Can't resolve '@/lib/...'`

**Solution**:
```json
// tsconfig.json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

#### 2. Environment Variables Not Loading

**Error**: `OPENAI_API_KEY is not defined`

**Solution**:
```bash
# Check if .env files are properly loaded
console.log('Environment check:', {
  NODE_ENV: process.env.NODE_ENV,
  OPENAI_API_KEY: process.env.OPENAI_API_KEY ? 'SET' : 'NOT SET'
})
```

#### 3. Database Connection Issues

**Error**: `connection refused`

**Solution**:
```typescript
// Add connection retry logic
import { Pool } from 'pg'

const pool = new Pool({
  // ... config
  retryDelay: 1000,
  max: 10,
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000,
})

pool.on('error', (err) => {
  console.error('Database connection error:', err)
})
```

#### 4. Docker Build Issues

**Error**: `ENOSPC: no space left on device`

**Solution**:
```bash
# Clean Docker system
docker system prune -a

# Increase Docker disk space
# Docker Desktop → Settings → Resources → Disk image size
```

#### 5. Memory Issues

**Error**: `JavaScript heap out of memory`

**Solution**:
```bash
# Increase Node.js memory limit
NODE_OPTIONS="--max-old-space-size=4096" npm run build

# Or in Dockerfile
ENV NODE_OPTIONS="--max-old-space-size=4096"
```

### 🐛 **Debug Commands**

```bash
# Check application logs
docker-compose logs -f app

# Check database connectivity
docker-compose exec postgres psql -U postgres -d chatbot -c "SELECT version();"

# Monitor resource usage
docker stats

# Check Next.js build info
npm run build 2>&1 | tee build.log

# Test API endpoints
curl -X GET http://localhost:3000/api/health
```

### 🔍 **Performance Debugging**

```typescript
// Add performance monitoring
export default async function handler(req: NextRequest) {
  const start = Date.now()
  
  try {
    // Your API logic here
    const result = await processRequest(req)
    
    const duration = Date.now() - start
    console.log(`API completed in ${duration}ms`)
    
    return result
  } catch (error) {
    const duration = Date.now() - start
    console.error(`API failed after ${duration}ms:`, error)
    throw error
  }
}
```

---

## ✅ **Pre-deployment Checklist**

### 🔒 **Security**
- [ ] Environment variables are properly set
- [ ] Database has proper authentication
- [ ] API keys are not exposed in client-side code
- [ ] CORS is properly configured
- [ ] Rate limiting is enabled

### 🚀 **Performance**
- [ ] Bundle size is optimized
- [ ] Database queries are optimized
- [ ] Caching is properly configured
- [ ] CDN is set up for static assets
- [ ] Compression is enabled

### 🧪 **Testing**
- [ ] All API endpoints work
- [ ] Database connections are stable
- [ ] Chat functionality works end-to-end
- [ ] Document loading works
- [ ] Tool calling functions properly

### 📊 **Monitoring**
- [ ] Health check endpoint is working
- [ ] Logging is properly configured
- [ ] Error tracking is set up
- [ ] Performance monitoring is enabled

### 📝 **Documentation**
- [ ] Environment variables are documented
- [ ] Deployment process is documented
- [ ] Troubleshooting guide is available
- [ ] API documentation is up to date

---

## 🎉 **Conclusion**

ด้วยคู่มือนี้ คุณจะสามารถ deploy AI Chatbot ได้ทั้งบน Vercel และ Docker Container พร้อมด้วยการปรับแต่งประสิทธิภาพและการ monitor ระบบ

### 🌟 **Recommended Deployment Stack:**

**สำหรับ Prototype/Demo:**
- ✅ Vercel + Supabase
- ✅ ง่าย รวดเร็ว
- ✅ Auto-scaling

**สำหรับ Production:**
- ✅ Docker + Kubernetes
- ✅ Self-hosted Database
- ✅ Full control

**สำหรับ Enterprise:**
- ✅ Multi-region deployment
- ✅ Load balancers
- ✅ Comprehensive monitoring

มีคำถามเพิ่มเติมเกี่ยวกับ deployment? สามารถดู troubleshooting guide หรือติดต่อทีมพัฒนาได้! 🚀