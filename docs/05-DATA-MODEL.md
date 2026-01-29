# Data Model (Logical)

## Core Entities
- Merchant
- Location
- Template
- Resource
- Service
- Booking
- BookingItem
- Hold
- Customer

## Key Constraints
- resource + time overlap = forbidden
- confirm ต้องอยู่ใน transaction
- capacity ห้ามเกิน
