# QRCode Gen. — QR Code Generator (PWA)

QR Code Generator ที่รองรับ **ภาษาไทย อังกฤษ อิโมจิ และเว้นวรรค** ได้อย่างสมบูรณ์
ติดตั้งเป็นแอปในเครื่องได้ (PWA) และใช้งาน **offline** ได้

## ✨ จุดเด่น

- รองรับภาษาไทย + เว้นวรรค (ใช้ UTF-8 + Byte mode)
- ติดตั้งเป็นแอปได้ทั้งบน desktop และมือถือ
- ใช้งาน offline ได้หลังเปิดครั้งแรก
- ดาวน์โหลด QR เป็น PNG ได้

---

## 🚀 วิธี Deploy ขึ้น GitHub Pages

### ขั้นที่ 1: สร้าง Repository
1. ไปที่ [github.com](https://github.com) แล้ว login
2. กด **New repository** (ปุ่มสีเขียวมุมขวาบน)
3. ตั้งชื่อ repo เช่น `qrcode-gen`
4. เลือก **Public**
5. กด **Create repository**

### ขั้นที่ 2: อัปโหลดไฟล์
วิธีง่ายที่สุด (ไม่ต้องใช้ command line):
1. ในหน้า repo กด **uploading an existing file**
2. ลากไฟล์ทั้งหมดในโฟลเดอร์นี้เข้าไป:
   - `index.html`
   - `manifest.json`
   - `service-worker.js`
   - `icon-192.png`
   - `icon-512.png`
   - `apple-touch-icon.png`
3. กด **Commit changes**

หรือถ้าใช้ git ในเครื่อง:
```bash
git init
git add .
git commit -m "Add QRCode Gen PWA"
git branch -M main
git remote add origin https://github.com/USERNAME/qrcode-gen.git
git push -u origin main
```
> เปลี่ยน `USERNAME` เป็นชื่อ GitHub ของคุณ

### ขั้นที่ 3: เปิด GitHub Pages
1. ในหน้า repo ไปที่ **Settings**
2. เมนูซ้ายเลือก **Pages**
3. ที่หัวข้อ **Source** เลือก **Deploy from a branch**
4. เลือก branch เป็น **main** และ folder เป็น **/ (root)**
5. กด **Save**
6. รอสักครู่ (1-2 นาที) จะได้ URL เช่น:
   ```
   https://USERNAME.github.io/qrcode-gen/
   ```

### ขั้นที่ 4: ทดสอบติดตั้งเป็นแอป
1. เปิด URL ด้านบนใน **Chrome** หรือ **Edge**
2. จะเห็นปุ่ม **"⬇️ ติดตั้งเป็นแอปในเครื่อง"** หรือ
3. บน desktop: มีไอคอนติดตั้ง ⊕ ในแถบ address bar
4. บนมือถือ: เมนู → **Add to Home Screen**

---

## ⚠️ ข้อควรรู้

- **PWA ต้องรันบน HTTPS** เท่านั้น — GitHub Pages ให้ HTTPS อยู่แล้ว จึงใช้ได้เลย
- เปิดไฟล์ `index.html` แบบดับเบิลคลิก (file://) **ปุ่มติดตั้งจะไม่ขึ้น** เพราะ Service Worker ต้องการ https หรือ localhost
- ถ้าจะทดสอบในเครื่องก่อน deploy ให้รัน local server:
  ```bash
  # Python
  python3 -m http.server 8000
  # แล้วเปิด http://localhost:8000
  ```

---

## 🔧 การแก้ไข/อัปเดต

ถ้าแก้ไฟล์แล้วอยากให้ผู้ใช้เห็นเวอร์ชันใหม่ (ไม่ติด cache เก่า):
เปิด `service-worker.js` แล้วเปลี่ยนเลขเวอร์ชัน:
```javascript
const CACHE_NAME = 'qrcode-gen-v1';  // เปลี่ยนเป็น v2, v3, ...
```

---

## 📁 โครงสร้างไฟล์

| ไฟล์ | หน้าที่ |
|------|--------|
| `index.html` | หน้าแอปหลัก + logic สร้าง QR |
| `manifest.json` | ข้อมูลแอป (ชื่อ ไอคอน สี) สำหรับการติดตั้ง |
| `service-worker.js` | จัดการ cache ให้ใช้งาน offline |
| `icon-*.png` | ไอคอนแอป |

---

## 🔑 หัวใจของการรองรับภาษาไทย

โค้ดส่วนสำคัญที่ทำให้ภาษาไทย + เว้นวรรคไม่พัง:

```javascript
// 1. แปลงข้อความเป็น UTF-8 bytes
const utf8Bytes = new TextEncoder().encode(text);

// 2. บังคับ Byte mode (ห้าม auto-detect)
qr.addData(byteString, 'Byte');
```

QR library ทั่วไปมักพยายาม auto-detect mode ทำให้เจอเว้นวรรค (Alphanumeric)
ปนกับภาษาไทย (Byte) แล้วเกิดปัญหา การบังคับ Byte mode + UTF-8 แก้ปัญหานี้ได้
