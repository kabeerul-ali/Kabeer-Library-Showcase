# API architecture

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /api/books | Published catalogue, paginated |
| GET | /api/books/:bookId/reader | Combined book, sections, topics and blocks |
| GET | /api/auth/me | Current user |
| POST | /api/auth/login | Sign in |
| POST | /api/coupons/validate | Validate coupon |
| POST | /api/payment/get-premium | Create premium order |
| POST | /api/payment/verify | Verify payment |
| GET | /api/admin/dashboard | Admin statistics |
| GET | /api/analytics/visitors | Admin visitor reports |

Authentication and authorization remain server-side. Older content endpoints remain available. No credentials or private payloads are included here.
