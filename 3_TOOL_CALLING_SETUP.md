# 🛠️ Tool Calling Setup Guide with Supabase

คู่มือการตั้งค่า Tool Calling สำหรับ AI Chatbot ที่สามารถค้นหาข้อมูลสินค้าและการขายจาก Supabase Database

## 📋 สารบัญ

1. [ภาพรวมระบบ](#ภาพรวมระบบ)
2. [การตั้งค่า Supabase Database](#การตั้งค่า-supabase-database)
3. [การตั้งค่า Environment Variables](#การตั้งค่า-environment-variables)
4. [โครงสร้าง Tools](#โครงสร้าง-tools)
5. [การทดสอบระบบ](#การทดสอบระบบ)
6. [ฟีเจอร์พิเศษ](#ฟีเจอร์พิเศษ)

## 🎯 ภาพรวมระบบ

ระบบ Tool Calling นี้ช่วยให้ AI Chatbot สามารถ:
- ✅ ค้นหาข้อมูลสินค้า (ราคา, สต็อก, รายละเอียด)
- ✅ ดูประวัติการขายของสินค้า
- ✅ แสดงผลลัพธ์เป็นตารางที่สวยงาม
- ✅ จัดการ Database Connection Error อย่างเหมาะสม
- ✅ รองรับคำค้นหาภาษาไทยและอังกฤษ

## 🔧 ติดตั้ง Dependencies

ติดตั้ง dependencies ที่จำเป็นสำหรับโปรเจกต์นี้:

```bash
npm install @langchain/core @langchain/openai @supabase/supabase-js zod@3
```
หมายเหตุ: แนะนำให้ใช้ `zod@3` เพื่อความเข้ากันได้กับโค้ดในโปรเจกต์นี้


## 🗄️ การตั้งค่า Supabase Database

### Step 1: สร้างตารางในฐานข้อมูล

เข้าไปที่ Supabase Dashboard → SQL Editor และรันคำสั่งต่อไปนี้:

```sql
-- 1. สร้างตารางเก็บข้อมูลสินค้า (products)
CREATE TABLE products (
  id BIGINT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
  name TEXT NOT NULL,
  description TEXT,
  price NUMERIC(10, 2) NOT NULL,
  stock INT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- 2. สร้างตารางเก็บข้อมูลการขาย (sales)
CREATE TABLE sales (
  id BIGINT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
  product_id BIGINT REFERENCES products(id), -- เชื่อมความสัมพันธ์กับตาราง products
  sale_date DATE NOT NULL,
  quantity_sold INT NOT NULL,
  total_price NUMERIC(10, 2) NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- 3. ใส่ข้อมูลสินค้าตัวอย่าง
INSERT INTO products (name, description, price, stock) VALUES
('MacBook Pro M3', 'แล็ปท็อปประสิทธิภาพสูงสำหรับมือโปร', 79900, 15),
('Espresso Machine', 'เครื่องชงกาแฟเอสเปรสโซ่ระบบอัตโนมัติ', 12500, 30),
('Gaming Mouse', 'เมาส์เกมมิ่งไร้สาย ตอบสนองฉับไว', 2800, 50);

-- 4. ใส่ข้อมูลการขายตัวอย่าง
-- สมมติว่า id ของ MacBook, Espresso, Mouse คือ 1, 2, 3 ตามลำดับ
INSERT INTO sales (product_id, sale_date, quantity_sold, total_price) VALUES
(1, '2025-08-20', 1, 79900),
(3, '2025-08-21', 2, 5600),
(2, '2025-08-22', 1, 12500),
(1, '2025-08-25', 1, 79900),
(3, '2025-08-26', 5, 14000);
```

### Step 2: ตั้งค่า Row Level Security (RLS)

เปิดใช้งาน RLS สำหรับความปลอดภัย:

```sql
-- เปิดใช้งาน RLS
ALTER TABLE products ENABLE ROW LEVEL SECURITY;
ALTER TABLE sales ENABLE ROW LEVEL SECURITY;

-- สร้าง Policy สำหรับอ่านข้อมูล (อนุญาตให้ทุกคนอ่านได้)
CREATE POLICY "Enable read access for all users" ON products FOR SELECT USING (true);
CREATE POLICY "Enable read access for all users" ON sales FOR SELECT USING (true);
```

## 🔐 การตั้งค่า Environment Variables

เพิ่มตัวแปรต่อไปนี้ในไฟล์ `.env.local`:

```env
# Supabase Configuration
NEXT_PUBLIC_SUPABASE_URL=https://your-project-id.supabase.co
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_OR_ANON_KEY=your-anon-key

# OpenAI Configuration
OPENAI_API_KEY=your-openai-api-key

# PostgreSQL Configuration (สำหรับ chat history)
PG_HOST=your-postgres-host
PG_PORT=5432
PG_USER=your-postgres-user
PG_PASSWORD=your-postgres-password
PG_DATABASE=your-postgres-database
```

## 🛠️ โครงสร้าง Tools

### Tool 1: getProductInfoTool

**หน้าที่:** ค้นหาข้อมูลสินค้า (ชื่อ, ราคา, สต็อก, รายละเอียด)

```typescript
const getProductInfoTool = new DynamicStructuredTool({
  name: "get_product_info",
  description: "ค้นหาข้อมูลสินค้าจากฐานข้อมูล รวมถึงราคาและจำนวนคงคลัง (stock)",
  schema: z.object({
    productName: z.string().describe("ชื่อของสินค้าที่ต้องการค้นหา")
  }),
  func: async ({ productName }) => {
    // ค้นหาข้อมูลจาก Supabase
    // แสดงผลเป็นรายการหรือตารางตามจำนวนข้อมูล
  }
});
```

**ตัวอย่างการใช้งาน:**
- "MacBook Pro M3 ราคาเท่าไหร่?"
- "Gaming Mouse มีในสต็อกไหม?"
- "ดูข้อมูลสินค้าที่มีคำว่า mouse"

### Tool 2: getSalesDataTool

**หน้าที่:** ดูประวัติการขายของสินค้า

```typescript
const getSalesDataTool = new DynamicStructuredTool({
  name: "get_sales_data",
  description: "ดูประวัติการขายของสินค้า",
  schema: z.object({
    productName: z.string().describe("ชื่อของสินค้าที่ต้องการดูข้อมูลการขาย")
  }),
  func: async ({ productName }) => {
    // ค้นหาประวัติการขายจาก Supabase
    // แสดงผลเป็นรายการหรือตารางพร้อมสรุป
  }
});
```

**ตัวอย่างการใช้งาน:**
- "ดูข้อมูลการขายของ MacBook Pro M3"
- "Gaming Mouse ขายไปแล้วกี่ชิ้น?"
- "สรุปยอดขาย Espresso Machine"

## 🧪 การทดสอบระบบ

### Test Case 1: ถามราคาสินค้า

```javascript
console.log("\n--- Test Case 1: ถามราคาสินค้า (ใช้ get_product_info) ---");
let result1 = await agentExecutor.invoke({
  input: "MacBook Pro M3 ราคาเท่าไหร่ และมีของในสต็อกไหม?",
  chat_history: chatHistory
});
console.log("AI Response:", result1.output);
chatHistory.push(...result1.steps[0].messages); // บันทึกประวัติ
```

**ผลลัพธ์ที่คาดหวัง:**
```
ข้อมูลสินค้า "MacBook Pro M3":
- ราคา: 79,900 บาท
- จำนวนในสต็อก: 15 ชิ้น
- รายละเอียด: แล็ปท็อปประสิทธิภาพสูงสำหรับมือโปร
```

### Test Case 2: ถามข้อมูลการขาย

```javascript
console.log("\n--- Test Case 2: ถามข้อมูลการขาย (ใช้ get_sales_data) ---");
let result2 = await agentExecutor.invoke({
  input: "ช่วยดูข้อมูลการขายของ 'Espresso Machine' ให้หน่อย",
  chat_history: chatHistory
});
console.log("AI Response:", result2.output);
chatHistory.push(...result2.steps[0].messages);
```

**ผลลัพธ์ที่คาดหวัง:**
```
ประวัติการขายของสินค้า "Espresso Machine":
- วันที่ขาย: 22/8/2568
- จำนวนที่ขาย: 1 ชิ้น
- ยอดขาย: 12,500 บาท
```

### Test Case 3: ถามคำถามซับซ้อน

```javascript
console.log("\n--- Test Case 3: ถามคำถามซับซ้อน (ใช้ทั้ง 2 tools) ---");
let result3 = await agentExecutor.invoke({
  input: "Gaming Mouse ขายไปได้กี่ชิ้นแล้ว และตอนนี้เหลือในสต็อกเท่าไหร่?",
  chat_history: chatHistory
});
console.log("AI Response:", result3.output);
```

**ผลลัพธ์ที่คาดหวัง:**
```
ข้อมูลสินค้า "Gaming Mouse":
- ราคา: 2,800 บาท
- จำนวนในสต็อก: 50 ชิ้น
- รายละเอียด: เมาส์เกมมิ่งไร้สาย ตอบสนองฉับไว

ประวัติการขายของสินค้า "Gaming Mouse" ทั้งหมด 2 รายการ:

| วันที่ขาย | จำนวนที่ขาย (ชิ้น) | ยอดขาย (บาท) |
|-----------|-------------------|---------------|
| 21/8/2568 | 2 | 5,600 |
| 26/8/2568 | 5 | 14,000 |

**สรุป:**
- ขายรวม: 7 ชิ้น
- ยอดขายรวม: 19,600 บาท
```

## ✨ ฟีเจอร์พิเศษ

### 1. การแสดงผลแบบตาราง

ระบบจะแสดงผลต่างกันตามจำนวนข้อมูล:
- **1 รายการ:** แสดงเป็นรายการ
- **หลายรายการ:** แสดงเป็นตาราง Markdown

### 2. Database Error Handling

เมื่อเกิดปัญหาการเชื่อมต่อฐานข้อมูล:
- ✅ แสดงข้อความเป็นมิตร: "ขออภัยครับ ขณะนี้ไม่สามารถเข้าถึงฐานข้อมูลได้"
- ✅ หยุดการบันทึกประวัติการสนทนา
- ✅ ระบบยังคงทำงานได้สำหรับคำถามทั่วไป

### 3. การค้นหาที่ฉลาด

รองรับการค้นหาด้วย:
- ✅ ชื่อสินค้าภาษาไทยและอังกฤษ
- ✅ คำค้นหาที่คล้ายกัน (เช่น "เมาส์" หา "mouse")
- ✅ การค้นหาแบบ partial match (ILIKE)

### 4. Memory Management

- ✅ Token counting และ message trimming
- ✅ Automatic summarization
- ✅ Chat history optimization

## 🚀 การ Deploy

1. **Build the project:**
   ```bash
   npm run build
   ```

2. **Test locally:**
   ```bash
   npm run dev
   ```

3. **Deploy to Vercel:**
   ```bash
   npm run deploy
   ```

## 🔧 Troubleshooting

### ปัญหาที่พบบ่อย:

1. **Tool ไม่ทำงาน:** ตรวจสอบ Environment Variables
2. **Database connection error:** ตรวจสอบ Supabase URL และ API Key
3. **RLS Policy:** ตรวจสอบ Row Level Security settings
4. **OpenAI API error:** ตรวจสอบ API Key และ quota

### Debug Tips:

- เปิด `verbose: true` ใน AgentExecutor เพื่อดู debug logs
- ตรวจสอบ Network tab ใน Browser DevTools
- ดู Console logs ใน Terminal และ Browser

---

🎉 **ขอให้สนุกกับการพัฒนา AI Chatbot ที่ฉลาดขึ้น!**