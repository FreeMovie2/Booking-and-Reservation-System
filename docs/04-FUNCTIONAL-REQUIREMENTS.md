# Functional Requirements

## Availability
- แสดง slot ทั้งหมดในช่วงเวลาที่เปิดให้จอง
- slot ที่จองได้จริงต้องสามารถกดเลือกได้
- slot ที่ resource เต็มหรือชน ต้องแสดงเป็นไม่ว่าง (disabled) และไม่สามารถกดจองได้

## Hold System
- การสร้าง hold ต้องเป็น atomic
- hold ต้องกันไม่ให้เกิดการจองซ้อนของ resource เดียวกัน
- hold ที่หมดอายุต้องถูกปล่อยและจัดการโดยระบบอัตโนมัติ

## Booking Management
- ลูกค้ายกเลิกได้ตาม policy
- Admin เปลี่ยนสถานะ booking ได้
- Log ทุก action

## Admin Panel
- Dashboard (today summary: bookings by status, upcoming)
- Manage operating hours (open/close, holidays, exceptions)
- Manage resources (create/edit, enable/disable)
- Booking list (view/manage) + filters + export (CSV)
