# Booking Flow & Edge Cases

## Booking Lifecycle
States:
- DRAFT (Hold)
- CONFIRMED
- CANCELLED
- EXPIRED

Flow:
Availability Check
→ Create Hold
→ Confirm Booking
→ Booking Confirmed

---

## Hold Rules
- Hold ต้อง atomic
- Hold ซ้อนกันไม่ได้
- มี expires_at
- หมดอายุแล้วปล่อย resource อัตโนมัติ

---

## Edge Cases

### Concurrent Booking
- อนุญาตได้เพียง 1 hold
- ฝั่งอื่นต้องถูก reject

### Hold Expired but Confirmed
- Reject การ confirm
- แจ้งว่า hold หมดอายุ

### Page Refresh / Network Drop
- Hold ยังมีผลจนหมดอายุ
- Client ตรวจสอบ hold status ได้

### Admin Deletes Active Resource
- ไม่อนุญาต
- ต้อง cancel booking ก่อน

### Double Submit
- Confirm ต้อง idempotent
- ห้ามสร้าง booking ซ้ำ
