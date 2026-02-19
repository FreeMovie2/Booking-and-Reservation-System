# Booking Templates (MVP)

## 1. Table Reservation
เหมาะกับ: ร้านอาหาร / คาเฟ่

Customer เลือก:
- วันที่
- เวลา
- จำนวนคน

Rules:
- 1 โต๊ะ ต่อ 1 booking ต่อช่วงเวลา
- ห้ามโต๊ะเดียวกันถูกจองซ้อน
- Hold เริ่มต้น 10 นาที
- ตั้งค่าเวลานั่งได้

---

## 2. Appointment Booking
เหมาะกับ: ร้านเสริมสวย / คลินิก / สปา

Customer เลือก:
- บริการ
- วันที่
- เวลา
- (optional) พนักงาน

Rules:
- บริการมี duration
- resource ห้ามชนเวลา
- รองรับ buffer ก่อน–หลัง

---

## 3. Queue Booking
เหมาะกับ: walk-in / ร้านอาหาร / คลินิก

Customer:
- กรอกชื่อ / เบอร์
- รับหมายเลขคิว 
- Estimated Time of Arrival

Rules:
- 1 เบอร์ = 1 คิว ต่อช่วงเวลา
- คิวหมดอายุอัตโนมัติ
- Admin เรียก / ข้าม / ยกเลิกคิวได้
