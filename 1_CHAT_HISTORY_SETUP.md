# Chat History System Setup Guide

## 📋 สิ่งที่เราได้สร้างมา

### 1. Database Schema (PostgreSQL/Supabase)
```sql
-- ตารางสำหรับเก็บข้อมูลของแต่ละห้องแชท (สำหรับ Sidebar)
CREATE TABLE public.chat_sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(), -- ID ของห้องแชท
    user_id UUID REFERENCES auth.users(id), -- ID ผู้ใช้ (ถ้ามีระบบ Login)
    title TEXT NOT NULL DEFAULT 'New Chat', -- ชื่อห้องแชท
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ตารางสำหรับเก็บข้อความ (ตาม Format ของ LangChain)
-- ชื่อตารางสามารถเปลี่ยนได้ แต่ต้องตรงกับในโค้ด
CREATE TABLE public.chat_messages (
    id SERIAL PRIMARY KEY,
    session_id TEXT NOT NULL, -- session_id นี้จะใช้ UUID จาก Frontend
    message JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- สร้าง Index เพื่อเพิ่มความเร็วในการดึงข้อมูล
CREATE INDEX ON public.chat_messages (session_id);
CREATE INDEX ON public.chat_sessions (user_id, created_at DESC);


-- (แนะนำ) เปิดใช้งาน Row Level Security เพื่อความปลอดภัย
ALTER TABLE public.chat_sessions ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.chat_messages ENABLE ROW LEVEL SECURITY;

-- สร้าง Policy ให้เจ้าของข้อมูลเท่านั้นที่เข้าถึงได้ (ต้องมีระบบ auth.users)
CREATE POLICY "Allow own access" ON public.chat_sessions
    FOR ALL USING (auth.uid() = user_id);

-- สำหรับ chat_messages จะซับซ้อนขึ้นเล็กน้อย อาจจะต้องเช็ค session_id ว่าเป็นของผู้ใช้หรือไม่
-- หรือสร้าง function ขึ้นมาช่วยในการตรวจสอบ
-- ตัวอย่างเบื้องต้น:
CREATE POLICY "Allow access based on session" ON public.chat_messages
    FOR ALL USING (
        EXISTS (
            SELECT 1 FROM chat_sessions
            WHERE chat_sessions.id::text = chat_messages.session_id
            AND chat_sessions.user_id = auth.uid()
        )
    );
```

### 2. API Routes

#### `/api/chat_05_history/route.ts`
- **POST**: ส่งข้อความและรับคำตอบจาก AI พร้อมบันทึกประวัติ
- **GET**: ดึงประวัติข้อความของ session นั้นๆ

#### `/api/chat_05_history/session/route.ts`
- **GET**: ดึงรายการ chat sessions ทั้งหมด
- **POST**: สร้าง chat session ใหม่
- **PUT**: อัพเดท title ของ session
- **DELETE**: ลบ session และข้อความทั้งหมด

### 3. React Hooks

#### `useChatSessions()`
จัดการรายการ chat sessions:
- `sessions`: รายการ sessions ทั้งหมด
- `createSession()`: สร้าง session ใหม่
- `updateSessionTitle()`: แก้ไข title
- `deleteSession()`: ลบ session

#### `useChatHistory()`
จัดการการสนทนาและประวัติ:
- `messages`: ข้อความทั้งหมดใน session ปัจจุบัน
- `sendMessage()`: ส่งข้อความใหม่
- `switchToSession()`: เปลี่ยน session
- `startNewChat()`: เริ่มการสนทนาใหม่

### 4. Example Component
`ChatHistoryExample` - Component ตัวอย่างที่แสดงการใช้งานแบบเต็มรูปแบบ

## 🚀 การติดตั้งและใช้งาน

### 1. ตั้งค่า Environment Variables
สร้างไฟล์ `.env.local`:
```env
OPENAI_API_KEY=your_openai_api_key_here
DATABASE_URL=postgresql://username:password@host:port/database
```

### 2. ติดตั้ง Dependencies
```bash
npm install pg @types/pg
```

### 3. สร้างตารางในฐานข้อมูล
รัน SQL commands ด้านบนในฐานข้อมูล PostgreSQL/Supabase ของคุณ

### 4. ทดสอบระบบ
เข้าไปที่ `/test-history` เพื่อทดสอบระบบ Chat History

## 🔧 การปรับแต่ง

### เปลี่ยน AI Model
แก้ไขใน `/api/chat_05_history/route.ts`:
```typescript
const model = new ChatOpenAI({
  model: "gpt-4o-mini", // เปลี่ยนเป็นรุ่นที่ต้องการ
  temperature: 0.7,
  maxTokens: 1000,
})
```

### เพิ่ม Authentication
1. เพิ่ม user authentication ในระบบ
2. อัพเดท `user_id` ใน API routes
3. ปรับ Row Level Security policies

### ปรับแต่ง UI
แก้ไข `ChatHistoryExample` component ให้เข้ากับ design system ของคุณ

## 🔍 การทดสอบ

### 1. ทดสอบ API Endpoints
```bash
# ทดสอบสร้าง session ใหม่
curl -X POST http://localhost:3000/api/chat_05_history/session \
  -H "Content-Type: application/json" \
  -d '{"title": "Test Chat"}'

# ทดสอบดึงรายการ sessions
curl http://localhost:3000/api/chat_05_history/session

# ทดสอบส่งข้อความ
curl -X POST http://localhost:3000/api/chat_05_history \
  -H "Content-Type: application/json" \
  -d '{"messages": [{"role": "user", "content": "สวัสดี"}], "sessionId": "your-session-id"}'
```

### 2. ทดสอบผ่าน UI
1. เข้าไปที่ `http://localhost:3000/test-history`
2. กดปุ่ม "New Chat" เพื่อสร้างห้องแชทใหม่
3. พิมพ์ข้อความและทดสอบการสนทนา
4. ทดสอบการสลับระหว่างห้องแชท

## 📁 โครงสร้างไฟล์

```
src/
├── app/
│   ├── api/
│   │   └── chat_05_history/
│   │       ├── route.ts              # Main chat API
│   │       └── session/
│   │           └── route.ts          # Session management API
│   └── test-history/
│       └── page.tsx                  # Test page
├── components/
│   └── chat-history-example.tsx     # Example component
└── hooks/
    ├── use-chat-sessions.ts          # Sessions management hook
    └── use-chat-history.ts           # Chat functionality hook
```

## 🐛 การแก้ไขปัญหา

### Database Connection Issues
1. ตรวจสอบ `DATABASE_URL` ใน `.env.local`
2. ตรวจสอบการเชื่อมต่อ PostgreSQL
3. ตรวจสอบ SSL configuration สำหรับ production

### API Errors
1. ตรวจสอบ logs ใน console
2. ตรวจสอบ `OPENAI_API_KEY`
3. ตรวจสอบโครงสร้างตารางในฐานข้อมูล

### Streaming Issues
1. ตรวจสอบ `runtime = "edge"` configuration
2. ตรวจสอบ `dynamic = 'force-dynamic'`
3. ตรวจสอบ network connectivity

## 📚 เอกสารเพิ่มเติม

- [LangChain Documentation](https://docs.langchain.com/)
- [AI SDK Documentation](https://sdk.vercel.ai/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Supabase Documentation](https://supabase.com/docs)

## 🎯 การพัฒนาต่อ

1. เพิ่มการค้นหาใน chat history
2. เพิ่ม export/import chat sessions
3. เพิ่ม chat templates
4. เพิ่ม file upload และ image support
5. เพิ่ม real-time collaboration
