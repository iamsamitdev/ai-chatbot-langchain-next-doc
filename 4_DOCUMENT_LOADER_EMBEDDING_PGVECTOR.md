# 📚 Document Loader, Embedding & PGVector Setup Guide

คู่มือการตั้งค่าระบบโหลดเอกสาร สร้าง Embeddings และใช้งาน PGVector ใน Supabase สำหรับ AI Chatbot

## 📋 สารบัญ

1. [ภาพรวมระบบ](#ภาพรวมระบบ)
2. [การเตรียม Environment](#การเตรียม-environment)
3. [การตั้งค่า Supabase Database](#การตั้งค่า-supabase-database)
4. [การเตรียมโครงสร้างโปรเจ็กต์](#การเตรียมโครงสร้างโปรเจ็กต์)
5. [การใช้งาน API](#การใช้งาน-api)
6. [การทดสอบระบบ](#การทดสอบระบบ)
7. [Performance Optimization: CacheBackedEmbeddings](#performance-optimization-cachebackedembeddings)
8. [การแก้ไขปัญหา](#การแก้ไขปัญหา)

---

## 🎯 ภาพรวมระบบ

ระบบนี้ช่วยให้ AI Chatbot สามารถ:
- โหลดเอกสารจากไฟล์ `.txt` และ `.csv`
- แปลงข้อความเป็น Vector Embeddings ด้วย OpenAI
- **ใช้ CacheBackedEmbeddings เพื่อเพิ่มประสิทธิภาพและลดต้นทุน**
- เก็บข้อมูลใน Supabase โดยใช้ pgvector extension
- ค้นหาเอกสารที่เกี่ยวข้องด้วย Similarity Search

### 🏗️ สถาปัตยกรรมระบบ

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Documents     │───▶│   Text Splitter  │───▶│   OpenAI        │
│   (.txt, .csv)  │    │   (Chunking)     │    │   Embeddings    │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                                         │
                                                         ▼
┌─────────────────┐                               ┌─────────────────┐
│  Cache Store    │◀──────────────────────────────│ CacheBackedEmb  │
│ (InMemoryStore) │                               │   (⚡ Caching)  │
└─────────────────┘                               └─────────────────┘
                                                         │
                                                         ▼
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Vector Store  │◀───│   Supabase       │◀───│   Vector Data   │
│   (pgvector)    │    │   Database       │    │   (1536 dims)   │
└─────────────────┘    └──────────────────┘    └─────────────────┘
```

---

## 🔧 การเตรียม Environment

### 1. ติดตั้ง Dependencies

```bash
npm install @langchain/community @langchain/openai langchain d3-dsv@2
```

**Dependencies สำคัญ:**
- `@langchain/community`: Document loaders และ vector stores
- `@langchain/openai`: OpenAI embeddings
- `langchain`: Core LangChain functionality
- `d3-dsv@2`: สำหรับการอ่านไฟล์ CSV (แก้ไข dsvFormat error)

### 2. ตั้งค่า Environment Variables

เพิ่มใน `.env.local`:

```env
# OpenAI API สำหรับ Embeddings
OPENAI_API_KEY=sk-your-openai-api-key

# Supabase Configuration
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key

# Database Connection (Optional)
PG_HOST=your-db-host.supabase.co
PG_PORT=5432
PG_USER=postgres
PG_PASSWORD=your-db-password
PG_DATABASE=postgres
```

---

## 🗄️ การตั้งค่า Supabase Database

> 💡 **สำคัญ**: ให้รัน SQL commands ทีละ step เพื่อตรวจสอบว่าแต่ละขั้นตอนสำเร็จก่อนดำเนินการต่อ

### Step 1: เปิดใช้งาน pgvector Extension

เข้าไปที่ Supabase Dashboard > SQL Editor และรันคำสั่ง:

```sql
-- เปิดใช้งาน pgvector extension
CREATE EXTENSION IF NOT EXISTS vector;
```

### Step 2: สร้างตาราง demo_documents

```sql
-- สร้างตารางสำหรับเก็บ documents และ embeddings
CREATE TABLE demo_documents (
  id BIGSERIAL PRIMARY KEY,
  content TEXT NOT NULL,
  metadata JSONB,
  embedding VECTOR(1536) -- ขนาด 1536 dimensions สำหรับ OpenAI text-embedding-3-small
);
```

### Step 3: สร้าง Index สำหรับการค้นหา

```sql
-- สร้าง index สำหรับการค้นหา vector แบบ cosine similarity
CREATE INDEX ON demo_documents 
USING ivfflat (embedding vector_cosine_ops)
WITH (lists = 100);

-- สร้าง index สำหรับ metadata เพื่อการค้นหาที่เร็วขึ้น
CREATE INDEX idx_demo_documents_metadata 
ON demo_documents USING GIN (metadata);

-- สร้าง index สำหรับ content search (ใช้ 'simple' แทน 'thai')
CREATE INDEX idx_demo_documents_content 
ON demo_documents USING gin(to_tsvector('simple', content));
```

> ⚠️ **หมายเหตุ**: ใช้ `'simple'` แทน `'thai'` เพราะ Supabase ไม่รองรับ Thai text search configuration โดยค่าเริ่มต้น

### Step 4: สร้าง RPC Function สำหรับการค้นหา

```sql
-- สร้าง function สำหรับ similarity search
CREATE OR REPLACE FUNCTION match_documents(
  filter jsonb,
  match_count int,
  query_embedding vector(1536)
)
RETURNS TABLE (
  id BIGINT,
  content TEXT,
  metadata JSONB,
  similarity FLOAT
)
LANGUAGE SQL STABLE
AS $$
  select
    d.id,
    d.content,
    d.metadata,
    1 - (d.embedding <=> query_embedding) as similarity  -- distance -> similarity
  from public.demo_documents d
  where (filter is null or filter = '{}'::jsonb or d.metadata @> filter)
  order by d.embedding <=> query_embedding
  limit match_count;
$$;
```

### Step 5: ให้สิทธิ์เรียกใช้ RPC Function

```sql
-- ให้สิทธิ์เรียกใช้ RPC (สำคัญ)
grant execute on function public.match_documents(jsonb, int, vector) to anon, authenticated;
```

### Step 6: ตั้งค่า Row Level Security (RLS)

```sql
-- เปิดใช้งาน RLS
ALTER TABLE demo_documents ENABLE ROW LEVEL SECURITY;

-- สร้าง policy สำหรับการเข้าถึงข้อมูล
CREATE POLICY "Enable read access for all users" 
ON demo_documents FOR SELECT USING (true);

CREATE POLICY "Enable insert for authenticated users" 
ON demo_documents FOR INSERT WITH CHECK (true);

CREATE POLICY "Enable delete for authenticated users" 
ON demo_documents FOR DELETE USING (true);
```

### Step 7: ตั้งค่า Performance (Optional)

```sql
-- เพิ่มประสิทธิภาพ database
ALTER SYSTEM SET max_connections = 200;
ALTER SYSTEM SET shared_buffers = '256MB';
ALTER SYSTEM SET effective_cache_size = '1GB';
```

### 🚀 **Complete SQL Setup Script**

สำหรับความสะดวก คุณสามารถรัน SQL Script ทั้งหมดพร้อมกันได้:

```sql
-- === Complete Supabase Database Setup ===

-- เปิดใช้งาน pgvector extension
CREATE EXTENSION IF NOT EXISTS vector;

-- สร้างตารางสำหรับเก็บ documents และ embeddings
CREATE TABLE demo_documents (
  id BIGSERIAL PRIMARY KEY,
  content TEXT NOT NULL,
  metadata JSONB,
  embedding VECTOR(1536) -- ขนาด 1536 dimensions สำหรับ OpenAI text-embedding-3-small
);

-- สร้าง index สำหรับการค้นหา vector แบบ cosine similarity
CREATE INDEX ON demo_documents 
USING ivfflat (embedding vector_cosine_ops)
WITH (lists = 100);

-- สร้าง index สำหรับ metadata เพื่อการค้นหาที่เร็วขึ้น
CREATE INDEX idx_demo_documents_metadata 
ON demo_documents USING GIN (metadata);

-- สร้าง index สำหรับ content search (ใช้ 'simple' แทน 'thai')
CREATE INDEX idx_demo_documents_content 
ON demo_documents USING gin(to_tsvector('simple', content));

-- สร้าง function สำหรับ similarity search
CREATE OR REPLACE FUNCTION match_documents(
  filter jsonb,
  match_count int,
  query_embedding vector(1536)
)
RETURNS TABLE (
  id BIGINT,
  content TEXT,
  metadata JSONB,
  similarity FLOAT
)
LANGUAGE SQL STABLE
AS $$
  select
    d.id,
    d.content,
    d.metadata,
    1 - (d.embedding <=> query_embedding) as similarity  -- distance -> similarity
  from public.demo_documents d
  where (filter is null or filter = '{}'::jsonb or d.metadata @> filter)
  order by d.embedding <=> query_embedding
  limit match_count;
$$;

-- ให้สิทธิ์เรียกใช้ RPC (สำคัญ)
grant execute on function public.match_documents(jsonb, int, vector) to anon, authenticated;

-- เปิดใช้งาน RLS
ALTER TABLE demo_documents ENABLE ROW LEVEL SECURITY;

-- สร้าง policy สำหรับการเข้าถึงข้อมูล
CREATE POLICY "Enable read access for all users" 
ON demo_documents FOR SELECT USING (true);

CREATE POLICY "Enable insert for authenticated users" 
ON demo_documents FOR INSERT WITH CHECK (true);

CREATE POLICY "Enable delete for authenticated users" 
ON demo_documents FOR DELETE USING (true);

-- แสดงข้อความเสร็จสิ้น
SELECT 'Database setup completed successfully!' as status;
```

---

## 📁 การเตรียมโครงสร้างโปรเจ็กต์

### 1. สร้างโครงสร้างโฟลเดอร์

```
my-langchain-chatbot/
├── data/
│   ├── text_csv/
│   │   ├── information.txt      # ข้อมูลร้าน
│   │   ├── product.csv          # ข้อมูลสินค้า
│   │   └── sale.csv             # ข้อมูลการขาย
│   └── (ไฟล์อื่นๆ)
├── src/app/api/
│   └── document_loader_embeding_pgvector/
│       └── text_csv/
│           └── route.ts         # API Endpoint
```

### 2. เตรียมข้อมูลตัวอย่าง

#### `data/text_csv/information.txt`
```
ชื่อร้าน: เทคโนโลยี สมาร์ท สโตร์
ที่อยู่: 123 ถนนเทคโนโลยี แขวงนวัตกรรม เขตดิจิทัล กรุงเทพมหานคร 10400
โทรศัพท์: 02-123-4567
...
```

#### `data/text_csv/product.csv`
```csv
id,name,description,price,stock,category
1,iPhone 15 Pro Max,สมาร์ทโฟนรุ่นล่าสุดจาก Apple,45900,15,smartphone
2,MacBook Pro M3,แล็ปท็อปสำหรับงานหะ,89900,8,laptop
...
```

#### `data/text_csv/sale.csv`
```csv
id,product_id,product_name,sale_date,quantity,unit_price,total_price,customer_type,sales_channel
1,1,iPhone 15 Pro Max,2024-12-01,2,45900,91800,retail,online
2,3,Samsung Galaxy S24,2024-12-01,1,32900,32900,wholesale,store
...
```

---

## 🚀 การใช้งาน API

### API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/document_loader_embeding_pgvector/text_csv` | โหลดเอกสารและสร้าง embeddings (ลบข้อมูลเก่าก่อนอัตโนมัติ) |
| POST | `/api/document_loader_embeding_pgvector/text_csv` | ค้นหาเอกสารที่คล้ายกัน |
| PUT | `/api/document_loader_embeding_pgvector/text_csv` | ดูสถิติข้อมูลใน vector store |
| DELETE | `/api/document_loader_embeding_pgvector/text_csv` | ลบข้อมูลทั้งหมด |

### 1. โหลดเอกสารและสร้าง Embeddings (ป้องกันข้อมูลซ้ำ)

**Linux/macOS:**
```bash
curl -X GET http://localhost:3000/api/document_loader_embeding_pgvector/text_csv
```

**Windows PowerShell:**
```powershell
Invoke-RestMethod -Uri "http://localhost:3000/api/document_loader_embeding_pgvector/text_csv" -Method GET
```

**ฟีเจอร์ป้องกันข้อมูลซ้ำ:**
- ✅ ตรวจสอบและลบข้อมูลเก่าอัตโนมัติก่อนโหลดใหม่
- ✅ แสดงจำนวนข้อมูลที่ลบและเพิ่มใหม่
- ✅ ป้องกันผลลัพธ์ซ้ำซ้อนในการค้นหา

**Response (ครั้งแรก):**
```json
{
  "message": "สำเร็จ! สร้างและเก็บ 45 chunks จาก 3 เอกสาร",
  "stats": {
    "previous_records": 0,
    "new_records": 45,
    "total_documents": 3,
    "total_chunks": 45,
    "files_processed": [
      {
        "filename": "information.txt",
        "chunks": 12,
        "total_chars": 2456
      },
      {
        "filename": "product.csv",
        "chunks": 18,
        "total_chars": 3210
      },
      {
        "filename": "sale.csv",
        "chunks": 15,
        "total_chars": 2890
      }
    ],
    "embedding_model": "text-embedding-3-small",
    "vector_dimensions": 1536,
    "timestamp": "2024-12-15T10:30:45.123Z"
  },
  "success": true
}
```

**Response (เรียกซ้ำ):**
```json
{
  "message": "สำเร็จ! ลบข้อมูลเก่า 45 records และสร้างและเก็บ 45 chunks จาก 3 เอกสาร",
  "stats": {
    "previous_records": 45,
    "new_records": 45,
    "total_documents": 3,
    "total_chunks": 45,
    "files_processed": [...]
  },
  "success": true
}
```

### 2. ค้นหาเอกสารที่เกี่ยวข้อง

**Linux/macOS:**
```bash
curl -X POST http://localhost:3000/api/document_loader_embeding_pgvector/text_csv \
  -H "Content-Type: application/json" \
  -d '{
    "query": "MacBook Pro M3 ราคา",
    "limit": 5
  }'
```

**Windows PowerShell:**
```powershell
$body = @{
    query = "MacBook Pro M3 ราคา"
    limit = 5
} | ConvertTo-Json

Invoke-RestMethod -Uri "http://localhost:3000/api/document_loader_embeding_pgvector/text_csv" `
  -Method POST `
  -ContentType "application/json" `
  -Body $body
```

**Response:**
```json
{
  "query": "MacBook Pro M3 ราคา",
  "results_count": 3,
  "results": [
    {
      "rank": 1,
      "content": "2,MacBook Pro M3,แล็ปท็อปสำหรับงานหนัก พร้อม M3 chip,89900,8,laptop",
      "metadata": {
        "filename": "product.csv",
        "type": "csv",
        "chunk_index": 5,
        "similarity": 0.89
      },
      "relevance_score": 0.89
    }
  ],
  "success": true
}
```

### 3. ดูสถิติข้อมูลใน Vector Store (ใหม่!)

**Linux/macOS:**
```bash
curl -X PUT http://localhost:3000/api/document_loader_embeding_pgvector/text_csv
```

**Windows PowerShell:**
```powershell
Invoke-RestMethod -Uri "http://localhost:3000/api/document_loader_embeding_pgvector/text_csv" -Method PUT
```

**Response:**
```json
{
  "message": "พบข้อมูล 45 records จาก 3 ไฟล์",
  "stats": {
    "total_records": 45,
    "files_breakdown": [
      {
        "filename": "information.txt",
        "type": "text",
        "chunks": 12,
        "total_chars": 2456
      },
      {
        "filename": "product.csv",
        "type": "csv",
        "chunks": 18,
        "total_chars": 3210
      },
      {
        "filename": "sale.csv",
        "type": "csv",
        "chunks": 15,
        "total_chars": 2890
      }
    ],
    "files_count": 3,
    "timestamp": "2024-12-15T10:35:20.789Z"
  },
  "success": true
}
```

### 4. ลบข้อมูลทั้งหมด (ปรับปรุงแล้ว)

**Linux/macOS:**
```bash
curl -X DELETE http://localhost:3000/api/document_loader_embeding_pgvector/text_csv
```

**Windows PowerShell:**
```powershell
Invoke-RestMethod -Uri "http://localhost:3000/api/document_loader_embeding_pgvector/text_csv" -Method DELETE
```

**Response (มีข้อมูล):**
```json
{
  "message": "ลบข้อมูลใน vector store สำเร็จ - ลบไป 45 records",
  "deleted_records": 45,
  "timestamp": "2024-12-15T10:40:15.123Z",
  "success": true
}
```

**Response (ไม่มีข้อมูล):**
```json
{
  "message": "ไม่พบข้อมูลในฐานข้อมูล - ไม่มีอะไรให้ลบ",
  "deleted_records": 0,
  "success": true
}
```

---

## 🔄 การเรียกซ้ำและการจัดการข้อมูล

### ⚠️ **สิ่งที่เกิดขึ้นเมื่อเรียก GET API ซ้ำ**

**ก่อนการปรับปรุง (ปัญหาเดิม):**
```bash
# เรียกครั้งที่ 1: 45 records
# เรียกครั้งที่ 2: 90 records (ข้อมูลซ้ำ!)
# เรียกครั้งที่ 3: 135 records (ข้อมูลซ้ำเยอะขึ้น!)
```

**หลังการปรับปรุง (แก้ไขแล้ว):**
```bash
# เรียกครั้งที่ 1: 45 records
# เรียกครั้งที่ 2: 45 records (ลบข้อมูลเก่า + โหลดใหม่)
# เรียกครั้งที่ 3: 45 records (ลบข้อมูลเก่า + โหลดใหม่)
```

### 📝 **เมื่อไหร่ต้องเรียก GET API ใหม่**

#### ✅ **จำเป็นต้องเรียกใหม่เมื่อ:**
1. **แก้ไขไฟล์ document** ใน `data/text_csv/`
   - เปลี่ยนราคาสินค้าใน `product.csv`
   - อัปเดตข้อมูลร้านใน `information.txt`
   - เพิ่มข้อมูลการขายใน `sale.csv`

2. **เพิ่มไฟล์ใหม่** ในโฟลเดอร์ `data/text_csv/`

3. **ลบไฟล์** ออกจากโฟลเดอร์ `data/text_csv/`

#### ❌ **ไม่จำเป็นต้องเรียกใหม่เมื่อ:**
- แค่ค้นหาข้อมูล (ใช้ POST API)
- ดูสถิติ (ใช้ PUT API)
- ข้อมูลยังไม่มีการเปลี่ยนแปลง

### 🎯 **ตัวอย่างสถานการณ์จริง:**

#### **สถานการณ์ที่ 1: อัปเดตราคาสินค้า**

**Linux/macOS:**
```bash
# 1. แก้ไข product.csv: MacBook Pro M3 จาก 89,900 → 79,900 บาท
# 2. เรียก GET API เพื่ออัปเดต embeddings
curl -X GET http://localhost:3000/api/document_loader_embeding_pgvector/text_csv

# 3. ทดสอบการค้นหา
curl -X POST http://localhost:3000/api/document_loader_embeding_pgvector/text_csv \
  -H "Content-Type: application/json" \
  -d '{"query": "MacBook Pro M3 ราคา", "limit": 3}'
```

**Windows PowerShell:**
```powershell
# 1. แก้ไข product.csv: MacBook Pro M3 จาก 89,900 → 79,900 บาท
# 2. เรียก GET API เพื่ออัปเดต embeddings
Invoke-RestMethod -Uri "http://localhost:3000/api/document_loader_embeding_pgvector/text_csv" -Method GET

# 3. ทดสอบการค้นหา
$body = @{ query = "MacBook Pro M3 ราคา"; limit = 3 } | ConvertTo-Json
Invoke-RestMethod -Uri "http://localhost:3000/api/document_loader_embeding_pgvector/text_csv" `
  -Method POST -ContentType "application/json" -Body $body
```

#### **สถานการณ์ที่ 2: เพิ่มสินค้าใหม่**

**Linux/macOS:**
```bash
# 1. เพิ่มสินค้าใหม่ใน product.csv
# 2. เรียก GET API เพื่อโหลดข้อมูลใหม่
curl -X GET http://localhost:3000/api/document_loader_embeding_pgvector/text_csv

# 3. ตรวจสอบสถิติ
curl -X PUT http://localhost:3000/api/document_loader_embeding_pgvector/text_csv
```

**Windows PowerShell:**
```powershell
# 1. เพิ่มสินค้าใหม่ใน product.csv
# 2. เรียก GET API เพื่อโหลดข้อมูลใหม่
Invoke-RestMethod -Uri "http://localhost:3000/api/document_loader_embeding_pgvector/text_csv" -Method GET

# 3. ตรวจสอบสถิติ
Invoke-RestMethod -Uri "http://localhost:3000/api/document_loader_embeding_pgvector/text_csv" -Method PUT
```

---

## 🧪 การทดสอบระบบ

### 1. ตรวจสอบการโหลดเอกสาร

**Linux/macOS:**
```bash
# ตรวจสอบว่ามีไฟล์ในโฟลเดอร์ data/ หรือไม่
ls ./data/text_csv/

# ทดสอบ API โหลดเอกสาร
curl -X GET http://localhost:3000/api/document_loader_embeding_pgvector/text_csv
```

**Windows PowerShell:**
```powershell
# ตรวจสอบว่ามีไฟล์ในโฟลเดอร์ data/ หรือไม่
Get-ChildItem .\data\text_csv\

# ทดสอบ API โหลดเอกสาร
Invoke-RestMethod -Uri "http://localhost:3000/api/document_loader_embeding_pgvector/text_csv" -Method GET
```

### 2. ทดสอบการค้นหา

**Linux/macOS:**
```bash
# ค้นหาข้อมูลสินค้า
curl -X POST http://localhost:3000/api/document_loader_embeding_pgvector/text_csv \
  -H "Content-Type: application/json" \
  -d '{"query": "iPhone ราคา", "limit": 3}'

# ค้นหาข้อมูลร้าน
curl -X POST http://localhost:3000/api/document_loader_embeding_pgvector/text_csv \
  -H "Content-Type: application/json" \
  -d '{"query": "ที่อยู่ร้าน เบอร์โทร", "limit": 2}'

# ค้นหาข้อมูลการขาย
curl -X POST http://localhost:3000/api/document_loader_embeding_pgvector/text_csv \
  -H "Content-Type: application/json" \
  -d '{"query": "ยอดขาย ธันวาคม", "limit": 5}'
```

**Windows PowerShell:**
```powershell
# ค้นหาข้อมูลสินค้า
$body1 = @{ query = "iPhone ราคา"; limit = 3 } | ConvertTo-Json
Invoke-RestMethod -Uri "http://localhost:3000/api/document_loader_embeding_pgvector/text_csv" `
  -Method POST -ContentType "application/json" -Body $body1

# ค้นหาข้อมูลร้าน
$body2 = @{ query = "ที่อยู่ร้าน เบอร์โทร"; limit = 2 } | ConvertTo-Json
Invoke-RestMethod -Uri "http://localhost:3000/api/document_loader_embeding_pgvector/text_csv" `
  -Method POST -ContentType "application/json" -Body $body2

# ค้นหาข้อมูลการขาย
$body3 = @{ query = "ยอดขาย ธันวาคม"; limit = 5 } | ConvertTo-Json
Invoke-RestMethod -Uri "http://localhost:3000/api/document_loader_embeding_pgvector/text_csv" `
  -Method POST -ContentType "application/json" -Body $body3
```

### 3. ทดสอบการดูสถิติ

**Linux/macOS:**
```bash
# ดูสถิติข้อมูลปัจจุบัน
curl -X PUT http://localhost:3000/api/document_loader_embeding_pgvector/text_csv
```

**Windows PowerShell:**
```powershell
# ดูสถิติข้อมูลปัจจุบัน
Invoke-RestMethod -Uri "http://localhost:3000/api/document_loader_embeding_pgvector/text_csv" -Method PUT
```

### 4. ทดสอบการลบข้อมูล

**Linux/macOS:**
```bash
# ลบข้อมูลทั้งหมด
curl -X DELETE http://localhost:3000/api/document_loader_embeding_pgvector/text_csv
```

**Windows PowerShell:**
```powershell
# ลบข้อมูลทั้งหมด
Invoke-RestMethod -Uri "http://localhost:3000/api/document_loader_embeding_pgvector/text_csv" -Method DELETE
```

### 3. ตรวจสอบข้อมูลใน Database

เข้าไปที่ Supabase Dashboard > SQL Editor:

```sql
-- ดูจำนวน documents ที่เก็บไว้
SELECT COUNT(*) as total_documents FROM demo_documents;

-- ดู metadata ของ documents
SELECT 
  metadata->>'filename' as filename,
  metadata->>'type' as type,
  COUNT(*) as chunks
FROM demo_documents 
GROUP BY metadata->>'filename', metadata->>'type';

-- ดูตัวอย่าง content
SELECT 
  LEFT(content, 100) as preview,
  metadata->>'filename' as filename
FROM demo_documents 
LIMIT 5;

-- ทดสอบ similarity search function
SELECT * FROM match_documents(
  (SELECT embedding FROM demo_documents LIMIT 1),
  0.7,
  5
);

-- ตรวจสอบข้อมูลซ้ำ (ควรไม่มี)
SELECT 
  content,
  COUNT(*) as duplicate_count
FROM demo_documents 
GROUP BY content 
HAVING COUNT(*) > 1;

-- ตรวจสอบ text search configurations ที่มี
SELECT cfgname FROM pg_ts_config;

-- ทดสอบ text search (ถ้าต้องการ)
SELECT 
  content,
  to_tsvector('simple', content) as searchable_text
FROM demo_documents 
WHERE to_tsvector('simple', content) @@ plainto_tsquery('simple', 'iPhone')
LIMIT 5;
```

### 4. ทดสอบสถานการณ์การเรียกซ้ำ

**Linux/macOS:**
```bash
# ทดสอบเรียก GET API หลายครั้ง
echo "=== เรียกครั้งที่ 1 ==="
curl -X GET http://localhost:3000/api/document_loader_embeding_pgvector/text_csv

echo "=== เรียกครั้งที่ 2 ==="
curl -X GET http://localhost:3000/api/document_loader_embeding_pgvector/text_csv

echo "=== ตรวจสอบสถิติ ==="
curl -X PUT http://localhost:3000/api/document_loader_embeding_pgvector/text_csv
```

**Windows PowerShell:**
```powershell
# ทดสอบเรียก GET API หลายครั้ง
Write-Host "=== เรียกครั้งที่ 1 ==="
Invoke-RestMethod -Uri "http://localhost:3000/api/document_loader_embeding_pgvector/text_csv" -Method GET

Write-Host "=== เรียกครั้งที่ 2 ==="
Invoke-RestMethod -Uri "http://localhost:3000/api/document_loader_embeding_pgvector/text_csv" -Method GET

Write-Host "=== ตรวจสอบสถิติ ==="
Invoke-RestMethod -Uri "http://localhost:3000/api/document_loader_embeding_pgvector/text_csv" -Method PUT
```

---

## ⚡ Performance Optimization: CacheBackedEmbeddings

### 🎯 **Overview**

ระบบใช้ `CacheBackedEmbeddings` เพื่อเพิ่มประสิทธิภาพและลดต้นทุนในการสร้าง embeddings โดย:
- **เก็บ embeddings ไว้ใน cache** เมื่อเคยสร้างแล้ว
- **ลดการเรียก OpenAI API** สำหรับ query ที่เหมือนกัน
- **เพิ่มความเร็วในการตอบสนอง** อย่างมีนัยสำคัญ

### 📊 **Performance Benchmark Results**

จากการทดสอบจริงด้วย query `"MacBook Pro M3 ราคา"`:

| ครั้งที่ | Response Time | การปรับปรุง | สถานะ Cache |
|---------|---------------|-------------|-------------|
| **1** | 5,881ms | Baseline | ❌ สร้าง embedding ใหม่ |
| **2** | 1,955ms | ⚡ **เร็วขึ้น 67%** | 🟡 ใช้ cache บางส่วน |
| **3** | 2,336ms | ⚡ **เร็วขึ้น 60%** | 🟡 ใช้ cache |
| **4** | 694ms | 🔥 **เร็วขึ้น 88%** | ✅ ใช้ cache เต็มที่ |

### 🔧 **Implementation Details**

#### 1. Cache Setup ในการสร้าง Embeddings (GET API)
```typescript
// สร้าง base embeddings
const baseEmbeddings = new OpenAIEmbeddings({ 
  model: 'text-embedding-3-small',
  dimensions: 1536
});

// สร้าง cache-backed embeddings
const cacheStore = new InMemoryStore();
const embeddings = CacheBackedEmbeddings.fromBytesStore(
  baseEmbeddings,
  cacheStore,
  {
    namespace: "document_embeddings" // กำหนด namespace สำหรับ cache
  }
);
```

#### 2. Cache Setup ในการค้นหา (POST API)
```typescript
// สร้าง cache-backed embeddings สำหรับการค้นหา
const cacheStore = new InMemoryStore();
const embeddings = CacheBackedEmbeddings.fromBytesStore(
  baseEmbeddings,
  cacheStore,
  {
    namespace: "search_embeddings" // namespace แยกสำหรับการค้นหา
  }
);
```

### 🎯 **Benefits & Use Cases**

#### ✅ **Performance Benefits:**
- **ลดเวลาการตอบสนอง**: จาก ~6 วินาที เหลือ ~0.7 วินาที
- **ประหยัดต้นทุน**: ไม่ต้องเรียก OpenAI API ซ้ำสำหรับ query เดิม
- **เพิ่มประสิทธิภาพ**: User experience ดีขึ้นอย่างมาก
- **Scalability**: รองรับผู้ใช้หลายคนได้ดีขึ้น

#### 🧠 **How Cache Works:**
1. **ครั้งแรก**: สร้าง embedding ใหม่และเก็บใน cache
2. **ครั้งถัดไป**: ใช้ embedding จาก cache แทนการเรียก OpenAI API
3. **Memory Optimization**: ใช้ InMemoryStore สำหรับ session นี้
4. **Namespace Separation**: แยก cache ระหว่างการสร้าง document และการค้นหา

### 💡 **Advanced Optimizations**

#### 1. Persistent Cache (Production)
```typescript
// แทน InMemoryStore ใช้ Redis หรือ Database
import { RedisStore } from "@langchain/redis";

const cacheStore = new RedisStore({
  client: redisClient,
  ttl: 3600 // TTL 1 ชั่วโมง
});
```

#### 2. Smart Cache Invalidation
```typescript
// ล้าง cache เมื่อมีการอัปเดตเอกสาร
const clearCacheOnUpdate = async () => {
  await cacheStore.clear();
  console.log("🗑️ ล้าง embedding cache เนื่องจากมีการอัปเดตเอกสาร");
};
```

#### 3. Cache Warming Strategy
```typescript
// Pre-load common queries
const commonQueries = ["ราคา", "สินค้า", "การขาย"];
for (const query of commonQueries) {
  await embeddings.embedQuery(query);
}
```

### 🧪 **Testing Cache Performance**

#### ทดสอบ Performance กับ Query เดิม:
```powershell
# ครั้งแรก (สร้าง cache)
$body = @{ query = "iPhone ราคา"; limit = 3 } | ConvertTo-Json
Measure-Command { 
  Invoke-RestMethod -Uri "http://localhost:3000/api/document_loader_embeding_pgvector/text_csv" `
    -Method POST -ContentType "application/json" -Body $body 
}

# ครั้งที่สอง (ใช้ cache)
Measure-Command { 
  Invoke-RestMethod -Uri "http://localhost:3000/api/document_loader_embeding_pgvector/text_csv" `
    -Method POST -ContentType "application/json" -Body $body 
}
```

#### ตัวอย่างผลลัพธ์:
```
🔍 ค้นหา: "iPhone ราคา"
⚡ ใช้ CacheBackedEmbeddings สำหรับการค้นหา
📋 พบผลลัพธ์: 3 รายการ
POST /api/document_loader_embeding_pgvector/text_csv 200 in 4200ms  # ครั้งแรก

🔍 ค้นหา: "iPhone ราคา"
⚡ ใช้ CacheBackedEmbeddings สำหรับการค้นหา
📋 พบผลลัพธ์: 3 รายการ
POST /api/document_loader_embeding_pgvector/text_csv 200 in 850ms   # ครั้งที่สอง (เร็วขึ้น 80%)
```

### 🎯 **Production Recommendations**

1. **ใช้ Persistent Cache**: Redis หรือ Database สำหรับ production
2. **กำหนด TTL**: ตั้งเวลาหมดอายุของ cache ให้เหมาะสม
3. **Monitor Cache Hit Rate**: ติดตามอัตราการใช้ cache
4. **Implement Cache Warming**: Pre-load query ที่ใช้บ่อย
5. **Cache Invalidation Strategy**: ล้าง cache เมื่อมีการอัปเดตข้อมูล

---

## 🚨 การแก้ไขปัญหา

### ปัญหาที่พบบ่อย

#### 1. ไม่พบไฟล์ในโฟลเดอร์ data/

**Error:**
```json
{
  "error": "ไม่พบเอกสารในโฟลเดอร์ data/",
  "message": "กรุณาเพิ่มไฟล์ .txt หรือ .csv ในโฟลเดอร์ data/"
}
```

**วิธีแก้:**
- ตรวจสอบว่ามีไฟล์ในโฟลเดอร์ `./data/text_csv/`
- ตรวจสอบ path ให้ถูกต้อง
- ตรวจสอบ file extension (.txt, .csv)

#### 2. OpenAI API Key ไม่ถูกต้อง

**Error:**
```json
{
  "error": "เกิดข้อผิดพลาดในการประมวลผลเอกสาร",
  "details": "Invalid API key provided"
}
```

**วิธีแก้:**
- ตรวจสอบ `OPENAI_API_KEY` ใน `.env.local`
- ตรวจสอบ quota และ billing ใน OpenAI account

#### 3. Supabase Connection Error

**Error:**
```json
{
  "error": "เกิดข้อผิดพลาดในการประมวลผลเอกสาร",
  "details": "Failed to connect to Supabase"
}
```

**วิธีแก้:**
- ตรวจสอบ Supabase URL และ Keys
- ตรวจสอบว่าได้สร้างตาราง `demo_documents` แล้ว
- ตรวจสอบว่าได้เปิดใช้งาน pgvector extension แล้ว

#### 4. pgvector Extension ไม่พร้อมใช้งาน

**Error:**
```sql
ERROR: extension "vector" is not available
```

**วิธีแก้:**
- ไปที่ Supabase Dashboard > Database > Extensions
- เปิดใช้งาน "vector" extension
- หรือรันคำสั่ง: `CREATE EXTENSION IF NOT EXISTS vector;`

#### 6. CSV Loader Error: dsvFormat is not a function

**Error:**
```json
{
  "error": "เกิดข้อผิดพลาดในการประมวลผลเอกสาร",
  "details": "TypeError: dsvFormat is not a function"
}
```

**วิธีแก้:**
ติดตั้ง dependency ที่จำเป็นสำหรับ CSV parsing:

```bash
npm install d3-dsv@2
```

หรือตรวจสอบว่ามี d3-dsv ในโปรเจ็กต์แล้ว:
```bash
npm list d3-dsv
```

#### 5. Thai Text Search Configuration ไม่รองรับ

**Symptoms:**
- การค้นหาครั้งแรกช้า
- Cache ไม่ทำงาน

**วิธีแก้:**
1. **ตรวจสอบการตั้งค่า namespace**:
   ```typescript
   const embeddings = CacheBackedEmbeddings.fromBytesStore(
     baseEmbeddings,
     cacheStore,
     {
       namespace: "search_embeddings" // ต้องมี namespace
     }
   );
   ```

2. **ตรวจสอบ memory usage**:
   ```javascript
   console.log('Cache keys:', await cacheStore.yieldKeys());
   ```

3. **Monitor cache hit rate**:
   ```typescript
   console.log(`⚡ Cache hit for query: ${query}`);
   ```

**Error:**
```sql
ERROR: 42704: text search configuration "thai" does not exist
LINE 3: ON demo_documents USING gin(to_tsvector('thai', content));
```

**วิธีแก้:**
ใช้ `'simple'` แทน `'thai'` ในการสร้าง index:

```sql
-- แทนที่
CREATE INDEX idx_demo_documents_content 
ON demo_documents USING gin(to_tsvector('thai', content));

-- ด้วย
CREATE INDEX idx_demo_documents_content 
ON demo_documents USING gin(to_tsvector('simple', content));
```

**ทางเลือกอื่นๆ:**

1. **ใช้ 'simple' (แนะนำ)**
   ```sql
   CREATE INDEX idx_demo_documents_content 
   ON demo_documents USING gin(to_tsvector('simple', content));
   ```
   - รองรับทุกภาษารวมถึงภาษาไทย
   - ไม่ทำ stemming หรือ stop words
   - เหมาะสำหรับข้อความผสมภาษา

2. **ใช้ 'english'**
   ```sql
   CREATE INDEX idx_demo_documents_content 
   ON demo_documents USING gin(to_tsvector('english', content));
   ```
   - รองรับภาษาอังกฤษเป็นหลัก
   - มี stemming และ stop words

3. **ตรวจสอบ configurations ที่มี**
   ```sql
   -- ดู text search configurations ที่มีในระบบ
   SELECT cfgname FROM pg_ts_config;
   ```

### การติดตาม Log

#### Server-side Logs
```javascript
// ใน route.ts
console.log("🔄 เริ่มโหลดเอกสาร...");
console.log(`📄 โหลดเอกสารสำเร็จ: ${rawDocs.length} ไฟล์`);
console.log(`✂️ แยกเอกสารเป็น ${chunks.length} ชิ้น`);
console.log("🔮 สร้าง embeddings...");
console.log("✅ สำเร็จ!");
```

#### Database Monitoring
```sql
-- ตรวจสอบ connection
SELECT count(*) FROM pg_stat_activity WHERE state = 'active';

-- ตรวจสอบขนาด table
SELECT 
  schemaname,
  tablename,
  attname,
  n_distinct,
  correlation 
FROM pg_stats 
WHERE tablename = 'demo_documents';
```

---

## 📚 เพิ่มเติม

### การ Optimize Performance

#### 1. เพิ่ม Connection Pooling
```javascript
// ใน lib/server.ts
export const createClient = () => {
  return createClientSupabase(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.SUPABASE_SERVICE_ROLE_KEY!,
    {
      db: {
        schema: 'public',
      },
      auth: {
        persistSession: false,
      },
    }
  )
}
```

#### 2. ปรับตั้งค่า Text Splitter
```javascript
const splitter = new RecursiveCharacterTextSplitter({
  chunkSize: 1000,     // เพิ่มขนาดสำหรับเอกสารยาว
  chunkOverlap: 200,   // เพิ่ม overlap สำหรับความต่อเนื่อง
  separators: ["\n\n", "\n", ".", "!", "?", ",", " "],
});
```

#### 3. Batch Processing
```javascript
// ประมวลผล chunks ทีละ batch
const batchSize = 50;
for (let i = 0; i < chunksWithMetadata.length; i += batchSize) {
  const batch = chunksWithMetadata.slice(i, i + batchSize);
  await vectorStore.addDocuments(batch);
  console.log(`✅ ประมวลผล batch ${Math.floor(i/batchSize) + 1}`);
}
```

#### 4. การจัดการ Script อัตโนมัติ

**Linux/macOS (package.json):**
```json
{
  "scripts": {
    "update-docs": "curl -X GET http://localhost:3000/api/document_loader_embeding_pgvector/text_csv",
    "view-stats": "curl -X PUT http://localhost:3000/api/document_loader_embeding_pgvector/text_csv",
    "clear-docs": "curl -X DELETE http://localhost:3000/api/document_loader_embeding_pgvector/text_csv"
  }
}
```

**Windows PowerShell Scripts:**

สร้างไฟล์ `scripts/update-docs.ps1`:
```powershell
# update-docs.ps1
Write-Host "🔄 อัปเดตเอกสาร..." -ForegroundColor Yellow
$result = Invoke-RestMethod -Uri "http://localhost:3000/api/document_loader_embeding_pgvector/text_csv" -Method GET
$result | ConvertTo-Json -Depth 10
```

สร้างไฟล์ `scripts/view-stats.ps1`:
```powershell
# view-stats.ps1
Write-Host "📊 ดูสถิติข้อมูล..." -ForegroundColor Cyan
$result = Invoke-RestMethod -Uri "http://localhost:3000/api/document_loader_embeding_pgvector/text_csv" -Method PUT
$result | ConvertTo-Json -Depth 10
```

สร้างไฟล์ `scripts/clear-docs.ps1`:
```powershell
# clear-docs.ps1
Write-Host "🗑️ ลบข้อมูลทั้งหมด..." -ForegroundColor Red
$result = Invoke-RestMethod -Uri "http://localhost:3000/api/document_loader_embeding_pgvector/text_csv" -Method DELETE
$result | ConvertTo-Json -Depth 10
```

**การใช้งาน:**

**Linux/macOS:**
```bash
npm run update-docs  # อัปเดตเอกสาร
npm run view-stats   # ดูสถิติ
npm run clear-docs   # ลบข้อมูล
```

**Windows PowerShell:**
```powershell
.\scripts\update-docs.ps1  # อัปเดตเอกสาร
.\scripts\view-stats.ps1   # ดูสถิติ
.\scripts\clear-docs.ps1   # ลบข้อมูล
```

### การตรวจสอบข้อมูลซ้ำ

#### 1. ตรวจสอบผ่าน SQL
```sql
-- หาข้อมูลซ้ำ
SELECT 
  content,
  metadata->>'filename' as filename,
  COUNT(*) as duplicate_count
FROM demo_documents 
GROUP BY content, metadata->>'filename'
HAVING COUNT(*) > 1
ORDER BY duplicate_count DESC;

-- ตรวจสอบ timestamp การเพิ่มข้อมูล
SELECT 
  metadata->>'timestamp' as added_time,
  COUNT(*) as records_count
FROM demo_documents 
GROUP BY metadata->>'timestamp'
ORDER BY added_time DESC;
```

#### 2. ตรวจสอบผ่าน API

**Linux/macOS:**
```bash
# ดูสถิติก่อนอัปเดต
curl -X PUT http://localhost:3000/api/document_loader_embeding_pgvector/text_csv

# อัปเดตข้อมูล
curl -X GET http://localhost:3000/api/document_loader_embeding_pgvector/text_csv

# ดูสถิติหลังอัปเดต
curl -X PUT http://localhost:3000/api/document_loader_embeding_pgvector/text_csv
```

**Windows PowerShell:**
```powershell
# ดูสถิติก่อนอัปเดต
Write-Host "📊 สถิติก่อนอัปเดต:" -ForegroundColor Cyan
Invoke-RestMethod -Uri "http://localhost:3000/api/document_loader_embeding_pgvector/text_csv" -Method PUT

# อัปเดตข้อมูล
Write-Host "🔄 อัปเดตข้อมูล:" -ForegroundColor Yellow
Invoke-RestMethod -Uri "http://localhost:3000/api/document_loader_embeding_pgvector/text_csv" -Method GET

# ดูสถิติหลังอัปเดต
Write-Host "📊 สถิติหลังอัปเดต:" -ForegroundColor Green
Invoke-RestMethod -Uri "http://localhost:3000/api/document_loader_embeding_pgvector/text_csv" -Method PUT
```

### การใช้งานขั้นสูง

#### 1. Custom Metadata Filters
```javascript
// ค้นหาเฉพาะไฟล์ประเภท CSV
const results = await vectorStore.similaritySearch(query, limit, {
  type: 'csv'
});
```

#### 2. Hybrid Search
```javascript
// รวม vector search กับ text search
const hybridResults = await supabase
  .from('demo_documents')
  .select('*')
  .textSearch('content', query)
  .limit(limit);
```

---

## 🎉 สรุป

ระบบ Document Loader, Embedding และ PGVector นี้ช่วยให้ AI Chatbot สามารถ:

- ✅ โหลดข้อมูลจากไฟล์ต่างๆ อัตโนมัติ
- ✅ สร้าง Vector Embeddings ที่มีประสิทธิภาพ
- ✅ **ใช้ CacheBackedEmbeddings เพื่อเพิ่มความเร็วได้ถึง 88%**
- ✅ ค้นหาข้อมูลที่เกี่ยวข้องด้วย AI
- ✅ ตอบคำถามลูกค้าได้อย่างแม่นยำ
- ✅ **ป้องกันข้อมูลซ้ำซ้อนด้วยการลบข้อมูลเก่าอัตโนมัติ**
- ✅ **แสดงสถิติการใช้งานแบบ Real-time**
- ✅ **จัดการการอัปเดตข้อมูลได้อย่างปลอดภัย**

### 🚀 **ฟีเจอร์ใหม่ที่เพิ่มเข้ามา:**

| ฟีเจอร์ | คำอธิบาย | API Endpoint | Performance |
|---------|----------|--------------|-------------|
| **Auto Data Cleanup** | ลบข้อมูลเก่าก่อนโหลดใหม่อัตโนมัติ | `GET /api/...` | ✅ ป้องกันข้อมูลซ้ำ |
| **Statistics Viewer** | ดูสถิติข้อมูลใน vector store | `PUT /api/...` | ✅ Real-time monitoring |
| **Enhanced Deletion** | ลบข้อมูลพร้อมแสดงจำนวนที่ลบ | `DELETE /api/...` | ✅ Safe operations |
| **Duplicate Prevention** | ป้องกันข้อมูลซ้ำซ้อน 100% | ทุก API | ✅ Data integrity |
| **CacheBackedEmbeddings** | Cache embeddings เพื่อเพิ่มความเร็ว | `POST /api/...` | 🔥 **88% faster** |
| **Detailed Logging** | Log ที่ละเอียดและติดตามได้ | ทุก API | ✅ Better debugging |

### 📋 **Best Practices:**

1. **เมื่อแก้ไขไฟล์เอกสาร** → เรียก `GET API` ทันที
2. **ก่อนแก้ไขข้อมูลมาก** → เรียก `PUT API` เพื่อดูสถิติ
3. **เมื่อต้องการเริ่มใหม่** → เรียก `DELETE API` แล้วค่อย `GET API`
4. **ทดสอบการค้นหา** → ใช้ `POST API` ด้วย query ที่หลากหลาย

**ขั้นตอนต่อไป:** นำ API นี้ไปผสานกับ Chatbot เพื่อให้สามารถตอบคำถามจากข้อมูลเอกสารได้แบบ Real-time! 🚀

---

## 📊 **ตารางสรุป API Endpoints**

| Method | URL | Purpose | Use Case |
|--------|-----|---------|----------|
| `GET` | `/api/document_loader_embeding_pgvector/text_csv` | โหลดและสร้าง embeddings | เมื่อแก้ไขเอกสาร |
| `POST` | `/api/document_loader_embeding_pgvector/text_csv` | ค้นหา similarity | เมื่อต้องการค้นหาข้อมูล |
| `PUT` | `/api/document_loader_embeding_pgvector/text_csv` | ดูสถิติข้อมูล | เมื่อต้องการตรวจสอบสถานะ |
| `DELETE` | `/api/document_loader_embeding_pgvector/text_csv` | ลบข้อมูลทั้งหมด | เมื่อต้องการเริ่มต้นใหม่ |

---

## 💻 **เทียบเคียง Commands: Linux/macOS vs Windows PowerShell**

| การดำเนินการ | Linux/macOS | Windows PowerShell |
|-------------|-------------|-------------------|
| **ดูไฟล์ในโฟลเดอร์** | `ls ./data/text_csv/` | `Get-ChildItem .\data\text_csv\` |
| **GET Request** | `curl -X GET [URL]` | `Invoke-RestMethod -Uri "[URL]" -Method GET` |
| **POST Request** | `curl -X POST [URL] -H "Content-Type: application/json" -d '{...}'` | `Invoke-RestMethod -Uri "[URL]" -Method POST -ContentType "application/json" -Body $body` |
| **PUT Request** | `curl -X PUT [URL]` | `Invoke-RestMethod -Uri "[URL]" -Method PUT` |
| **DELETE Request** | `curl -X DELETE [URL]` | `Invoke-RestMethod -Uri "[URL]" -Method DELETE` |
| **แสดงข้อความ** | `echo "message"` | `Write-Host "message"` |
| **JSON Body** | `-d '{"key": "value"}'` | `$body = @{ key = "value" } \| ConvertTo-Json` |

### 🎯 **PowerShell Tips & Tricks:**

#### 1. สร้าง Function สำหรับ API Calls
```powershell
# เพิ่มใน PowerShell Profile
function Update-Documents {
    Write-Host "🔄 อัปเดตเอกสาร..." -ForegroundColor Yellow
    $result = Invoke-RestMethod -Uri "http://localhost:3000/api/document_loader_embeding_pgvector/text_csv" -Method GET
    $result | ConvertTo-Json -Depth 10
}

function Get-DocumentStats {
    Write-Host "📊 ดูสถิติข้อมูล..." -ForegroundColor Cyan
    $result = Invoke-RestMethod -Uri "http://localhost:3000/api/document_loader_embeding_pgvector/text_csv" -Method PUT
    $result | ConvertTo-Json -Depth 10
}

function Search-Documents {
    param([string]$Query, [int]$Limit = 5)
    Write-Host "🔍 ค้นหา: $Query" -ForegroundColor Green
    $body = @{ query = $Query; limit = $Limit } | ConvertTo-Json
    $result = Invoke-RestMethod -Uri "http://localhost:3000/api/document_loader_embeding_pgvector/text_csv" `
        -Method POST -ContentType "application/json" -Body $body
    $result | ConvertTo-Json -Depth 10
}

function Clear-Documents {
    Write-Host "🗑️ ลบข้อมูลทั้งหมด..." -ForegroundColor Red
    $result = Invoke-RestMethod -Uri "http://localhost:3000/api/document_loader_embeding_pgvector/text_csv" -Method DELETE
    $result | ConvertTo-Json -Depth 10
}
```

#### 2. การใช้งาน Functions
```powershell
# อัปเดตเอกสาร
Update-Documents

# ดูสถิติ
Get-DocumentStats

# ค้นหาข้อมูล
Search-Documents -Query "iPhone ราคา" -Limit 3

# ลบข้อมูล
Clear-Documents
```

#### 3. สร้าง Batch Script สำหรับการทดสอบ
```powershell
# test-api.ps1
Write-Host "🧪 เริ่มทดสอบ API ทั้งหมด..." -ForegroundColor Magenta

Write-Host "`n1. ดูสถิติเริ่มต้น" -ForegroundColor Yellow
Get-DocumentStats

Write-Host "`n2. อัปเดตเอกสาร" -ForegroundColor Yellow
Update-Documents

Write-Host "`n3. ทดสอบการค้นหา" -ForegroundColor Yellow
Search-Documents -Query "MacBook Pro M3" -Limit 3

Write-Host "`n4. ดูสถิติหลังอัปเดต" -ForegroundColor Yellow
Get-DocumentStats

Write-Host "`n✅ ทดสอบเสร็จสิ้น!" -ForegroundColor Green
```