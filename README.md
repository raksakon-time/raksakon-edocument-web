# RSdoc — ระบบสารบรรณอิเล็กทรอนิกส์ (E-Document) รพ.รักษ์สกล

ลงทะเบียนหนังสือรับ-ส่ง ออกเลขอัตโนมัติ (`RS-ID-2569/…`, `RS-OD-2569/…`) พิมพ์ตราปั๊มและทะเบียนคุม พร้อมสถิติรายเดือน/รายปี

หน้าเว็บนี้โฮสต์บน GitHub Pages และเรียกข้อมูลจาก Google Apps Script (Web app `/exec`)
ถ้าเปิดผ่านลิงก์ Apps Script โดยตรงก็ใช้งานได้เหมือนกัน

## ไฟล์
| ไฟล์ | หน้าที่ |
|---|---|
| `index.html` | หน้าเว็บทั้งหมด (ใช้ไฟล์เดียวกันเป็น `Index.html` ใน Apps Script ได้) |
| `manifest.webmanifest`, `sw.js`, `icon-*.png` | ติดตั้งเป็นแอปบนมือถือ |

โค้ดฝั่งเซิร์ฟเวอร์ (`Code.gs`) อยู่ในโปรเจกต์ Apps Script เท่านั้น ไม่ได้เก็บใน repo นี้

## ตั้งค่า
1. ใน Apps Script: Deploy → Manage deployments → แก้ไข → Version: New version
   ตั้ง **Execute as: Me** และ **Who has access: Anyone**
2. ลิงก์ Web app (`/exec`) ตั้งไว้ใน `index.html` ที่บรรทัด `const API_URL=` ถ้าสร้าง deployment ใหม่ (ลิงก์เปลี่ยน) ต้องแก้บรรทัดนี้ด้วย
