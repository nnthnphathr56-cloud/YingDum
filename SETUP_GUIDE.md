# คู่มือการติดตั้ง ตั้งค่า Supabase และ Deploy เว็บไซต์
## SAMAKKHI LINK : ศึกเชื่อมคำ สามัคคีเภท

---

## 1. ไฟล์ที่ส่งมอบในโปรเจกต์

- [index.html](file:///d:/ไทย/index.html) — เว็บไซต์เกมฉบับสมบูรณ์ในไฟล์เดียว (HTML5 + CSS3 ใน `<style>` + Vanilla JS ใน `<script>`)
- [supabase/01_schema.sql](file:///d:/ไทย/supabase/01_schema.sql) — ตารางทั้งหมด 13 ตาราง, Foreign Keys, Unique Constraints, Indexes และ Realtime Publication
- [supabase/02_rls.sql](file:///d:/ไทย/supabase/02_rls.sql) — Row Level Security (RLS) และฟังก์ชัน `is_admin()` ป้องกันการโกงคะแนนและไม่เปิดเผยเฉลยก่อนเวลา
- [supabase/03_functions_rpc.sql](file:///d:/ไทย/supabase/03_functions_rpc.sql) — Server-side RPCs (`SECURITY DEFINER`) สำหรับการเล่นเกม, ตรวจคำตอบ, คำนวณคะแนน, Multiplayer Battle Arena, Real-time Leaderboard และ Admin
- [supabase/04_seed_data.sql](file:///d:/ไทย/supabase/04_seed_data.sql) — ข้อมูลตั้งต้น (โหมดเกม, เหรียญรางวัล Achievements และชุดคำถามวรรณคดีสามัคคีเภทคำฉันท์ครบทั้ง 4 โหมด)

---

## 2. ขั้นตอนตั้งค่า Supabase (สร้างฐานข้อมูล, RLS, RPC และ Seed Data)

1. เข้าไปที่ [https://supabase.com](https://supabase.com) แล้วสร้างโปรเจกต์ใหม่ (**New Project**)
2. ไปที่เมนูด้านซ้าย **SQL Editor** → กด **New Query**
3. นำโค้ดจากไฟล์ SQL มารัน **ตามลำดับ 1 → 4** ดังนี้:
   1. รัน [01_schema.sql](file:///d:/ไทย/supabase/01_schema.sql) (สร้างตารางและ Index ทั้งหมด)
   2. รัน [02_rls.sql](file:///d:/ไทย/supabase/02_rls.sql) (เปิด RLS และสร้าง Policy ป้องกันข้อมูล)
   3. รัน [03_functions_rpc.sql](file:///d:/ไทย/supabase/03_functions_rpc.sql) (สร้างฟังก์ชัน Server-side Validation & Scoring)
   4. รัน [04_seed_data.sql](file:///d:/ไทย/supabase/04_seed_data.sql) (เพิ่มข้อมูลคำถามและเหรียญรางวัล)

---

## 3. ขั้นตอนตั้งค่า Anonymous Authentication

1. ใน Supabase Dashboard ไปที่ **Authentication → Sign In / Providers** (หรือ **Authentication → Settings**)
2. ค้นหาหัวข้อ **Anonymous Sign-Ins** แล้วเปิดสวิตช์เป็น **ON (Allow anonymous sign-ins)**
3. กด **Save**
   - ผู้เล่นจะเข้าเล่นได้ทันทีโดยไม่ต้องสมัครสมาชิก และในอนาคตสามารถเชื่อมบัญชีอีเมล/OAuth เพิ่มเข้ากับ `auth.users` เดิมได้โดยข้อมูลไม่หาย

### การสร้างบัญชีผู้ดูแลระบบ (Admin)
1. ไปที่ **Authentication → Users → Add user → Create new user** กรอกอีเมลและรหัสผ่านสำหรับผู้ดูแลระบบ
2. เข้าสู่ระบบด้วยบัญชีนั้นผ่านหน้าเว็บ 1 ครั้ง (คลิกไอคอน `🛡️` บนแถบนำทาง) หรือคัดลอก `User UID` จากหน้า Users แล้วรันคำสั่ง SQL ใน **SQL Editor**:
```sql
-- แทนที่ <ADMIN_USER_UUID> ด้วย UID ของบัญชี Admin
INSERT INTO public.profiles (id, player_code, display_name, avatar_id, role)
VALUES ('<ADMIN_USER_UUID>', 'SMK-ADMIN1', 'ผู้ดูแลระบบ', 'king', 'admin')
ON CONFLICT (id) DO UPDATE SET role = 'admin';
```
> หมายเหตุ: ผู้เล่นทั่วไปไม่สามารถเปลี่ยนค่า `role` ของตนเองได้ เพราะ RLS บล็อกการแก้ไขตาราง `profiles` โดยตรงไว้แล้ว

---

## 4. ขั้นตอนเปิดใช้งาน Supabase Realtime

ไฟล์ `01_schema.sql` ได้รันคำสั่งเพิ่มตารางเข้า `supabase_realtime` ไว้ให้แล้ว แต่ควรตรวจสอบซ้ำใน Dashboard:
1. ไปที่ **Database → Publications** (หรือ **Replication**)
2. เลือก `supabase_realtime`
3. ตรวจสอบว่าตารางต่อไปนี้เปิดใช้งาน (**ON**) อยู่:
   - `leaderboard`
   - `game_rooms`
   - `room_players`
   - `game_settings`

---

## 5. วิธีใส่ Supabase URL และ Anon Key ใน `index.html`

1. ใน Supabase Dashboard ไปที่ **Project Settings → API**
2. คัดลอกค่า:
   - **Project URL** (เช่น `https://xxxxxxxxxxxx.supabase.co`)
   - **anon / public key** (เริ่มต้นด้วย `eyJ...`)
   > ⚠️ **คำเตือนด้านความปลอดภัย:** ห้ามคัดลอก `service_role` key มาใส่ใน `index.html` เด็ดขาด!
3. เปิดไฟล์ [index.html](file:///d:/ไทย/index.html) ค้นหาส่วน `const CONFIG = { ... }` แล้วแทนที่ค่า:
```javascript
const CONFIG = {
  SUPABASE_URL: 'https://xxxxxxxxxxxx.supabase.co',
  SUPABASE_ANON_KEY: 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...',
  APP_NAME: 'SAMAKKHI LINK',
  TIMEZONE: 'Asia/Bangkok'
};
```

---

## 6. วิธี Deploy เว็บไซต์บน Vercel (หรือ Static Hosting)

### วิธีที่ 1: Deploy ผ่าน Vercel CLI
1. ติดตั้ง Vercel CLI (หากยังไม่มี): `npm i -g vercel`
2. เปิด Terminal ในโฟลเดอร์ `d:\ไทย` (ที่มีไฟล์ `index.html`)
3. รันคำสั่ง:
```bash
vercel --prod
```
4. ตอบค่าเริ่มต้น (Framework Preset: `Other`, Output Directory: `.`) เว็บไซต์จะออนไลน์ทันทีด้วย HTTPS

### วิธีที่ 2: Deploy ผ่าน GitHub + Vercel Dashboard
1. Push ไฟล์ `index.html` ขึ้น GitHub Repository (แนะนำไม่ควรส่งโฟลเดอร์หรือ key ลับที่ไม่จำเป็น หากเป็น repo สาธารณะ `SUPABASE_ANON_KEY` เป็นคีย์สาธารณะที่ออกแบบมาให้ใช้คู่กับ RLS ได้อย่างปลอดภัย)
2. เข้า [https://vercel.com](https://vercel.com) → **Add New Project** → เลือก Repository
3. ไม่ต้องตั้ง Build Command (เว้นว่าง) → กด **Deploy**

---

## 7. วิธีทดสอบระบบ Multiplayer (Battle Arena)

1. เปิดเว็บไซต์บนเบราว์เซอร์ **2 หน้าต่าง** (เช่น หน้าต่างปกติ 1 บาน และหน้าต่าง Incognito / มือถืออีก 1 เครื่อง เพื่อให้ได้ `auth.uid()` คนละคนกัน)
2. **หน้าต่างที่ 1 (Host):**
   - ตั้งชื่อผู้เล่น (เช่น `เจ้าเมืองเวสาลี`)
   - ไปที่แท็บ **สนามประลอง** → กด **สร้างห้องแข่งขันใหม่**
   - จะได้ **รหัสห้อง 6 หลัก** และลิงก์เชิญ
3. **หน้าต่างที่ 2 (Player 2):**
   - ตั้งชื่อผู้เล่นต่างจากคนแรก (ลองทดสอบกรอกชื่อซ้ำ จะต้องถูกปฏิเสธและแจ้งเตือนว่าชื่อซ้ำในห้อง)
   - กรอกรหัสห้อง 6 หลักแล้วกด **เข้าร่วมสนามประลอง**
   - ตรวจสอบว่าเห็นรายชื่อผู้เล่นครบทั้ง 2 คนแบบ Real-time โดยไม่ต้อง Refresh
4. **เริ่มแข่งขัน:**
   - หน้าต่างที่ 1 กด **เริ่มการแข่งขัน** ทั้ง 2 หน้าต่างจะเข้าสู่คำถามข้อที่ 1 พร้อมกันและตัวจับเวลาเดินตรงกันจากเวลา Server
   - ทดสอบกด **Refresh (F5)** ระหว่างการแข่งขัน ระบบจะกู้คืนห้อง ข้อปัจจุบัน และคะแนนเดิมกลับมาทันที
   - เมื่อจบทุกข้อ ตรวจสอบหน้า **Podium** อันดับที่ 1–3 และการบันทึกคะแนนเข้า Leaderboard

---

## 8. วิธีทดสอบระบบ Real-time Leaderboard

1. เปิดแท็บ **อันดับคะแนน (Real-time Leaderboard)** ค้างไว้ในหน้าต่างที่ 1 และตรวจสอบว่าป้ายมุมขวาบนแสดง `● REALTIME LIVE`
2. เปิดหน้าต่างที่ 2 ไปเล่นโหมดใดก็ได้ (เช่น **Word Connection** หรือ **Mystery Challenge**) จนจบเกม
3. สังเกตหน้าต่างที่ 1 โดย **ไม่ต้อง Refresh หน้าเว็บ**:
   - คะแนนและอันดับของผู้เล่นจากหน้าต่างที่ 2 จะอัปเดตเข้ามาในตารางทันทีพร้อม Animation ไฮไลต์แถวที่เลื่อนอันดับ
   - ทดสอบสลับแท็บ **Global Ranking**, **Weekly Ranking**, **Daily Ranking** และ **Room Ranking**
   - ทดสอบกรณีคะแนนเท่ากัน: ผู้เล่นที่ทำคะแนนถึงยอดนั้นก่อนจะอยู่ด้านบน (`last_score_at ASC`)
