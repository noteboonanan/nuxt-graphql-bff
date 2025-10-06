# 🚀 TaskFlow - ระบบจัดการ Task & Ticket

ระบบจัดการงานและตั๋วงาน (Task & Ticket Management System) ที่สร้างด้วย **Nuxt 4** พร้อมด้วย UI ที่สวยงามและทันสมัย

## ✨ ฟีเจอร์หลัก

### 📋 จัดการงาน (Tasks)
- **Kanban Board** แสดงงานใน 3 สถานะ:
  - 🟡 รอดำเนินการ (Todo)
  - 🔵 กำลังทำ (In Progress) 
  - 🟢 เสร็จสิ้น (Done)
- **การลากและวาง** งานระหว่างสถานะต่างๆ
- **ความสำคัญ** (สูง, กลาง, ต่ำ) พร้อมสีแยกประเภท
- **วันที่ครบกำหนด** พร้อมการเตือนเมื่อเกินกำหนด
- **ผู้รับผิดชอบ** และการมอบหมายงาน

### 📁 จัดการโปรเจค
- **เพิ่ม/แก้ไข/ลบ** โปรเจค
- **กำหนดสีประจำโปรเจค** เพื่อง่ายต่อการจำแนก
- **ติดตามความคืบหน้า** ด้วยแถบความคืบหน้า
- **สถิติงาน** ในแต่ละโปรเจค

### 👥 จัดการสมาชิก
- **เพิ่มสมาชิก** พร้อมข้อมูลส่วนตัว
- **บทบาท** (ผู้ดูแลระบบ, ผู้จัดการ, นักพัฒนา, นักออกแบบ, นักทดสอบ)
- **Telegram ID** เพื่อรับการแจ้งเตือน
- **ทักษะ** และข้อมูลการติดต่อ
- **สถานะออนไลน์** และประวัติการใช้งาน

### ✅ สร้างและจัดการ Task
- **Modal สร้าง Task ใหม่** ด้วยฟอร์มที่ครบถ้วน
- **แท็ก** สำหรับจัดกลุ่มงาน
- **ความคิดเห็น** และการสนทนาในงาน
- **รายละเอียดงาน** แบบละเอียด

### 🤖 ตั้งค่า Telegram Bot
- **การแจ้งเตือนอัตโนมัติ** ผ่าน Telegram
- **ปรับแต่งการแจ้งเตือน** ว่าจะแจ้งเมื่อไหร่บ้าง:
  - 📝 เมื่อสร้างงานใหม่
  - 👤 เมื่อมอบหมายงาน
  - ✅ เมื่องานเสร็จสิ้น
  - ⚠️ เมื่องานเกินกำหนด
- **ทดสอบการส่งข้อความ** ก่อนใช้งานจริง

### 🔍 Filter และ Search
- **กรองตามโปรเจค** เพื่อดูงานในโปรเจคที่สนใจ
- **กรองตามสมาชิก** เพื่อดูงานของคนที่ต้องการ
- **ค้นหาสมาชิก** ตามชื่อหรืออีเมล
- **กรองตามบทบาท** ของสมาชิก

### 📊 Dashboard และสถิติ
- **ภาพรวมงานทั้งหมด** ด้วยตัวเลขสถิติ
- **กิจกรรมล่าสุด** ในระบบ
- **ความคืบหน้าโปรเจค** แบบกราฟิก
- **การดำเนินการด่วน** สำหรับเข้าถึงฟีเจอร์หลัก

## 🎨 จุดเด่นของ UI/UX

### 🌈 สีสันและการออกแบบ
- **Gradient สีสดใส** และทันสมัย
- **Dark Mode** รองรับการใช้งานในหลากหลายสภาพแวดล้อม
- **Animation** ที่นุ่มนวลและไม่รบกวน
- **Card Design** ที่สวยงามและเป็นระเบียบ

### 📱 Responsive Design
- **รองรับทุกขนาดหน้าจอ** จากมือถือถึงเดสก์ท็อป
- **Navigation แบบ Tabs** เข้าถึงง่าย
- **Mobile Menu** สำหรับอุปกรณ์มือถือ
- **Touch-friendly** ใช้งานสะดวกบนมือถือ

### ⚡ Performance
- **Fast Loading** ด้วย Nuxt 4
- **Smooth Transitions** ระหว่างหน้าต่างๆ
- **Optimized Images** และ Assets
- **Progressive Enhancement**

## 🛠️ เทคโนโลยีที่ใช้

### Frontend Framework
- **Nuxt 4** - Full-stack framework สำหรับ Vue.js
- **Vue 3** - Progressive JavaScript framework
- **TypeScript** - Static type checking

### Styling
- **TailwindCSS** - Utility-first CSS framework
- **Lucide Icons** - Beautiful open-source icons
- **Custom CSS** - สำหรับ animations และ effects พิเศษ

### Development Tools
- **Vite** - Fast build tool
- **ESLint** - Code linting
- **Prettier** - Code formatting

## 🚀 การติดตั้งและใช้งาน

### ข้อกำหนดระบบ
- Node.js 18+ 
- npm หรือ yarn

### ขั้นตอนการติดตั้ง

1. **Clone โปรเจค**
```bash
git clone <repository-url>
cd nuxt-graphql-bff
```

2. **ติดตั้ง Dependencies**
```bash
npm install
```

3. **รันเซิร์ฟเวอร์ Development**
```bash
npm run dev
```

4. **เปิดเบราว์เซอร์**
```
http://localhost:3000
```

### การ Build สำหรับ Production

```bash
# สร้าง build
npm run build

# รัน production server
npm run preview
```

## 🎯 การใช้งาน

### 1. เริ่มต้นใช้งาน
- เข้าสู่ระบบที่ `http://localhost:3000`
- ดู Dashboard เพื่อภาพรวมของระบบ

### 2. สร้างโปรเจคแรก
- ไปที่หน้า "โปรเจค"
- คลิก "เพิ่มโปรเจคใหม่"
- กรอกข้อมูลและเลือกสี

### 3. เพิ่มสมาชิกทีม
- ไปที่หน้า "สมาชิก" 
- คลิก "เพิ่มสมาชิกใหม่"
- กรอกข้อมูลรวมถึง Telegram ID

### 4. สร้างงานใหม่
- ไปที่หน้า "งาน"
- คลิก "สร้าง Task ใหม่"
- กรอกรายละเอียดและมอบหมายผู้รับผิดชอบ

### 5. ตั้งค่า Telegram Bot
- ไปที่หน้า "ตั้งค่า"
- เปิดใช้งาน Telegram Bot
- ใส่ Bot Token จาก @BotFather
- เลือกเหตุการณ์ที่ต้องการแจ้งเตือน

## 📁 โครงสร้างโปรเจค

```
nuxt-graphql-bff/
├── app/
│   ├── components/          # Vue Components
│   │   ├── TheHeader.vue   # Header พร้อม Navigation
│   │   ├── TaskCard.vue    # การ์ดแสดงงาน
│   │   ├── TaskModal.vue   # Modal สร้างงานใหม่
│   │   ├── TaskDetailModal.vue # Modal รายละเอียดงาน
│   │   ├── ProjectModal.vue # Modal จัดการโปรเจค
│   │   └── MemberModal.vue # Modal จัดการสมาชิก
│   ├── layouts/
│   │   └── default.vue     # Layout หลัก
│   ├── pages/
│   │   ├── index.vue       # Dashboard
│   │   ├── tasks.vue       # หน้าจัดการงาน (Kanban)
│   │   ├── projects.vue    # หน้าจัดการโปรเจค
│   │   ├── members.vue     # หน้าจัดการสมาชิก
│   │   └── settings.vue    # หน้าตั้งค่าระบบ
│   └── app.vue             # Root component
├── assets/
│   └── css/
│       └── main.css        # Custom styles
├── public/                 # Static files
├── nuxt.config.ts         # Nuxt configuration
├── package.json           # Dependencies
└── README.md              # เอกสารนี้
```

## 📝 TODO / ฟีเจอร์ในอนาคต

- [ ] Authentication และ Authorization
- [ ] การเชื่อมต่อฐานข้อมูลจริง
- [ ] API สำหรับ Telegram Bot
- [ ] การส่งออกข้อมูลเป็น Excel/PDF
- [ ] การแจ้งเตือนทางอีเมล
- [ ] Time tracking สำหรับงาน
- [ ] การบันทึกประวัติการเปลี่ยนแปลง
- [ ] Integration กับเครื่องมืออื่นๆ

**TaskFlow** - จัดการงานให้เป็นระบบ เพื่อทีมที่มีประสิทธิภาพ 🚀
