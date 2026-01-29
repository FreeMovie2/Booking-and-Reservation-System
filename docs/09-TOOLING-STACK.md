# Tooling & Technology Stack

เอกสารนี้สรุปเครื่องมือทั้งหมดที่ใช้ในระบบ
Universal Booking & Reservation System (MVP)

---

## 1. Core Backend

- **NestJS**
  - REST API
  - Booking Engine
  - Admin API

- **TypeScript**
  - ภาษาเดียวทั้งระบบ

- **Prisma**
  - ORM
  - Database migrations
  - Transaction handling

- **Swagger / OpenAPI**
  - API documentation
  - ใช้ทดสอบร่วมกับ frontend

---

## 2. Database

- **PostgreSQL**
  - ฐานข้อมูลหลัก
  - เก็บ booking / hold / resource
  - ใช้ constraint กัน double booking

---

## 3. Cache / Queue / Lock

- **Redis**
  - Cache availability
  - Backend ของ queue
  - ใช้เป็น distributed lock ได้

- **BullMQ**
  - Background jobs
  - Expire hold อัตโนมัติ
  - Notification / cleanup jobs

---

## 4. Background Processing

- **NestJS Worker**
  - Process แยกจาก API
  - ทำงานจาก BullMQ
  - ไม่ block request หลัก

---

## 5. Container & Runtime

- **Docker**
- **Docker Compose**

Services:
- api
- worker
- postgres
- redis

---

## 6. Frontend

- **Next.js**
  - Admin panel
  - Customer booking UI

---

## 7. Authentication & Security

- JWT-based authentication
- Role-based access control (RBAC)
- Rate limiting
- Idempotency key (confirm booking)

---

## 8. Observability

- Structured logging
- Error tracking (เช่น Sentry)
- Health check endpoint

---

## 9. Testing

- Jest (unit test)
- Supertest (API integration test)
- Concurrency test (booking collision)

---

## 10. Deployment Strategy (MVP)

- Docker-first
- Deploy ด้วย Docker Compose
- Cloud provider เลือกภายหลังได้ (AWS / GCP / ฯลฯ)

---

## 11. Minimum Required Stack (MVP Core)

ระบบจะใช้งานได้จริงเมื่อมี:
- NestJS
- Prisma
- PostgreSQL
- Redis
- BullMQ
- Docker
