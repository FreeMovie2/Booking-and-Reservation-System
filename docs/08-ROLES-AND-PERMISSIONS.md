# Roles & Permissions

## Roles
- System Admin
- Merchant Owner
- Merchant Staff
- Customer

## Permission Summary

| Action | Admin | Owner | Staff | Customer |
|------|-------|-------|-------|----------|
| Configure template | ✓ | ✓ | ✗ | ✗ |
| Manage resources | ✓ | ✓ | ✗ | ✗ |
| View bookings | ✓ | ✓ | ✓ | ✓ (own) |
| Modify booking | ✓ | ✓ | ✓ | ✗ |
| Cancel booking | ✓ | ✓ | ✓ | ✓ (own) |
| Manage queue | ✓ | ✓ | ✓ | ✗ |

## Rules
- Merchant เห็นเฉพาะข้อมูลของตน
- Customer แก้ booking หลัง confirm ไม่ได้ (ยกเว้น cancel)
