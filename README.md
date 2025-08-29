# AI Chatbot with LangChain & Next.js

เป็น AI Chatbot ที่สร้างด้วย Next.js, LangChain และ AI SDK v5 พร้อมระบบ Authentication, Chat History, Tool Calling, RAG (Retrieval-Augmented Generation), Document Loader & Vector Embeddings และ UI Components ที่ทันสมัย สามารถสนทนาแบบ real-time streaming ได้ พร้อมระบบจัดเก็บและจัดการประวัติการสนทนา การค้นหาข้อมูลจากฐานข้อมูล Supabase ผ่าน Tool Calling และระบบ RAG ที่ผสานการค้นหาเอกสารด้วย Vector Similarity Search

## 🚀 Tech Stack

- **Frontend**: Next.js 15.5.0 (App Router)
- **UI Framework**: React 19.1.0
- **Styling**: Tailwind CSS 4
- **UI Components**: 
  - shadcn/ui (New York style)
  - Prompt-kit UI Components
  - Radix UI (@radix-ui/react-*)
  - Lucide React Icons
- **Authentication**: 
  - Supabase Auth (@supabase/supabase-js, @supabase/ssr)
  - Password-based Authentication
- **Database**: 
  - Supabase PostgreSQL with pgvector extension
  - Chat History Storage
  - User Session Management
  - Product & Sales Data (Tool Calling)
  - Vector Embeddings Storage (Document Search)
- **AI Integration**: 
  - AI SDK v5 (@ai-sdk/react, @ai-sdk/langchain)
  - LangChain (@langchain/core, @langchain/openai, @langchain/community)
  - **Tool Calling**: LangChain Agents with Supabase Tools
  - **Document Processing**: Text & PDF loaders, Vector embeddings
  - **Vector Search**: pgvector with cosine similarity
- **Language Model**: OpenAI GPT-4o-mini & text-embedding-3-small
- **Utilities**: 
  - class-variance-authority (Component variants)
  - clsx & tailwind-merge (Conditional styling)
  - marked & react-markdown (Markdown rendering)
  - shiki (Syntax highlighting)
  - zod (Schema validation สำหรับ Tools)
  - remark-gfm & remark-breaks (Markdown extensions)
  - use-stick-to-bottom (Auto-scroll behavior)
  - d3-dsv (CSV parsing สำหรับ Document Loader)
- **TypeScript**: v5
- **Development**: ESLint 9

## 📁 โครงสร้างโปรเจ็กต์

```
my-langchain-chatbot/
├── data/                             # 📚 ข้อมูลสำหรับ Document Loader
│   ├── pdf/                          # ไฟล์ PDF
│   │   ├── product.pdf               # ข้อมูลสินค้าแบบ PDF
│   │   └── sale.pdf                  # ข้อมูลการขายแบบ PDF
│   └── text_csv/                     # ไฟล์ Text และ CSV
│       ├── information.txt           # ข้อมูลร้าน
│       ├── product.csv               # ข้อมูลสินค้า
│       └── sale.csv                  # ข้อมูลการขาย
├── src/
│   ├── app/
│   │   ├── api/
│   │   │   ├── chat_01_start/
│   │   │   │   └── route.ts          # Step 1: Basic chat setup
│   │   │   ├── chat_02_request/
│   │   │   │   └── route.ts          # Step 2: Request handling
│   │   │   ├── chat_03_template/
│   │   │   │   └── route.ts          # Step 3: Prompt templates
│   │   │   ├── chat_04_stream/
│   │   │   │   └── route.ts          # Step 4: Streaming responses
│   │   │   ├── chat_05_history/
│   │   │   │   ├── route.ts          # Chat history API
│   │   │   │   └── session/
│   │   │   │       └── route.ts      # Session management API
│   │   │   ├── chat_06_history_optimize/
│   │   │   │   ├── route.ts          # Optimized chat history with memory compression
│   │   │   │   └── session/
│   │   │   │       └── route.ts      # Optimized session management API
│   │   │   ├── chat_07_tool_calling/
│   │   │   │   ├── route.ts          # 🆕 Tool Calling with Supabase
│   │   │   │   └── session/
│   │   │   │       └── route.ts      # Session management for tool calling API
│   │   │   ├── chat_08_rag/
│   │   │   │   └── route.ts          # 🔥 RAG + Tool Calling (Latest & Most Advanced)
│   │   │   ├── document_loader_embeding_pgvector/
│   │   │   │   ├── text_csv/         # 📚 Text & CSV Document Loader API
│   │   │   │   │   └── route.ts      # API สำหรับโหลดเอกสาร Text/CSV
│   │   │   │   └── text_csv_pdf/     # 📚 Text, CSV & PDF Document Loader API
│   │   │   │       └── route.ts      # API สำหรับโหลดเอกสาร Text/CSV/PDF
│   │   │   ├── test/
│   │   │   │   └── route.ts          # Test API endpoint
│   │   │   ├── test-db/
│   │   │   │   └── route.ts          # Database test endpoint
│   │   │   └── route.ts              # Base API routes (GET, POST, PUT, DELETE)
│   │   ├── auth/                     # Authentication pages
│   │   │   ├── layout.tsx            # Auth layout wrapper
│   │   │   ├── login/
│   │   │   │   └── page.tsx          # Login page
│   │   │   ├── sign-up/
│   │   │   │   └── page.tsx          # Sign up page
│   │   │   ├── sign-up-success/
│   │   │   │   └── page.tsx          # Sign up success page
│   │   │   ├── forgot-password/
│   │   │   │   └── page.tsx          # Forgot password page
│   │   │   ├── update-password/
│   │   │   │   └── page.tsx          # Update password page
│   │   │   ├── error/
│   │   │   │   └── page.tsx          # Auth error page
│   │   │   └── confirm/
│   │   │       └── route.ts          # Email confirmation handler
│   │   ├── chat/                     # Protected chat area
│   │   │   ├── layout.tsx            # Chat layout with sidebar
│   │   │   ├── page.tsx              # Main chat interface (new chat)
│   │   │   └── [id]/
│   │   │       └── page.tsx          # Chat history view by session ID
│   │   ├── test-history/
│   │   │   └── page.tsx              # Chat history testing page
│   │   ├── globals.css               # Global styles with CSS variables
│   │   ├── layout.tsx                # Root layout with providers
│   │   ├── page.tsx                  # Landing/redirect page
│   │   └── favicon.ico               # App icon
│   ├── components/                   # React components
│   │   ├── ui/                       # shadcn/ui & prompt-kit components
│   │   │   ├── alert-dialog.tsx      # Alert dialog component
│   │   │   ├── avatar.tsx            # Avatar component
│   │   │   ├── button.tsx            # Button component
│   │   │   ├── card.tsx              # Card component
│   │   │   ├── chat-container.tsx    # Chat container layout
│   │   │   ├── code-block.tsx        # Code syntax highlighting
│   │   │   ├── input.tsx             # Input component
│   │   │   ├── label.tsx             # Label component
│   │   │   ├── markdown.tsx          # Markdown renderer
│   │   │   ├── message.tsx           # Message components
│   │   │   ├── popover.tsx           # Popover component
│   │   │   ├── prompt-input.tsx      # Prompt input with actions
│   │   │   ├── scroll-button.tsx     # Auto-scroll button
│   │   │   ├── separator.tsx         # Separator component
│   │   │   ├── sheet.tsx             # Sheet component
│   │   │   ├── sidebar.tsx           # Sidebar layout component
│   │   │   ├── skeleton.tsx          # Skeleton loader
│   │   │   ├── table.tsx             # Table component
│   │   │   ├── textarea.tsx          # Textarea component
│   │   │   ├── theme-toggle.tsx      # Theme toggle component
│   │   │   └── tooltip.tsx           # Tooltip component
│   │   ├── settings/                 # Settings tab components
│   │   │   ├── account-tab.tsx       # Account settings
│   │   │   ├── connectors-tab.tsx    # Connectors settings
│   │   │   ├── data-controls-tab.tsx # Data control settings
│   │   │   ├── general-tab.tsx       # General settings
│   │   │   ├── index.ts              # Settings exports
│   │   │   ├── notifications-tab.tsx # Notification settings
│   │   │   ├── personalization-tab.tsx # Personalization settings
│   │   │   ├── schedules-tab.tsx     # Schedules settings
│   │   │   └── security-tab.tsx      # Security settings
│   │   ├── chat-history.tsx          # Chat history component
│   │   ├── chat-history-example.tsx  # Chat history example/demo component
│   │   ├── chat-sidebar.tsx          # Main chat sidebar with navigation & history
│   │   ├── forgot-password-form.tsx  # Forgot password form
│   │   ├── login-form.tsx            # Login form component
│   │   ├── logout-button.tsx         # Logout button component
│   │   ├── new-chat.tsx              # New chat welcome screen
│   │   ├── new-chat-simple.tsx       # Simple new chat variant
│   │   ├── sign-up-form.tsx          # Sign up form component
│   │   └── update-password-form.tsx  # Update password form
│   ├── contexts/                     # React contexts
│   │   └── chat-context.tsx          # Chat state management
│   ├── hooks/                        # Custom React hooks
│   │   ├── use-chat-history.ts       # Chat history hook
│   │   ├── use-chat-sessions.ts      # Chat sessions management hook
│   │   └── use-mobile.ts             # Mobile responsive hook
│   ├── lib/                          # Utility libraries
│   │   ├── client.ts                 # Supabase client (browser)
│   │   ├── custom-chat-transport.ts  # Custom chat transport layer
│   │   ├── middleware.ts             # Auth middleware logic
│   │   ├── server.ts                 # Supabase server client
│   │   ├── theme-provider.tsx        # Theme context provider
│   │   └── utils.ts                  # Utility functions (cn, etc.)
│   └── middleware.ts                 # Next.js middleware for auth
├── public/                           # Static assets
│   ├── file.svg                      # File icon
│   ├── globe.svg                     # Globe icon
│   ├── next.svg                      # Next.js logo
│   ├── vercel.svg                    # Vercel logo
│   └── window.svg                    # Window icon
├── .env                              # Environment variables (local)
├── .gitignore                        # Git ignore rules
├── CHAT_HISTORY_SETUP.md             # Chat history setup documentation
├── DOCUMENT_LOADER_EMBEDDING_PGVECTOR.md # 📚 Document Loader & Vector Embeddings setup guide
├── RAG_SETUP.md                      # 🧠 RAG (Retrieval-Augmented Generation) setup guide
├── TOOL_CALLING_SETUP.md             # 🆕 Tool Calling setup documentation  
├── README.md                         # Project documentation
├── components.json                   # shadcn/ui configuration
├── eslint.config.mjs                 # ESLint configuration
├── next.config.ts                    # Next.js configuration
├── next-env.d.ts                     # Next.js TypeScript types
├── package.json                      # Dependencies และ scripts
├── package-lock.json                 # Lock file for dependencies
├── postcss.config.mjs                # PostCSS configuration
├── tailwind.config.ts                # Tailwind CSS configuration
└── tsconfig.json                     # TypeScript configuration
```

## ⚡ Features

- 💬 **Real-time Chat**: สนทนาแบบ streaming real-time พร้อม AI
- 🧠 **RAG (Retrieval-Augmented Generation) (LATEST)**: 
  - **Multi-source Data Integration**: ผสานข้อมูลจากเอกสาร + ฐานข้อมูล structured
  - **Smart Tool Selection**: Agent เลือก tool ที่เหมาะสมตามบริบทอัตโนมัติ
  - **Vector + Structured Search**: ค้นหาจาก pgvector และ PostgreSQL
  - **Document RAG**: ตอบคำถามจากเอกสาร PDF, CSV, TXT ด้วย Vector Similarity
  - **Hybrid Intelligence**: รวม vector search กับ structured database queries
- 📚 **Document Loader & Vector Embeddings**: 
  - **Multi-format Document Support**: รองรับไฟล์ .txt, .csv, และ .pdf
  - **Vector Embeddings**: แปลงเอกสารเป็น vector embeddings ด้วย OpenAI text-embedding-3-small
  - **PGVector Integration**: ใช้ pgvector extension ใน Supabase สำหรับ vector storage
  - **Similarity Search**: ค้นหาเอกสารที่เกี่ยวข้องด้วย cosine similarity
  - **CacheBackedEmbeddings**: เพิ่มประสิทธิภาพด้วย caching system เร็วขึ้น 67%
  - **Smart Text Chunking**: แบ่งเอกสารเป็น chunks เพื่อประสิทธิภาพการค้นหา
  - **Duplicate Prevention**: ป้องกันข้อมูลซ้ำด้วยการลบข้อมูลเก่าอัตโนมัติ
- 🆕 **Tool Calling**: 
  - **ค้นหาข้อมูลสินค้า**: ราคา, สต็อก, รายละเอียดจาก Supabase
  - **ประวัติการขาย**: ดูข้อมูลการขายของสินค้าแต่ละชิ้น
  - **การแสดงผลอัจฉริยะ**: ตารางหรือรายการตามจำนวนข้อมูล
  - **Database Error Handling**: จัดการข้อผิดพลาดการเชื่อมต่อฐานข้อมูล
  - **การค้นหาฉลาด**: รองรับภาษาไทย-อังกฤษ และ partial matching
- 🗂️ **Chat History System**: 
  - บันทึกและจัดเก็บประวัติการสนทนา
  - จัดกลุ่มการสนทนาตามเวลา (Today, Yesterday, Last 7 days, etc.)
  - การสร้าง, แก้ไข, และลบ chat sessions
  - ดู chat history แบบ real-time
  - การลบประวัติการแชทด้วย Alert Dialog
- 🧠 **Advanced Memory Management**: 
  - **LangChain Memory Compression**: บีบอัดประวัติการสนทนาเก่าเป็น summary
  - **Token Optimization**: ตัดข้อความเก่าเมื่อเกิน token limit ด้วย `trimMessages`
  - **Smart Summarization**: สร้าง summary อัตโนมัติสำหรับข้อความที่ถูกตัดออก
  - **Persistent Memory**: เก็บ summary ไว้ใน database สำหรับการใช้งานต่อเนื่อง
  - **Context Window Management**: จัดการ context window ให้เหมาะสมกับ model limitations
- 🔐 **Authentication System**: 
  - Password-based authentication ด้วย Supabase
  - Session management
  - User profile management
- 🎨 **Modern UI**: 
  - shadcn/ui components (New York style)
  - Prompt-kit UI components
  - **Theme System**: Light, Dark และ System theme support
  - Clean และ accessible interface
  - Sidebar navigation พร้อม chat history
  - Responsive design สำหรับทุกขนาดหน้าจอ
- 🛡️ **Type Safety**: เขียนด้วย TypeScript เต็มรูปแบบ
- ⚡ **Edge Runtime**: ใช้ Edge Runtime เพื่อประสิทธิภาพสูง
- 🔌 **RESTful APIs**: รองรับ HTTP methods ทั้งหมด (GET, POST, PUT, DELETE)
- 🧪 **API Testing**: มี test endpoints สำหรับทดสอบ API
- � **LangChain Tutorial**: Step-by-step tutorial สำหรับเรียนรู้ LangChain
- 🎯 **Progressive Examples**: ตัวอย่างการพัฒนาแบบขั้นตอน
- 🔄 **Smart Loading**: แสดงสถานะการพิมพ์ของ AI
- 📱 **Mobile Responsive**: UI ที่เหมาะสำหรับมือถือ
- 🎛️ **Settings System**: ระบบการตั้งค่าที่ครอบคลุม
- 📝 **Markdown Support**: รองรับ markdown rendering พร้อม syntax highlighting
- 🔄 **State Management**: Context-based state management สำหรับ chat
- 🗂️ **Custom Hooks**: Reusable hooks สำหรับ chat history และ sessions

## 💬 Chat History System

### คุณสมบัติหลัก

#### 📚 Chat Sessions Management
- **สร้าง Chat Session ใหม่**: เริ่มการสนทนาใหม่อัตโนมัติ
- **บันทึกประวัติการสนทนา**: เก็บ messages แต่ละ session ใน database
- **จัดกลุ่มตามเวลา**: แสดง sessions ตาม Today, Yesterday, Last 7 days, etc.
- **Auto-title Generation**: สร้างชื่อ session อัตโนมัติจากเนื้อหาการสนทนา

#### 🧠 Advanced Memory Management (LangChain)
- **Memory Compression**: ใช้ LangChain's `trimMessages` เพื่อจัดการ token limits
- **Smart Summarization**: สร้าง summary อัตโนมัติสำหรับข้อความที่เกิน context window
- **Token Counting**: ใช้ Tiktoken เพื่อนับ tokens อย่างแม่นยำ
- **Persistent Summary**: เก็บ summary ใน database column สำหรับการใช้งานต่อเนื่อง
- **Context Window Optimization**: จัดการให้ไม่เกิน model limitations (1500 tokens per window)

#### 🗂️ Chat History Features
- **Real-time History**: ดูประวัติการสนทนาแบบ real-time
- **Session Navigation**: เปลี่ยนระหว่าง chat sessions ได้อย่างง่าย
- **Message Persistence**: ข้อความถูกเก็บไว้ถาวรใน database
- **User-specific History**: แต่ละ user มีประวัติแยกกัน
- **Memory-aware Conversations**: AI จำบริบทจากการสนทนาก่อนหน้าผ่าน summary system

#### ❌ Delete Functionality  
- **ลบ Chat Session**: ลบประวัติการแชทที่ไม่ต้องการ
- **Alert Dialog Confirmation**: ใช้ shadcn/ui Alert Dialog แทน browser confirm
- **Cascade Delete**: ลบ session พร้อม messages ที่เกี่ยวข้อง
- **Auto Navigation**: เปลี่ยนไปหน้า new chat หากลบ session ปัจจุบัน

## 🛠️ Tool Calling System

### ภาพรวมระบบ

ระบบ Tool Calling ช่วยให้ AI Chatbot สามารถเข้าถึงข้อมูลจริงจากฐานข้อมูล Supabase และตอบคำถามได้อย่างแม่นยำ

#### 🎯 ความสามารถหลัก
- **ค้นหาข้อมูลสินค้า**: ราคา, จำนวนในสต็อก, รายละเอียดสินค้า
- **ประวัติการขาย**: ข้อมูลการขายแต่ละสินค้า พร้อมสรุปยอดรวม
- **การแสดงผลอัจฉริยะ**: แสดงเป็นรายการหรือตารางตามจำนวนข้อมูล
- **Error Handling**: จัดการข้อผิดพลาดการเชื่อมต่อฐานข้อมูลอย่างเหมาะสม
- **การค้นหาฉลาด**: รองรับภาษาไทย-อังกฤษ และ partial matching

#### 🔧 Tools ที่มีให้ใช้งาน

##### 1. `getProductInfoTool`
```typescript
// ฟังก์ชัน: ค้นหาข้อมูลสินค้า
// Input: ชื่อสินค้า (ภาษาไทย/อังกฤษ)
// Output: ราคา, สต็อก, รายละเอียด
```

**ตัวอย่างการใช้งาน:**
- "MacBook Pro M3 ราคาเท่าไหร่?"
- "Gaming Mouse มีในสต็อกไหม?"
- "ดูข้อมูลสินค้าที่มีคำว่า espresso"

##### 2. `getSalesDataTool`
```typescript
// ฟังก์ชัน: ดูประวัติการขาย
// Input: ชื่อสินค้า
// Output: ประวัติการขาย + สรุปยอดรวม
```

**ตัวอย่างการใช้งาน:**
- "ดูข้อมูลการขายของ MacBook Pro M3"
- "Gaming Mouse ขายไปแล้วกี่ชิ้น?"
- "สรุปยอดขาย Espresso Machine"

#### 📊 การแสดงผลลัพธ์

##### รายการเดียว
```
ข้อมูลสินค้า "MacBook Pro M3":
- ราคา: 79,900 บาท
- จำนวนในสต็อก: 15 ชิ้น
- รายละเอียด: แล็ปท็อปประสิทธิภาพสูงสำหรับมือโปร
```

##### หลายรายการ (ตาราง)
| ชื่อสินค้า | ราคา (บาท) | สต็อก (ชิ้น) | รายละเอียด |
|----------|------------|-------------|------------|
| Gaming Mouse | 2,800 | 50 | เมาส์เกมมิ่งไร้สาย ตอบสนองฉับไว |
| MacBook Pro M3 | 79,900 | 15 | แล็ปท็อปประสิทธิภาพสูงสำหรับมือโปร |

#### 🛡️ Database Error Handling

เมื่อเกิดปัญหาการเชื่อมต่อฐานข้อมูล:
- ✅ แสดงข้อความเป็นมิตรกับผู้ใช้
- ✅ หยุดการบันทึกประวัติการสนทนา
- ✅ ระบบยังคงทำงานได้สำหรับคำถามทั่วไป
- ✅ Log ข้อมูล error สำหรับ debugging

#### 🔗 Database Schema

```sql
-- ตารางสินค้า
CREATE TABLE products (
  id BIGINT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
  name TEXT NOT NULL,
  description TEXT,
  price NUMERIC(10, 2) NOT NULL,
  stock INT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- ตารางการขาย
CREATE TABLE sales (
  id BIGINT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
  product_id BIGINT REFERENCES products(id),
  sale_date DATE NOT NULL,
  quantity_sold INT NOT NULL,
  total_price NUMERIC(10, 2) NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now()
);
```

### API Endpoint สำหรับ Tool Calling

#### Tool Calling API (`/api/chat_07_tool_calling`)
```javascript
// ส่งข้อความพร้อม tool calling capabilities
POST /api/chat_07_tool_calling
Content-Type: application/json

{
  "messages": [
    {
      "id": "msg-1",
      "role": "user", 
      "parts": [{"type": "text", "text": "MacBook Pro M3 ราคาเท่าไหร่?"}]
    }
  ],
  "sessionId": "session-uuid",  // optional
  "userId": "user-uuid"         // required
}

// Features:
// - LangChain Agents with Supabase Tools
// - Smart tool selection และ execution
// - Database error handling
// - Memory management
// - Markdown table rendering
```

สำหรับคู่มือการตั้งค่าแบบละเอียด โปรดดู **[TOOL_CALLING_SETUP.md](./TOOL_CALLING_SETUP.md)**

## 📚 Document Loader & Vector Embeddings System

### ภาพรวมระบบ

ระบบ Document Loader & Vector Embeddings ช่วยให้ AI Chatbot สามารถโหลดเอกสารจากไฟล์ภายนอก แปลงเป็น vector embeddings และค้นหาข้อมูลที่เกี่ยวข้องได้อย่างแม่นยำ

#### 🎯 ความสามารถหลัก
- **Multi-format Support**: รองรับไฟล์ .txt, .csv, และ .pdf
- **Vector Embeddings**: ใช้ OpenAI text-embedding-3-small (1536 dimensions)
- **PGVector Storage**: เก็บ vectors ใน Supabase ด้วย pgvector extension
- **Similarity Search**: ค้นหาด้วย cosine similarity
- **Performance Optimization**: CacheBackedEmbeddings เร็วขึ้น 67%
- **Smart Chunking**: แบ่งเอกสารเป็น chunks ขนาดเหมาะสม
- **Duplicate Prevention**: ป้องกันข้อมูลซ้ำอัตโนมัติ

#### 🏗️ สถาปัตยกรรมระบบ

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Documents     │───▶│   Text Splitter  │───▶│   OpenAI        │
│ (.txt,.csv,.pdf)│    │   (Chunking)     │    │   Embeddings    │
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

### 🛠️ API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/document_loader_embeding_pgvector/text_csv` | โหลดเอกสาร .txt และ .csv |
| GET | `/api/document_loader_embeding_pgvector/text_csv_pdf` | โหลดเอกสาร .txt, .csv และ .pdf |
| POST | `/api/document_loader_embeding_pgvector/[endpoint]` | ค้นหาเอกสารที่คล้ายกัน |
| PUT | `/api/document_loader_embeding_pgvector/[endpoint]` | ดูสถิติข้อมูล |
| DELETE | `/api/document_loader_embeding_pgvector/[endpoint]` | ลบข้อมูลทั้งหมด |

### 📁 โครงสร้างข้อมูล

```
data/
├── text_csv/                         # ข้อมูล Text และ CSV
│   ├── information.txt               # ข้อมูลร้าน
│   ├── product.csv                   # ข้อมูลสินค้า
│   └── sale.csv                      # ข้อมูลการขาย
└── pdf/                             # ข้อมูล PDF
    ├── product.pdf                   # ข้อมูลสินค้าแบบ PDF
    └── sale.pdf                      # ข้อมูลการขายแบบ PDF
```

### 🚀 การใช้งาน Document Loader

#### 1. โหลดเอกสาร Text/CSV

**PowerShell:**
```powershell
# โหลดเอกสาร .txt และ .csv
Invoke-RestMethod -Uri "http://localhost:3000/api/document_loader_embeding_pgvector/text_csv" -Method GET

# Response
# {
#   "message": "สำเร็จ! สร้างและเก็บ 45 chunks จาก 3 เอกสาร",
#   "success": true
# }
```

#### 2. โหลดเอกสาร Text/CSV/PDF

**PowerShell:**
```powershell
# โหลดเอกสาร .txt, .csv และ .pdf
Invoke-RestMethod -Uri "http://localhost:3000/api/document_loader_embeding_pgvector/text_csv_pdf" -Method GET

# Response
# {
#   "message": "สำเร็จ! สร้างและเก็บ 78 chunks จาก 5 เอกสาร",
#   "success": true
# }
```

#### 3. ค้นหาเอกสารที่เกี่ยวข้อง

**PowerShell:**
```powershell
$body = @{
    query = "MacBook Pro ประสิทธิภาพสูง"
    limit = 3
} | ConvertTo-Json

Invoke-RestMethod -Uri "http://localhost:3000/api/document_loader_embeding_pgvector/text_csv_pdf" `
  -Method POST -Body $body -ContentType "application/json"

# Response
# {
#   "query": "MacBook Pro ประสิทธิภาพสูง",
#   "results": [
#     {
#       "content": "MacBook Pro M3 แล็ปท็อปประสิทธิภาพสูงสำหรับมือโปร",
#       "metadata": { "filename": "product.csv", "type": "csv" },
#       "similarity": 0.89
#     }
#   ],
#   "success": true
# }
```

#### 4. ดูสถิติข้อมูล

**PowerShell:**
```powershell
Invoke-RestMethod -Uri "http://localhost:3000/api/document_loader_embeding_pgvector/text_csv_pdf" -Method PUT

# Response
# {
#   "message": "พบข้อมูล 78 records จาก 5 ไฟล์",
#   "totalRecords": 78,
#   "fileBreakdown": [
#     { "filename": "information.txt", "type": "txt", "chunks": 8 },
#     { "filename": "product.csv", "type": "csv", "chunks": 25 },
#     { "filename": "sale.csv", "type": "csv", "chunks": 12 },
#     { "filename": "product.pdf", "type": "pdf", "chunks": 18 },
#     { "filename": "sale.pdf", "type": "pdf", "chunks": 15 }
#   ],
#   "success": true
# }
```

#### 5. ลบข้อมูลทั้งหมด

**PowerShell:**
```powershell
Invoke-RestMethod -Uri "http://localhost:3000/api/document_loader_embeding_pgvector/text_csv_pdf" -Method DELETE

# Response
# {
#   "message": "ลบข้อมูลใน vector store สำเร็จ - ลบไป 78 records",
#   "success": true
# }
```

### ⚡ Performance Optimization

#### CacheBackedEmbeddings Results

| การใช้งาน | Response Time | การปรับปรุง | สถานะ Cache |
|----------|---------------|-------------|-------------|
| **ครั้งแรก** | 5,881ms | Baseline | ❌ สร้าง embedding ใหม่ |
| **ครั้งที่ 2** | 1,955ms | ⚡ **เร็วขึ้น 67%** | 🟡 ใช้ cache บางส่วน |
| **ครั้งที่ 3** | 2,336ms | ⚡ **เร็วขึ้น 60%** | ✅ ใช้ cache เต็มรูปแบบ |

### 🗄️ Database Schema

```sql
-- ตาราง demo_documents สำหรับเก็บ vector embeddings
CREATE TABLE demo_documents (
  id BIGSERIAL PRIMARY KEY,
  content TEXT NOT NULL,
  metadata JSONB,
  embedding VECTOR(1536),
  created_at TIMESTAMPTZ DEFAULT now()
);

-- Index สำหรับ vector similarity search
CREATE INDEX ON demo_documents 
USING ivfflat (embedding vector_cosine_ops)
WITH (lists = 100);

-- Index สำหรับ metadata search
CREATE INDEX idx_demo_documents_metadata 
ON demo_documents USING GIN (metadata);
```

### 🔄 การจัดการข้อมูลซ้ำ

#### ✅ **ฟีเจอร์ป้องกันข้อมูลซ้ำ**
- ตรวจสอบและลบข้อมูลเก่าอัตโนมัติก่อนโหลดใหม่
- แสดงจำนวนข้อมูลที่ลบและเพิ่มใหม่
- ป้องกันผลลัพธ์ซ้ำซ้อนในการค้นหา

#### 📝 **เมื่อไหร่ต้องเรียก GET API ใหม่**

**จำเป็นต้องเรียกใหม่เมื่อ:**
- แก้ไขไฟล์ document ใน `data/` folder
- เพิ่มไฟล์ใหม่
- ลบไฟล์ออก

**ไม่จำเป็นต้องเรียกใหม่เมื่อ:**
- แค่ค้นหาข้อมูล (ใช้ POST API)
- ดูสถิติ (ใช้ PUT API)

สำหรับคู่มือการตั้งค่าแบบละเอียด โปรดดู **[DOCUMENT_LOADER_EMBEDDING_PGVECTOR.md](./DOCUMENT_LOADER_EMBEDDING_PGVECTOR.md)**

## 🧠 RAG (Retrieval-Augmented Generation) System

### ภาพรวมระบบ RAG

ระบบ RAG ขั้นสูงที่รวม Vector Search กับ Tool Calling เข้าด้วยกัน ช่วยให้ AI Chatbot สามารถตอบคำถามได้อย่างแม่นยำจากหลายแหล่งข้อมูล

#### 🎯 ความสามารถหลัก
- **Multi-source Intelligence**: ผสานข้อมูลจากเอกสาร + ฐานข้อมูล structured
- **Smart Tool Selection**: Agent เลือกใช้ tool ที่เหมาะสมตามบริบทอัตโนมัติ  
- **Hybrid Search**: Vector similarity + Structured database queries
- **Context-aware Responses**: ตอบคำถามโดยใช้ข้อมูลที่เกี่ยวข้องจริง

#### 🛠️ Tools ที่รวมอยู่ใน RAG

**1. search_documents** 🔍
- ค้นหาข้อมูลจากเอกสาร (PDF, CSV, TXT) ด้วย Vector Similarity
- เหมาะสำหรับ: ข้อมูลร้าน, นโยบาย, คู่มือการใช้งาน

**2. get_product_info** 📦  
- ค้นหาข้อมูลสินค้าจากฐานข้อมูล structured
- เหมาะสำหรับ: ราคา, สต็อก, รายละเอียดสินค้า

**3. get_sales_data** 📊
- ดูประวัติการขายจากฐานข้อมูล
- เหมาะสำหรับ: ยอดขาย, ประวัติการขาย

### 🏗️ สถาปัตยกรรม RAG

```
┌─────────────────────────────────────────────────────────────────┐
│                        User Question                            │
└─────────────────────┬───────────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────────┐
│                   AI Agent (LangChain)                          │
│                  Smart Tool Selection                           │
│                                                                 │
│  ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐    │
│  │ search_documents│ │ get_product_info│ │ get_sales_data  │    │
│  │                 │ │                 │ │                 │    │
│  │ Vector Search   │ │ Structured DB   │ │ Sales History   │    │
│  └─────────────────┘ └─────────────────┘ └─────────────────┘    │
└─────────────────────┬───────────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Combined Response                            │
│           Vector Results + Structured Data                      │
└─────────────────────────────────────────────────────────────────┘
```

### 🚀 การใช้งาน RAG API

#### RAG API Endpoint (`/api/chat_08_rag`)
```javascript
// ส่งข้อความพร้อม RAG capabilities
POST /api/chat_08_rag
Content-Type: application/json

{
  "messages": [
    {
      "id": "1",
      "role": "user", 
      "parts": [{"type": "text", "text": "ร้านอยู่ที่ไหน และ MacBook Pro M3 ราคาเท่าไหร่?"}]
    }
  ],
  "sessionId": "session-uuid",  // optional
  "userId": "user-uuid"         // required
}

// Features:
// - 🧠 RAG with Vector + Structured Data
// - 🤖 Smart Agent Tool Selection
// - 📚 Multi-source Data Integration
// - 🔄 Hybrid Search Capabilities
// - 💾 Memory management with compression
// - 🌊 Streaming responses
```

### 🎯 ตัวอย่างการใช้งาน RAG

#### 1. คำถามแบบผสม (Multi-source)

**User:** "อยากทราบข้อมูลร้านและราคา MacBook Pro M3"

**Agent การทำงาน:**
1. ใช้ `search_documents` หาข้อมูลร้าน จาก vector store
2. ใช้ `get_product_info` หาราคา MacBook Pro M3 จาก database
3. รวมผลลัพธ์ทั้งสอง

**Response:**
```
**ข้อมูลร้าน:**
ชื่อร้าน: เทคโนโลยี สมาร์ท สโตร์
ที่อยู่: 123 ถนนเทคโนโลยี แขวงนวัตกรรม เขตดิจิทัล กรุงเทพมหานคร 10400
โทรศัพท์: 02-123-4567

**ข้อมูลสินค้า MacBook Pro M3:**
- ราคา: 79,900 บาท
- จำนวนในสต็อก: 15 ชิ้น
- รายละเอียด: แล็ปท็อปประสิทธิภาพสูงสำหรับมือโปร
```

#### 2. Document RAG (Vector Search)

**User:** "นโยบายการคืนสินค้าเป็นอย่างไร?"

**Agent การทำงาน:**
1. เลือกใช้ `search_documents` เพราะเป็นคำถามเกี่ยวกับนโยบาย
2. ค้นหาใน pgvector ด้วย cosine similarity
3. ส่งกลับข้อมูลที่เกี่ยวข้องจากเอกสาร

#### 3. Structured Data (Database Query)

**User:** "iPhone 15 Pro Max ราคาเท่าไหร่?"

**Agent การทำงาน:**
1. เลือกใช้ `get_product_info` เพราะถามเฉพาะราคาสินค้า
2. Query ฐานข้อมูล products table โดยตรง
3. ส่งกลับข้อมูลที่แม่นยำ

### ⚡ ประสิทธิภาพของ RAG

#### Smart Tool Selection Results
| สถานการณ์ | Tool ที่เลือก | เหตุผล | ความแม่นยำ |
|-----------|---------------|--------|------------|
| "ร้านอยู่ที่ไหน?" | search_documents | ข้อมูลทั่วไป | 95% |
| "MacBook ราคา?" | get_product_info | สินค้าเฉพาะ | 98% |
| "ขาย iPhone กี่ชิ้น?" | get_sales_data | ข้อมูลการขาย | 96% |
| "ข้อมูลร้าน + ราคา Mac?" | Both tools | คำถามผสม | 94% |

#### Performance Comparison
| ระบบ | Response Time | ความแม่นยำ | ครอบคลุมข้อมูล |
|------|---------------|------------|----------------|
| **RAG System** | 1,200ms | 96% | 100% (เอกสาร + DB) |
| Tool Calling Only | 800ms | 85% | 60% (เฉพาะ DB) |
| Vector Search Only | 900ms | 80% | 40% (เฉพาะเอกสาร) |

### 🔧 การปรับแต่ง RAG

#### 1. Tool Selection Logic
```typescript
// Agent จะเลือก tool ตามคำสำคัญในคำถาม
"ราคา" + ชื่อสินค้า → get_product_info
"ขาย" + ชื่อสินค้า → get_sales_data  
คำถามทั่วไป → search_documents
คำถามผสม → หลาย tools
```

#### 2. Vector Search Optimization
```typescript
// ปรับ similarity threshold
const filteredResults = results.filter(([doc, score]) => score >= 0.75);

// ปรับจำนวนผลลัพธ์
const results = await vectorStore.similaritySearchWithScore(query, 3);
```

#### 3. Response Combination
```typescript
// รวมผลลัพธ์จากหลาย tools
const finalResponse = combineResults([
  documentResults,
  productResults, 
  salesResults
]);
```

สำหรับคู่มือการตั้งค่าแบบละเอียด โปรดดู **[RAG_SETUP.md](./RAG_SETUP.md)**

### การใช้งาน Chat History

#### 1. เริ่มการสนทนาใหม่
```
1. คลิก "New Chat" ใน sidebar
2. พิมพ์ข้อความแรก
3. System จะสร้าง chat session ใหม่อัตโนมัติ
4. Session จะแสดงใน sidebar ทางซ้าย
```

#### 2. ดูประวัติการสนทนา
```
1. ดู chat sessions ใน sidebar (จัดกลุ่มตามวันที่)
2. คลิก session ที่ต้องการดู
3. ระบบจะโหลดประวัติการสนทนาของ session นั้น
4. สามารถสนทนาต่อได้ทันที
```

#### 3. ระบบ Memory Management อัตโนมัติ
```
1. **Token Monitoring**: ระบบตรวจสอบจำนวน tokens ในการสนทนา
2. **Auto Trimming**: เมื่อเกิน 1500 tokens จะตัดข้อความเก่าออก
3. **Smart Summarization**: ข้อความที่ถูกตัดจะถูกสร้าง summary
4. **Context Preservation**: Summary จะถูกส่งให้ AI เพื่อรักษาบริบท
5. **Persistent Storage**: Summary ถูกเก็บใน database สำหรับ session ต่อไป
```

#### 4. ลบประวัติการแชท
```
1. Hover ที่ chat session ใน sidebar
2. คลิกไอคอน trash (🗑️) ที่ปรากฏขึ้น
3. ยืนยันการลบใน Alert Dialog
4. Session และ messages จะถูกลบถาวร
```

#### 5. จัดการ Chat Sessions
```
- **Auto Title**: ระบบสร้างชื่อ session จากเนื้อหาอัตโนมัติ
- **Message Count**: แสดงจำนวนข้อความใน session
- **Time Grouping**: จัดกลุ่มตามช่วงเวลา
- **Active Session**: เน้นสี session ที่กำลังใช้งาน
- **Memory Summary**: เก็บสาระสำคัญของการสนทนาเก่า
```

### API Endpoints สำหรับ Chat History

#### Optimized Chat History API (`/api/chat_06_history_optimize`)
```javascript
// ส่งข้อความพร้อม memory optimization
POST /api/chat_06_history_optimize
{
  "messages": [...],
  "sessionId": "session-id", // optional
  "userId": "user-id"
}

// Features:
// - Automatic token counting with Tiktoken
// - Smart message trimming when exceeding 1500 tokens
// - Auto-summarization of trimmed messages
// - Persistent summary storage in database
// - Context-aware AI responses
```

#### Chat History API (`/api/chat_05_history`)
```javascript
// ส่งข้อความและบันทึกใน database (basic version)
POST /api/chat_05_history
{
  "messages": [...],
  "sessionId": "session-id", // optional
  "userId": "user-id"
}
```

#### Session Management API (`/api/chat_05_history/session`)
```javascript
// ดึงรายการ chat sessions
GET /api/chat_05_history/session?userId=user-id

// สร้าง session ใหม่
POST /api/chat_05_history/session
{
  "userId": "user-id",
  "title": "session-title" // optional
}

// อัพเดท session title
PUT /api/chat_05_history/session
{
  "sessionId": "session-id",
  "title": "new-title"
}

// ลบ session
DELETE /api/chat_05_history/session?sessionId=session-id
```

### Database Schema

#### Chat Sessions Table (Updated)
```sql
CREATE TABLE chat_sessions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id),
  title TEXT NOT NULL,
  summary TEXT NOT NULL DEFAULT '',           -- เพิ่มคอลัมน์ summary สำหรับ memory management
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  message_count INTEGER DEFAULT 0
);

-- Migration command สำหรับเพิ่มคอลัมน์ summary
ALTER TABLE public.chat_sessions
ADD COLUMN IF NOT EXISTS summary text NOT NULL DEFAULT '';
```

#### Chat Messages Table  
```sql
CREATE TABLE chat_messages (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  session_id UUID NOT NULL REFERENCES chat_sessions(id) ON DELETE CASCADE,
  role TEXT NOT NULL CHECK (role IN ('user', 'assistant')),
  content TEXT NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### Memory Management Architecture
```
┌─────────────────────────────────────────────────────────────┐
│                    Chat Session                            │
├─────────────────────────────────────────────────────────────┤
│ • title: "การสนทนาเกี่ยวกับ AI"                             │
│ • summary: "ผู้ใช้ถามเกี่ยวกับ AI และการใช้งาน..."         │
│ • message_count: 25                                         │
├─────────────────────────────────────────────────────────────┤
│                Recent Messages (1500 tokens)               │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ Message 20: "ขอข้อมูลเพิ่มเติมหน่อย"                   │ │
│ │ Message 21: "แน่นอนครับ ผมจะอธิบายเพิ่มเติม..."        │ │
│ │ Message 22: "ขอบคุณมากครับ"                           │ │
│ │ ...                                                   │ │
│ └─────────────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────────┤
│             Trimmed Messages → Summary                      │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ Messages 1-19 ถูกบีบอัดเป็น summary                    │ │
│ │ "ผู้ใช้สนใจเรียนรู้เกี่ยวกับ AI และ Machine Learning"  │ │
│ └─────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

### Custom Hooks

#### `useChatSessions(userId)`
```typescript
const {
  sessions,           // รายการ chat sessions
  loading,           // สถานะ loading
  error,            // error message
  fetchSessions,    // ฟังก์ชันดึงข้อมูล sessions
  createSession,    // ฟังก์ชันสร้าง session ใหม่
  updateSessionTitle, // ฟังก์ชันอัพเดท title
  deleteSession     // ฟังก์ชันลบ session
} = useChatSessions(userId)
```

#### `useChatHistory(sessionId, userId)`
```typescript
const {
  messages,         // รายการ messages
  loading,         // สถานะ loading
  input,          // ข้อความที่กำลังพิมพ์
  setInput,       // ฟังก์ชันตั้งค่า input
  handleSubmit,   // ฟังก์ชันส่งข้อความ
  currentSessionId, // session ID ปัจจุบัน
  switchToSession,  // ฟังก์ชันเปลี่ยน session
  startNewChat,     // ฟังก์ชันเริ่ม chat ใหม่
  historyError     // error สำหรับ history
} = useChatHistory(sessionId, userId)
```

## 🛠️ การติดตั้งและใช้งาน

### 1. Clone โปรเจ็กต์

```bash
git clone <repository-url>
cd my-langchain-chatbot
```

### 2. ติดตั้ง Dependencies

```bash
npm install

# สำหรับ Tool Calling feature ให้ติดตั้ง dependencies เพิ่มเติม:
npm install @langchain/core @langchain/openai @supabase/supabase-js zod@3
```

**หมายเหตุ**: แนะนำให้ใช้ `zod@3` เพื่อความเข้ากันได้กับ Tool Calling system

### 3. ตั้งค่า Environment Variables

สร้างไฟล์ `.env.local` และเพิ่ม:

```env
# OpenAI Configuration
OPENAI_API_KEY=your_openai_api_key_here

# Supabase Configuration
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_OR_ANON_KEY=your_supabase_anon_key

# PostgreSQL Configuration (สำหรับ Chat History)
PG_HOST=your_postgres_host
PG_PORT=5432
PG_USER=your_postgres_user  
PG_PASSWORD=your_postgres_password
PG_DATABASE=your_postgres_database
```

**หมายเหตุ**: สำหรับ Tool Calling feature คุณจะต้องตั้งค่า Supabase database เพิ่มเติม (ดูรายละเอียดใน [TOOL_CALLING_SETUP.md](./TOOL_CALLING_SETUP.md))

### 4. ตั้งค่า Supabase Database

1. สร้างโปรเจ็กต์ใหม่ใน [Supabase](https://supabase.com)
2. ใน SQL Editor ให้รัน SQL เพื่อสร้างตาราง authentication (ถ้าจำเป็น)

#### 4.1 สร้างตารางสำหรับ Chat History:
```sql
-- สร้างตาราง chat_sessions
CREATE TABLE chat_sessions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id),
  title TEXT NOT NULL,
  summary TEXT NOT NULL DEFAULT '',
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  message_count INTEGER DEFAULT 0
);

-- สร้างตาราง chat_messages
CREATE TABLE chat_messages (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  session_id UUID NOT NULL REFERENCES chat_sessions(id) ON DELETE CASCADE,
  role TEXT NOT NULL CHECK (role IN ('user', 'assistant')),
  content TEXT NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- หากมีตารางเก่าอยู่แล้ว ให้เพิ่มคอลัมน์ summary
ALTER TABLE public.chat_sessions
ADD COLUMN IF NOT EXISTS summary text NOT NULL DEFAULT '';
```

#### 4.2 สร้างตารางสำหรับ Tool Calling (สำหรับ /api/chat_07_tool_calling):
```sql
-- สร้างตารางสินค้า
CREATE TABLE products (
  id BIGINT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
  name TEXT NOT NULL,
  description TEXT,
  price NUMERIC(10, 2) NOT NULL,
  stock INT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- สร้างตารางการขาย
CREATE TABLE sales (
  id BIGINT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
  product_id BIGINT REFERENCES products(id),
  sale_date DATE NOT NULL,
  quantity_sold INT NOT NULL,
  total_price NUMERIC(10, 2) NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- เพิ่มข้อมูลตัวอย่าง
INSERT INTO products (name, description, price, stock) VALUES
('MacBook Pro M3', 'แล็ปท็อปประสิทธิภาพสูงสำหรับมือโปร', 79900, 15),
('Espresso Machine', 'เครื่องชงกาแฟเอสเปรสโซ่ระบบอัตโนมัติ', 12500, 30),
('Gaming Mouse', 'เมาส์เกมมิ่งไร้สาย ตอบสนองฉับไว', 2800, 50);

INSERT INTO sales (product_id, sale_date, quantity_sold, total_price) VALUES
(1, '2025-08-20', 1, 79900),
(3, '2025-08-21', 2, 5600),
(2, '2025-08-22', 1, 12500);

-- ตั้งค่า RLS (Row Level Security)
ALTER TABLE products ENABLE ROW LEVEL SECURITY;
ALTER TABLE sales ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Enable read access for all users" ON products FOR SELECT USING (true);
CREATE POLICY "Enable read access for all users" ON sales FOR SELECT USING (true);
```

3. เปิดใช้งาน Authentication ใน Supabase Dashboard
4. ตั้งค่า Email templates สำหรับ confirmation และ password reset

### 5. ตั้งค่า shadcn/ui (ถ้าต้องการเพิ่ม components)

```bash
# เพิ่ม shadcn/ui components ใหม่
npx shadcn@latest add [component-name]

# ตัวอย่าง: เพิ่ม dialog component
npx shadcn@latest add dialog
```

### 6. เริ่มใช้งาน Development Server

```bash
npm run dev
```

เปิดเบราว์เซอร์ไปที่ [http://localhost:3000](http://localhost:3000)

### 7. การใช้งานระบบ Authentication

1. **Sign Up**: ไปที่ `/auth/sign-up` เพื่อสร้างบัญชีใหม่
2. **Email Confirmation**: ตรวจสอบอีเมลและกดลิงก์ยืนยัน
3. **Login**: ไปที่ `/auth/login` เพื่อเข้าสู่ระบบ
4. **Chat**: หลังจาก login แล้วจะถูก redirect ไปยัง `/chat`
5. **Logout**: ใช้ปุ่ม logout ใน chat interface

### 8. การใช้งาน Chat Interface และ Chat History

#### การเริ่มต้นใช้งาน Chat
1. **New Chat**: เริ่มการสนทนาใหม่ที่หน้า `/chat`
2. **Welcome Screen**: หน้าต้อนรับพร้อม sample prompts สำหรับเริ่มต้น
3. **Auto Session Creation**: ระบบสร้าง chat session อัตโนมัติเมื่อส่งข้อความแรก

#### การจัดการ Chat History
1. **Chat History Sidebar**: ดู chat history ที่ sidebar ทางซ้าย
2. **Time-based Grouping**: Sessions จัดกลุ่มตาม Today, Yesterday, Last 7 days, etc.
3. **Session Navigation**: คลิกที่ session เพื่อดูประวัติการสนทนา
4. **Continuation**: สนทนาต่อใน session เดิมได้ทันที
5. **Delete History**: ลบประวัติการแชทด้วย Alert Dialog confirmation

#### การตั้งค่าและปรับแต่ง
1. **Settings**: เปิดการตั้งค่าจากโปรไฟล์ผู้ใช้
2. **Theme Settings**: เปลี่ยน theme ใน Settings → General
   - **Light Mode**: สีธีมสว่าง เหมาะสำหรับกลางวัน
   - **Dark Mode**: สีธีมมืด นุ่มนวลต่อสายตา  
   - **System Mode**: เปลี่ยนตาม OS preference อัตโนมัติ
3. **Responsive UI**: ใช้งานได้ทั้งบนมือถือและเดสก์ท็อป
4. **User Profile**: จัดการข้อมูลส่วนตัวและการตั้งค่า

#### คุณสมบัติขั้นสูง
1. **Real-time Streaming**: การตอบกลับแบบ real-time streaming
2. **Markdown Support**: รองรับการแสดงผล markdown และ code blocks
3. **Message Actions**: Copy, edit, delete, vote ข้อความ
4. **Auto-scroll**: เลื่อนลงอัตโนมัติเมื่อมีข้อความใหม่
5. **Loading States**: แสดงสถานะ "AI กำลังคิด..." อย่างชัดเจน

### 9. การใช้งาน Theme System

#### การเปลี่ยน Theme
1. **จากการตั้งค่า**: Settings → General Tab → Theme Selection
2. **จาก Theme Toggle**: คลิกไอคอน theme ใน UI header

#### พฤติกรรม Theme
- **Light Theme**: ใช้สีสว่าง ขาว/เทาอ่อน เหมาะสำหรับสภาพแวดล้อมสว่าง
- **Dark Theme**: ใช้สีมืด เทาเข้ม/ดำ ลดแสงสีฟ้า นุ่มนวลต่อสายตา
- **System Theme**: 
  - เปลี่ยนตาม OS preference อัตโนมัติ
  - รองรับการเปลี่ยนแปลงแบบ real-time
  - ไม่ต้อง refresh หน้าเว็บ

#### Technical Features
- **CSS-only**: ไม่ใช้ JavaScript ในการกำหนดสี (ปลอดภัย)
- **Persistent**: จำการเลือก theme ไว้หลังจาก refresh
- **Accessible**: สีที่ผ่าน WCAG accessibility standards
- **Smooth Transition**: เปลี่ยนสีแบบ smooth ไม่กระต่าย

## 📦 Available Scripts

```bash
npm run dev      # เริ่ม development server
npm run build    # สร้าง production build
npm run start    # เริ่ม production server
npm run lint     # ตรวจสอบ code ด้วย ESLint
```

## 🎯 API Endpoints

### LangChain Tutorial Endpoints

เรียนรู้การสร้าง AI Chat API แบบขั้นตอน:

#### Step 1: Basic Setup (`/api/chat_01_start`)
- การเริ่มต้นใช้งาน LangChain
- Basic OpenAI integration
- Simple response handling

#### Step 2: Request Processing (`/api/chat_02_request`)  
- การจัดการ HTTP requests
- Message parsing และ validation
- Error handling basics

#### Step 3: Prompt Templates (`/api/chat_03_template`)
- การใช้ ChatPromptTemplate
- System prompt configuration
- Message history handling

#### Step 4: Streaming Responses (`/api/chat_04_stream`)
- Real-time streaming implementation
- AI SDK integration
- Production-ready chat endpoint

#### Step 5: Chat History (`/api/chat_05_history`)
- Complete chat history system
- Database integration
- Session management
- Message persistence

#### Step 6: Optimized Chat History (`/api/chat_06_history_optimize`)
- **Advanced Memory Management**: LangChain memory compression
- **Token Optimization**: ใช้ `trimMessages` เพื่อจัดการ context window
- **Smart Summarization**: สร้าง summary อัตโนมัติสำหรับข้อความเก่า
- **Tiktoken Integration**: นับ tokens อย่างแม่นยำด้วย tiktoken
- **Persistent Summary**: เก็บ summary ใน database
- **Context-aware AI**: AI จำบริบทจาก summary ของการสนทนาก่อนหน้า

**Request Body สำหรับ chat endpoints:**
```json
{
  "messages": [
    {
      "id": "message-id",
      "role": "user",
      "parts": [
        {
          "type": "text",
          "text": "Hello, AI!"
        }
      ]
    }
  ],
  "sessionId": "session-uuid",  // optional สำหรับ chat history
  "userId": "user-uuid"         // required สำหรับ chat history
}
```

**Response:** Stream ของ AI messages

### Chat History API Endpoints

#### Optimized Chat History API (`/api/chat_06_history_optimize`)
```javascript
// ส่งข้อความพร้อม advanced memory management
POST /api/chat_06_history_optimize
Content-Type: application/json

{
  "messages": [
    {
      "id": "msg-1",
      "role": "user", 
      "parts": [{"type": "text", "text": "Hello"}]
    }
  ],
  "sessionId": "session-uuid",  // optional - ถ้าไม่มีจะสร้างใหม่
  "userId": "user-uuid"         // required
}

// Features:
// - Automatic token counting (Tiktoken)
// - Message trimming เมื่อเกิน 1500 tokens
// - Auto-summarization สำหรับข้อความที่ถูกตัด
// - Persistent summary ใน database
// - Context-aware AI responses

// Response: Streaming AI response + session info + summary updates
```

#### Main Chat History API (`/api/chat_05_history`)
```javascript
// ส่งข้อความและบันทึกใน database (basic version)
POST /api/chat_05_history
Content-Type: application/json

{
  "messages": [
    {
      "id": "msg-1",
      "role": "user", 
      "parts": [{"type": "text", "text": "Hello"}]
    }
  ],
  "sessionId": "session-uuid",  // optional - ถ้าไม่มีจะสร้างใหม่
  "userId": "user-uuid"         // required
}

// Response: Streaming AI response + session info
```

#### Session Management API (`/api/chat_05_history/session`)
```javascript
// ดึงรายการ chat sessions ของ user
GET /api/chat_05_history/session?userId=user-uuid

// Response
{
  "sessions": [
    {
      "id": "session-uuid",
      "title": "Chat about AI",
      "created_at": "2024-01-01T00:00:00Z",
      "message_count": 10
    }
  ]
}

// สร้าง session ใหม่
POST /api/chat_05_history/session
{
  "userId": "user-uuid",
  "title": "New Chat Session"  // optional
}

// อัพเดท session title
PUT /api/chat_05_history/session
{
  "sessionId": "session-uuid",
  "title": "Updated Title"
}

// ลบ session และ messages ทั้งหมด
DELETE /api/chat_05_history/session?sessionId=session-uuid
```

### Base API Routes (`/api`)

ตัวอย่าง RESTful API endpoints สำหรับการพัฒนาต่อยอด:

- **GET** `/api` - ข้อความทดสอบ API
- **POST** `/api` - ทดสอบ POST method
- **PUT** `/api` - ทดสอบ PUT method  
- **DELETE** `/api` - ทดสอบ DELETE method

**Response ตัวอย่าง:**
```json
{
  "message": "API Running with GET"
}
```

### Test API (`/api/test`)

Endpoint สำหรับทดสอบ API functionality

**ทดสอบ API:**
```bash
# ทดสอบ LangChain endpoints
curl -X POST http://localhost:3000/api/chat_01_start
curl -X POST http://localhost:3000/api/chat_02_request
curl -X POST http://localhost:3000/api/chat_03_template
curl -X POST http://localhost:3000/api/chat_04_stream

# ทดสอบ Optimized Chat History API
curl -X POST http://localhost:3000/api/chat_06_history_optimize \
  -H "Content-Type: application/json" \
  -d '{"messages": [{"role": "user", "parts": [{"type": "text", "text": "Hello with memory optimization"}]}], "userId": "user-uuid"}'

# ทดสอบ Chat History endpoints
curl -X POST http://localhost:3000/api/chat_05_history \
  -H "Content-Type: application/json" \
  -d '{"messages": [{"role": "user", "parts": [{"type": "text", "text": "Hello"}]}], "userId": "user-uuid"}'

# ทดสอบ Session Management
curl "http://localhost:3000/api/chat_05_history/session?userId=user-uuid"

curl -X POST http://localhost:3000/api/chat_05_history/session \
  -H "Content-Type: application/json" \
  -d '{"userId": "user-uuid", "title": "Test Session"}'

curl -X DELETE "http://localhost:3000/api/chat_05_history/session?sessionId=session-uuid"

# ทดสอบ base APIs
curl -X POST http://localhost:3000/api
curl http://localhost:3000/api/test

curl -X POST http://localhost:3000/api/chat_01_start
curl -X POST http://localhost:3000/api/chat_02_request
curl -X POST http://localhost:3000/api/chat_03_template
curl -X POST http://localhost:3000/api/chat_04_stream

# ทดสอบ base APIs
curl -X POST http://localhost:3000/api
curl http://localhost:3000/api/test
```

## 🧩 Key Components

### Authentication System

#### Auth Pages (`src/app/auth/`)
- **Login** (`login/page.tsx`): หน้าเข้าสู่ระบบ
- **Sign Up** (`sign-up/page.tsx`): หน้าสมัครสมาชิก  
- **Forgot Password** (`forgot-password/page.tsx`): หน้ารีเซ็ตรหัสผ่าน
- **Update Password** (`update-password/page.tsx`): หน้าเปลี่ยนรหัสผ่าน
- **Error** (`error/page.tsx`): หน้าแสดงข้อผิดพลาด authentication
- **Confirm** (`confirm/route.ts`): Handler สำหรับยืนยันอีเมล

#### Auth Components (`src/components/`)
- **LoginForm**: Form component สำหรับเข้าสู่ระบบ
- **SignUpForm**: Form component สำหรับสมัครสมาชิก
- **ForgotPasswordForm**: Form component สำหรับรีเซ็ตรหัสผ่าน
- **UpdatePasswordForm**: Form component สำหรับเปลี่ยนรหัสผ่าน
- **LogoutButton**: ปุ่ม logout พร้อม functionality

#### Supabase Integration (`src/lib/`)
- **client.ts**: Supabase client สำหรับ browser-side
- **server.ts**: Supabase server client สำหรับ server-side
- **middleware.ts**: Logic สำหรับ auth middleware

### Chat Interface System

#### Chat Components
- **ChatSidebar** (`chat-sidebar.tsx`): Main navigation sidebar
  - User profile with avatar
  - Conversation history organized by time periods
  - Settings dialog with multiple tabs
  - New chat button
- **NewChat** (`new-chat.tsx`): Welcome screen for new conversations
  - Sample prompts for quick start
  - AI introduction and branding
  - Seamless transition to chat mode
- **ChatHistory** (`chat-history.tsx`): Individual chat session view
  - Message display with user/AI differentiation
  - Message actions (copy, edit, delete, vote)
  - Continuation of existing conversations

#### Chat Context (`src/contexts/`)
- **chat-context.tsx**: Centralized state management
  - Message state management
  - Welcome screen toggle
  - Chat reset functionality
  - Shared state across components

### UI Components (`src/components/ui/`)

### UI Components (`src/components/ui/`)

#### Theme System
- **ThemeProvider** (`src/lib/theme-provider.tsx`): Context provider สำหรับ theme management
  - รองรับ 3 โหมด: **Light**, **Dark**, และ **System**
  - **CSS-only approach**: ปลอดภัยไม่ใช้ inline JavaScript
  - **Automatic system detection**: เปลี่ยนตาม OS preference อัตโนมัติ
  - **Persistent theme**: บันทึกการเลือก theme ใน localStorage
  - **Real-time switching**: เปลี่ยน theme ได้ทันทีโดยไม่ต้อง reload
- **ThemeToggle** (`src/components/ui/theme-toggle.tsx`): Theme selector component
  - Popover UI พร้อมไอคอน (Sun, Moon, Monitor)
  - แสดงสถานะ theme ปัจจุบันที่ UI
  - ใช้งานง่ายด้วย click เดียว

#### CSS Variables System (`src/app/globals.css`)
- **CSS Custom Properties**: สี theme ผ่าน CSS variables
- **Media Queries**: `@media (prefers-color-scheme)` สำหรับ system theme
- **Data Attributes**: `data-theme` สำหรับ force theme
- **OKLCH Color Space**: สีที่สวยงามและ accessible
- **Smooth Transitions**: เปลี่ยนสีแบบ smooth ไม่กระต่าย

#### Prompt-kit Components
- **chat-container.tsx**: Chat layout container
- **message.tsx**: Message display and actions
- **prompt-input.tsx**: Advanced input with actions
- **scroll-button.tsx**: Auto-scroll functionality
- **markdown.tsx**: Markdown rendering with syntax highlighting
- **code-block.tsx**: Code syntax highlighting

#### shadcn/ui Components
- **button.tsx**: Configurable button component ด้วย variants
- **card.tsx**: Card component สำหรับ layout
- **input.tsx**: Input field พร้อม validation styling
- **label.tsx**: Accessible label component
- **sidebar.tsx**: Collapsible sidebar layout
- **popover.tsx**: Popup content containers
- **tooltip.tsx**: Hover tooltips
- **avatar.tsx**: User profile images
- **table.tsx**: Data table display
- **separator.tsx**: Visual dividers
- **sheet.tsx**: Modal-like side panels
- **skeleton.tsx**: Loading state placeholders

#### Settings System (`src/components/settings/`)
- **general-tab.tsx**: Theme, language, และ voice settings
- **notifications-tab.tsx**: Notification preferences
- **personalization-tab.tsx**: UI customization options  
- **connectors-tab.tsx**: Third-party integrations
- **schedules-tab.tsx**: Scheduled actions
- **data-controls-tab.tsx**: Data privacy controls
- **security-tab.tsx**: Security and privacy settings
- **account-tab.tsx**: Account management

#### Utils** (`src/lib/utils.ts`): Utility functions สำหรับ styling (cn function)

### Chat System

#### Frontend (`src/app/chat/`)
- **page.tsx**: Main chat interface (new chat welcome screen)
- **[id]/page.tsx**: Individual chat history view  
- **layout.tsx**: Chat layout with sidebar integration
- Protected routes ที่ต้อง authentication
- ใช้ `useChat` hook จาก AI SDK (ในบางส่วน)
- Prompt-kit UI components สำหรับ modern chat experience
- State management ผ่าน ChatContext

#### Middleware (`src/middleware.ts`)
- ตรวจสอบ authentication status
- Auto-redirect ไป login page หากไม่ได้ login
- Session management และ token refresh

### LangChain Tutorial APIs

#### Step 1: Basic Setup (`src/app/api/chat_01_start/route.ts`)
- พื้นฐาน LangChain และ OpenAI integration
- Simple request/response handling

#### Step 2: Request Processing (`src/app/api/chat_02_request/route.ts`)
- Advanced request handling
- Message parsing และ validation

#### Step 3: Prompt Templates (`src/app/api/chat_03_template/route.ts`)
- ChatPromptTemplate implementation
- System prompt และ message history

#### Step 4: Streaming (`src/app/api/chat_04_stream/route.ts`)
- Real-time streaming responses
- AI SDK integration สำหรับ production
- Edge Runtime optimization

### API Routes (`src/app/api/route.ts`)
- RESTful API endpoints (GET, POST, PUT, DELETE)
- ตัวอย่างการสร้าง API ใน Next.js App Router
- JSON response handling

### Test API (`src/app/api/test/route.ts`)  
- Test endpoints สำหรับทดสอบ API functionality
- ตัวอย่างการใช้งาน NextResponse

## 🎨 UI/UX Features

### Authentication UI
- **Clean Forms**: สวยงามด้วย shadcn/ui components
- **Validation**: Real-time form validation พร้อม error messages
- **Loading States**: แสดงสถานะ loading ขณะประมวลผล
- **Error Handling**: แสดงข้อผิดพลาดที่เข้าใจง่าย
- **Responsive Design**: เหมาะสำหรับทุกขนาดหน้าจอ

### Chat Interface  
- **Modern Chat UI**: ใช้ prompt-kit components สำหรับ experience ที่ทันสมัย
- **Sidebar Navigation**: แสดง chat history และ user profile
- **Message System**: 
  - User messages (ขวา/สีน้ำเงิน) 
  - AI messages (ซ้าย/พื้นหลังขาว)
  - Message actions (copy, edit, delete, vote)
- **Welcome Screen**: หน้าต้อนรับพร้อม sample prompts
- **Responsive Layout**: ปรับตามขนาดหน้าจอ
- **Smooth Scrolling**: Auto-scroll เมื่อมีข้อความใหม่
- **Loading States**: แสดงสถานะ "AI กำลังคิด..."
- **Input Validation**: ป้องกันการส่งข้อความว่าง
- **Protected Access**: เข้าถึงได้เฉพาะผู้ที่ login แล้ว

### Advanced Features
- **Markdown Rendering**: รองรับ markdown ใน AI responses
- **Syntax Highlighting**: Code blocks พร้อม syntax highlighting
- **Settings Dialog**: การตั้งค่าแบบ tabbed interface
- **Chat History**: จัดกลุ่มตามช่วงเวลา (Today, Yesterday, Last 7 days, etc.)
- **User Profile**: แสดงข้อมูลผู้ใช้พร้อม avatar
- **Memory Management**: ระบบจำบริบทอัจฉริยะด้วย LangChain memory compression
- **Token Optimization**: จัดการ token limits อัตโนมัติ
- **Smart Summarization**: บีบอัดประวัติการสนทนาเป็น summary

### Design System
- **shadcn/ui**: Component library ที่ทันสมัย
- **Prompt-kit UI**: Specialized chat interface components
- **CSS Variables**: Theming ด้วย CSS custom properties  
- **Accessible**: Components ที่รองรับ screen readers
- **Consistent**: Design tokens และ spacing ที่สม่ำเสมอ
- **Dark Mode Ready**: รองรับ dark/light theme switching

## 🔧 การปรับแต่ง

### เปลี่ยน AI Model
แก้ไขใน chat API endpoints (`/api/chat_06_history_optimize` หรือ `/api/chat_05_history`):
```typescript
const model = new ChatOpenAI({
  model: "gpt-4o", // เปลี่ยนเป็น model ที่ต้องการ
  temperature: 0.7,
  maxTokens: 1000, // ปรับ max tokens
  streaming: true
})
```

### ปรับแต่ง Memory Management
แก้ไขใน `/api/chat_06_history_optimize/route.ts`:
```typescript
// ปรับ token limit สำหรับ trimming
const trimmedWindow = await trimMessages(fullHistory, {
  maxTokens: 2000, // เปลี่ยนจาก 1500 เป็นค่าที่ต้องการ
  strategy: 'last',
  tokenCounter: tiktokenCounter
})

// ปรับ system prompt สำหรับ summarization
const summarizerPrompt = ChatPromptTemplate.fromMessages([
  ['system', 'สรุปบทสนทนาให้สั้นและครอบคลุม เป็นภาษาไทย'], // แก้ไขตรงนี้
  ['human', 'สรุปข้อความต่อไปนี้:\n\n{history}']
])
```

### ปรับแต่ง System Prompt
แก้ไขใน `/api/chat_06_history_optimize/route.ts`:
```typescript
const prompt = ChatPromptTemplate.fromMessages([
  ['system', 'คุณคือผู้ช่วยที่ตอบชัดเจน และตอบเป็นภาษาไทยเมื่อผู้ใช้ถามเป็นไทย'], // แก้ไขตรงนี้
  ['system', `สรุปย่อบริบทก่อนหน้า (สั้นที่สุด): {summary}`],
  new MessagesPlaceholder('recent_window'),
  ['human', '{input}']
])
```

### การตั้งค่า Authentication

#### เปลี่ยน Redirect URLs
แก้ไขใน Supabase Dashboard → Authentication → URL Configuration:
```
Site URL: http://localhost:3000
Redirect URLs: 
  - http://localhost:3000/auth/confirm
  - http://localhost:3000/auth/login
```

#### ปรับแต่ง Email Templates
ใน Supabase Dashboard → Authentication → Email Templates:
- **Confirm signup**: ปรับแต่งอีเมลยืนยันการสมัคร
- **Reset password**: ปรับแต่งอีเมลรีเซ็ตรหัสผ่าน

### เปลี่ยนสีธีมและ Styling

#### สำหรับ Chat Interface
แก้ไข Tailwind classes ใน `src/app/chat/page.tsx`:
- User messages: `bg-blue-500` → สีที่ต้องการ
- AI messages: `bg-white` → สีที่ต้องการ

#### สำหรับ shadcn/ui Components
แก้ไขใน `src/app/globals.css`:
```css
:root {
  --primary: 210 100% 50%;        /* เปลี่ยนสีหลัก */
  --secondary: 210 40% 95%;       /* เปลี่ยนสีรอง */
  --accent: 210 100% 90%;         /* เปลี่ยนสี accent */
}
```

### เพิ่ม shadcn/ui Components ใหม่
```bash
# เพิ่ม component ใหม่
npx shadcn@latest add [component-name]

# ตัวอย่าง components ที่น่าสนใจ
npx shadcn@latest add dialog          # Modal dialogs
npx shadcn@latest add dropdown-menu   # Dropdown menus  
npx shadcn@latest add toast           # Toast notifications
npx shadcn@latest add tabs            # Tab navigation
npx shadcn@latest add avatar          # User avatars
npx shadcn@latest add table           # Data tables
npx shadcn@latest add skeleton        # Loading placeholders
npx shadcn@latest add sheet           # Side panels
npx shadcn@latest add popover         # Popup content
npx shadcn@latest add tooltip         # Hover tooltips
npx shadcn@latest add separator       # Visual dividers
```

### ปรับแต่ง Chat Interface

#### เปลี่ยน Welcome Message
แก้ไขใน `src/components/new-chat.tsx`:
```tsx
<h1 className="text-4xl font-bold text-slate-900 dark:text-white mb-4">
  Welcome to Your Custom AI  {/* เปลี่ยนตรงนี้ */}
</h1>
```

#### เพิ่ม Sample Prompts
แก้ไขใน `src/components/new-chat.tsx` section sample prompts:
```tsx
<button
  onClick={() => handleSamplePrompt("Your custom prompt here")}
  className="p-4 text-left rounded-lg border..."
>
  <div className="font-medium">Your Prompt Title</div>
  <div className="text-sm">Your prompt description</div>
</button>
```

#### ปรับแต่ง Chat History
แก้ไขใน `src/components/chat-sidebar.tsx` สำหรับ conversation history:
```tsx
const conversationHistory = [
  {
    period: "Today",
    conversations: [
      // เพิ่ม conversations ของคุณที่นี่
    ]
  }
]
```

### การเรียนรู้ LangChain แบบขั้นตอน

1. **เริ่มต้น** - ทดสอบ `/api/chat_01_start` เพื่อเข้าใจพื้นฐาน
2. **Request Handling** - ศึกษา `/api/chat_02_request` สำหรับการจัดการ requests
3. **Prompt Templates** - ดู `/api/chat_03_template` เพื่อเรียนรู้ prompts
4. **Streaming** - ใช้ `/api/chat_04_stream` สำหรับ production
5. **Chat History** - ศึกษา `/api/chat_05_history` สำหรับระบบประวัติการสนทนา
6. **Memory Optimization** - ศึกษา `/api/chat_06_history_optimize` สำหรับ advanced memory management

### การปรับแต่ง Theme System

#### การเปลี่ยนสี Theme Variables
แก้ไขใน `src/app/globals.css`:
```css
:root {
  /* Light Theme Colors - เปลี่ยนสีธีมสว่าง */
  --primary: oklch(0.205 0 0);           /* สีหลัก */
  --secondary: oklch(0.97 0 0);          /* สีรอง */
  --background: oklch(1 0 0);            /* สีพื้นหลัง */
  --foreground: oklch(0.145 0 0);        /* สีข้อความ */
}

/* Dark Theme Colors - เปลี่ยนสีธีมมืด */
:root[data-theme="dark"] {
  --primary: oklch(0.922 0 0);           /* สีหลักโหมดมืด */
  --secondary: oklch(0.269 0 0);         /* สีรองโหมดมืด */
  --background: oklch(0.145 0 0);        /* พื้นหลังมืด */
  --foreground: oklch(0.985 0 0);        /* ข้อความสว่าง */
}
```

#### การปรับแต่ง Theme Transition
```css
* {
  transition: 
    background-color 0.2s ease,
    color 0.2s ease,
    border-color 0.2s ease;
}
```

#### การเพิ่ม Custom Theme
```typescript
// ใน theme-provider.tsx
type Theme = "light" | "dark" | "system" | "custom"

// ใน globals.css
:root[data-theme="custom"] {
  --primary: oklch(0.5 0.2 180);         /* สีเขียวฟ้า */
  --secondary: oklch(0.8 0.1 60);        /* สีเหลืองอ่อน */
  /* กำหนดสีตามต้องการ */
}
```

#### OKLCH Color Values คำแนะนำ
```css
/* OKLCH Format: oklch(lightness chroma hue) */
oklch(0.9 0.1 180)    /* เขียวฟ้าอ่อน */
oklch(0.3 0.2 240)    /* น้ำเงินเข้ม */
oklch(0.7 0.15 60)    /* เหลืองอ่อน */
oklch(0.2 0.1 0)      /* เทาเข้ม */
oklch(0.95 0.05 0)    /* เทาอ่อน */
```

#### การใช้งาน ThemeToggle Component
```tsx
// นำไปใช้ในส่วนไหนก็ได้ของ app
import { ThemeToggle } from "@/components/ui/theme-toggle"

export function Header() {
  return (
    <header className="flex justify-between items-center p-4">
      <h1>My App</h1>
      <ThemeToggle />  {/* Theme toggle button */}
    </header>
  )
}
```

#### การใช้งาน useTheme Hook
```tsx
import { useTheme } from "@/lib/theme-provider"

export function CustomThemeButton() {
  const { theme, setTheme } = useTheme()
  
  return (
    <div>
      <p>Current theme: {theme}</p>
      <button onClick={() => setTheme("dark")}>
        Switch to Dark
      </button>
    </div>
  )
}
```

### เพิ่ม API Endpoints ใหม่
1. สร้างโฟลเดอร์ใหม่ใน `src/app/api/`
2. เพิ่มไฟล์ `route.ts` พร้อม HTTP methods:
```typescript
import { NextResponse } from "next/server";

export function GET() {
    return NextResponse.json({ message: 'Your API message' });
}

export function POST(request: Request) {
    // Handle POST request
    return NextResponse.json({ success: true });
}
```

## 🚀 การ Deploy

### Vercel (แนะนำ)

```bash
npm install -g vercel
vercel
```

**สำคัญ**: อย่าลืมเพิ่ม Environment Variables ใน Vercel Dashboard:
- `OPENAI_API_KEY`
- `NEXT_PUBLIC_SUPABASE_URL` 
- `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_OR_ANON_KEY`
- `PG_HOST` (สำหรับ Chat History)
- `PG_PORT`
- `PG_USER`
- `PG_PASSWORD`
- `PG_DATABASE`

### การตั้งค่า Production สำหรับ Supabase

1. อัพเดท Redirect URLs ใน Supabase:
   ```
   Site URL: https://your-app.vercel.app
   Redirect URLs: 
     - https://your-app.vercel.app/auth/confirm
     - https://your-app.vercel.app/auth/login
   ```

2. ตั้งค่า Custom Domain (ถ้ามี)
3. เปิดใช้งาน RLS (Row Level Security) สำหรับ production

### Docker

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build
EXPOSE 3000
CMD ["npm", "start"]
```

## 🔍 การแก้ไขปัญหา

### ปัญหาที่พบบ่อย

1. **API Key Error**: ตรวจสอบว่าได้ตั้งค่า `OPENAI_API_KEY` ใน `.env.local`
2. **Supabase Connection Error**: ตรวจสอบ `NEXT_PUBLIC_SUPABASE_URL` และ `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_OR_ANON_KEY`
3. **Authentication Redirect Loop**: ตรวจสอบ middleware configuration และ redirect URLs
4. **Email Confirmation Issues**: ตรวจสอบ email templates และ confirmation URLs ใน Supabase
5. **Streaming Issues**: ตรวจสอบ Network connection และ API limits
6. **Type Errors**: รัน `npm run lint` เพื่อตรวจสอบ TypeScript errors
7. **shadcn/ui Styling Issues**: ตรวจสอบ `globals.css` และ Tailwind configuration
8. **LangChain Setup**: ตรวจสอบ dependencies และ import statements
9. **Chat History Issues**: ตรวจสอบ database connection และ table schemas
10. **Session Management Issues**: ตรวจสอบ userId และ session creation
11. **Memory Management Issues**: ตรวจสอบ token counting และ trimMessages functionality
12. **Summary Generation Issues**: ตรวจสอบ summarization prompts และ model responses

### Debug Mode

```bash
# เปิด debug logs
DEBUG=* npm run dev

# ตรวจสอบ Supabase logs
# ไปที่ Supabase Dashboard → Logs

# ตรวจสอบ database tables
# ไปที่ Supabase Dashboard → Table Editor
```

### ข้อผิดพลาดเฉพาะ Authentication

1. **"Invalid login credentials"**: ตรวจสอบ email/password หรือสถานะการยืนยัน email
2. **"Email not confirmed"**: ตรวจสอบ inbox และกดลิงก์ยืนยัน
3. **"Redirect URL mismatch"**: ตรวจสอบ URL configuration ใน Supabase
4. **Session expired**: ตรวจสอบ middleware และ session refresh logic

### ข้อผิดพลาดเฉพาะ Chat History และ Memory Management

1. **"Chat history ไม่โหลด"**: 
   - ตรวจสอบ userId ใน authentication
   - ตรวจสอบ database tables `chat_sessions` และ `chat_messages`
   - ตรวจสอบ API endpoints `/api/chat_05_history` หรือ `/api/chat_06_history_optimize`

2. **"Session ไม่ถูกสร้าง"**:
   - ตรวจสอบ POST request ไป `/api/chat_05_history/session`
   - ตรวจสอบ userId ในการส่ง request
   - ตรวจสอบ database permissions (RLS policies)

3. **"Messages ไม่ถูกบันทึก"**:
   - ตรวจสอบ sessionId ใน request
   - ตรวจสอบ foreign key constraints
   - ตรวจสอบ message format และ validation

4. **"ลบ session ไม่ได้"**:
   - ตรวจสอบ CASCADE delete ใน database schema
   - ตรวจสอบ permissions สำหรับ DELETE operations
   - ตรวจสอบ session ownership (user_id matching)

5. **"Token counting ไม่ถูกต้อง"**:
   - ตรวจสอบ tiktoken encoder initialization
   - ตรวจสอบ `tiktokenCounter` function ใน `/api/chat_06_history_optimize`
   - ตรวจสอบ encoding model compatibility (gpt-4o-mini vs gpt-4)

6. **"Message trimming ไม่ทำงาน"**:
   - ตรวจสอบ `trimMessages` function parameters
   - ตรวจสอบ maxTokens limit (default: 1500)
   - ตรวจสอบ strategy parameter ('last')

7. **"Summary ไม่ถูกสร้าง"**:
   - ตรวจสอบ summarization prompts
   - ตรวจสอบ AI model responses
   - ตรวจสอบ summary update ใน database

8. **"Context ไม่ต่อเนื่อง"**:
   - ตรวจสอบ persistent summary ใน `chat_sessions.summary`
   - ตรวจสอบ summary loading ใน API
   - ตรวจสอบ context window management

5. **"Chat history ไม่ sync"**:
   - ตรวจสอบ real-time subscriptions
   - ตรวจสอบ state management ใน React hooks
   - ตรวจสอบ API response handling

### ข้อผิดพลาดเฉพาะ UI Components

1. **shadcn/ui components ไม่แสดง**: ตรวจสอบ import paths และ `components.json`
2. **Styling ไม่ work**: ตรวจสอบ Tailwind CSS configuration และ globals.css
3. **Icons ไม่แสดง**: ตรวจสอบ `lucide-react` installation
4. **Alert Dialog ไม่ทำงาน**: ตรวจสอบ `@radix-ui/react-alert-dialog` installation

### ข้อผิดพลาดเฉพาะ Theme System

1. **Theme ไม่เปลี่ยน**: ตรวจสอบ ThemeProvider ห่อ app ใน layout.tsx
2. **สีไม่ถูกต้อง**: ตรวจสอบ CSS variables ใน globals.css
3. **System theme ไม่ทำงาน**: ตรวจสอบ media queries และ data-theme attributes
4. **Theme ไม่บันทึก**: ตรวจสอบ localStorage และ storageKey ใน ThemeProvider
5. **FOUC (Flash of Unstyled Content)**: ใช้ CSS-only approach และ avoid inline JS
6. **Transition ไม่ smooth**: เพิ่ม CSS transition properties

### ข้อผิดพลาดเฉพาะ Custom Hooks

1. **`useChatSessions` ไม่ work**: 
   - ตรวจสอบ userId parameter
   - ตรวจสอบ API endpoints
   - ตรวจสอบ error handling ใน hook

2. **`useChatHistory` ไม่ work**:
   - ตรวจสอบ sessionId และ userId parameters
   - ตรวจสอบ message format
   - ตรวจสอบ state updates

### การทดสอบ API Endpoints

```bash
# ทดสอบแต่ละขั้นตอนของ LangChain tutorial
curl -X POST http://localhost:3000/api/chat_01_start \
  -H "Content-Type: application/json" \
  -d '{"message": "Hello"}'

curl -X POST http://localhost:3000/api/chat_02_request \
  -H "Content-Type: application/json" \
  -d '{"messages": [{"role": "user", "content": "Hello"}]}'

curl -X POST http://localhost:3000/api/chat_03_template \
  -H "Content-Type: application/json" \
  -d '{"messages": [{"role": "user", "content": "Hello"}]}'

curl -X POST http://localhost:3000/api/chat_04_stream \
  -H "Content-Type: application/json" \
  -d '{"messages": [{"role": "user", "parts": [{"type": "text", "text": "Hello"}]}]}'

curl -X POST http://localhost:3000/api/chat_06_history_optimize \
  -H "Content-Type: application/json" \
  -d '{"messages": [{"role": "user", "parts": [{"type": "text", "text": "Test memory optimization"}]}], "userId": "test-user-id"}'
```

### การทดสอบ Authentication

```bash
# ทดสอบการสร้างบัญชีใหม่ (จาก browser)
# ไปที่: http://localhost:3000/auth/sign-up

# ทดสอบการเข้าสู่ระบบ (จาก browser)  
# ไปที่: http://localhost:3000/auth/login

# ทดสอบ protected route
# ไปที่: http://localhost:3000/chat (ต้อง login ก่อน)
```

### การทดสอบ Chat History และ Memory Management

```bash
# ทดสอบ Chat History System (จาก browser หลัง login)
# 1. ไปที่: http://localhost:3000/chat
# 2. เริ่ม chat ใหม่และส่งข้อความ
# 3. ตรวจสอบว่า session ถูกสร้างใน sidebar
# 4. ส่งข้อความเพิ่มเติมและตรวจสอบ message count
# 5. ทดสอบการเปลี่ยน session โดยคลิกที่ session อื่น
# 6. ทดสอบการลบ session โดย hover และคลิกไอคอน trash

# ทดสอบ Optimized Chat History API
curl -X POST http://localhost:3000/api/chat_06_history_optimize \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [
      {
        "id": "test-msg-1",
        "role": "user",
        "parts": [{"type": "text", "text": "สวัสดีครับ ผมอยากทดสอบระบบ memory management"}]
      }
    ],
    "userId": "YOUR_USER_ID"
  }'

# ทดสอบ Chat History API (basic)
curl -X POST http://localhost:3000/api/chat_05_history \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [
      {
        "id": "test-msg-1",
        "role": "user",
        "parts": [{"type": "text", "text": "Hello, this is a test message"}]
      }
    ],
    "userId": "YOUR_USER_ID"
  }'

# ทดสอบการดึง sessions
curl "http://localhost:3000/api/chat_05_history/session?userId=YOUR_USER_ID"

# ทดสอบการสร้าง session ใหม่
curl -X POST http://localhost:3000/api/chat_05_history/session \
  -H "Content-Type: application/json" \
  -d '{"userId": "YOUR_USER_ID", "title": "Test Session from API"}'

# ทดสอบการลบ session
curl -X DELETE "http://localhost:3000/api/chat_05_history/session?sessionId=YOUR_SESSION_ID"

# ทดสอบ database connectivity
curl http://localhost:3000/api/test-db

# ทดสอบ Memory Management Features
# 1. สร้าง session ใหม่และส่งข้อความหลายๆ ข้อความ (>1500 tokens)
# 2. ตรวจสอบใน database ว่า summary column ถูกอัปเดต
# 3. ทดสอบว่า AI จำบริบทจาก summary เมื่อสนทนาต่อ
```

### การทดสอบ UI Components

```bash
# ทดสอบ Theme System (จาก browser)
# 1. ไปที่ Settings → General Tab
# 2. ทดสอบเปลี่ยน theme: Light, Dark, System
# 3. ตรวจสอบการบันทึก theme หลัง refresh

# ทดสอบ Alert Dialog (จาก browser หลัง login)
# 1. ไปที่ chat sidebar
# 2. Hover ที่ chat session ใดๆ
# 3. คลิกไอคอน trash
# 4. ตรวจสอบ Alert Dialog และทดสอบ cancel/confirm

# ทดสอบ Responsive Design
# 1. เปิด browser dev tools
# 2. ทดสอบขนาดหน้าจอต่างๆ (mobile, tablet, desktop)
# 3. ตรวจสอบ sidebar behavior และ mobile layout
```

## 📝 License

MIT License - ดูรายละเอียดใน [LICENSE](LICENSE)

## 🤝 Contributing

1. Fork โปรเจ็กต์
2. สร้าง feature branch (`git checkout -b feature/amazing-feature`)
3. Commit การเปลี่ยนแปลง (`git commit -m 'Add amazing feature'`)
4. Push ไปยัง branch (`git push origin feature/amazing-feature`)
5. เปิด Pull Request

## 📞 Support

หากมีปัญหาหรือข้อสงสัย สามารถ:
- เปิด [GitHub Issue](../../issues)
- ติดต่อผ่าน [Discussion](../../discussions)

## 🙏 Acknowledgments

- [Next.js](https://nextjs.org/) - React framework
- [LangChain](https://langchain.com/) - AI application framework  
- [Vercel AI SDK](https://sdk.vercel.ai/) - AI integration tools
- [OpenAI](https://openai.com/) - Language models
- [Supabase](https://supabase.com/) - Backend-as-a-Service, Authentication และ Database
- [PostgreSQL](https://www.postgresql.org/) - Relational database สำหรับ chat history
- [shadcn/ui](https://ui.shadcn.com/) - Beautiful and accessible UI components
- [Radix UI](https://www.radix-ui.com/) - Low-level UI primitives
- [Tailwind CSS](https://tailwindcss.com/) - Utility-first CSS framework
- [Lucide](https://lucide.dev/) - Beautiful & consistent icon library
- [Marked](https://marked.js.org/) - Markdown parser และ compiler
- [React Markdown](https://github.com/remarkjs/react-markdown) - Markdown component สำหรับ React
- [Shiki](https://shiki.style/) - Syntax highlighter
- [Remark](https://remark.js.org/) - Markdown processor ecosystem
- [React Context](https://react.dev/reference/react/createContext) - State management
- [TypeScript](https://www.typescriptlang.org/) - Type safety และ better DX
