# Non-functional Requirements

## Performance & Reliability
- รองรับ concurrent booking
- ป้องกัน race condition
- Response time < 1s
- ใช้ database transaction ทุก confirm

## Logging & Audit
- ทุก booking change ต้องมี log
- Hold create / expire ต้อง trace ได้
- Admin action ต้อง audit

## Retention (MVP)
- Booking logs ≥ 1 ปี
- Audit logs ≥ 1 ปี
