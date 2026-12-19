<div align="center">
  <img src="library/brand.svg" width="84" alt="Kabeer Library logo" />
  <h1>Kabeer Library</h1>
  <p><strong>Digital reading platform · MERN Stack · Premium access</strong></p>
  <p>Read. Explore. Learn.</p>
  <p><a href="https://kabeerlibrary.netlify.app/"><strong>Explore the live application</strong></a> · <a href="docs/SYSTEM-ARCHITECTURE.md">Architecture</a> · <a href="#product-gallery">Product gallery</a></p>
  <img src="https://img.shields.io/badge/React-Frontend-149eca?logo=react&logoColor=white" alt="React" />
  <img src="https://img.shields.io/badge/Node.js-Backend-339933?logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express-REST_API-333333?logo=express" alt="Express" />
  <img src="https://img.shields.io/badge/MongoDB-Database-47a248?logo=mongodb&logoColor=white" alt="MongoDB" />
</div>

## Overview

Kabeer Library is a full-stack digital library designed for structured online learning. Visitors can explore free books without an account, while registered readers can unlock premium content through a one-time purchase. The platform combines a responsive reading experience with content administration, authentication, payments and visitor analytics.

This is a public engineering showcase. Application source code is maintained privately.

## Product gallery

Actual screenshots from the project, retained from existing repository media. Some show earlier UI versions.

### Desktop catalogue and discovery

![Desktop catalogue with search and categories](library/books%20as.PNG)

![Book collection and navigation](library/books.PNG)

### Responsive mobile experience

<table>
<tr><td align="center"><strong>Mobile catalogue</strong></td><td align="center"><strong>Mobile navigation</strong></td></tr>
<tr><td><img src="library/phone%20new.PNG" width="320" alt="Mobile book catalogue"/></td><td><img src="library/phone%20sidebaar.PNG" width="320" alt="Mobile sidebar"/></td></tr>
</table>

<details>
<summary><strong>Authentication and welcome experience</strong></summary>

### Sign in

![Login screen](library/login.PNG)

### Welcome screen

![Library welcome screen](library/start%20animation.PNG)

</details>

## Core capabilities

| Audience | Features |
| --- | --- |
| Guest | Published catalogue, category filters, search and free online reading |
| Registered reader | Email OTP verification, sign in and password recovery |
| Premium reader | One-time premium purchase, eligible discount coupons and restricted book access |
| Administrator | Book, section, topic and content management; user access, coupons and visitor analytics |

The documented product model is lifetime premium access, previously listed at ₹199; current checkout pricing is determined by the application configuration. Books are read online rather than downloaded as PDFs.

## System architecture

```mermaid
flowchart LR
  U[Reader / Admin] --> F[React + Vite]
  F --> C[Public session cache]
  F --> A[Express REST API]
  A --> M[(MongoDB)]
  A --> P[Razorpay]
  A --> E[Nodemailer SMTP]
```

The application organizes reading material into books, sections, topics and content blocks. A combined reader endpoint assembles the complete published hierarchy, preserving topic navigation and full-book search.

## Performance engineering

| Optimization | Implementation |
| --- | --- |
| Reader API | Combined book, sections, topics and content response |
| Database access | Bulk queries instead of per-topic content requests |
| Catalogue | Up to 100 books per page; in-flight request coalescing |
| Repeat public reads | Session cache with 60-second expiry and bounded entries |
| Reader navigation | No additional content fetch for loaded topics |
| Diagnostics | Development-only request counts, status and latency |
| Branding | Dynamic page titles and lightweight route-specific SVG icons |

**Illustrative request reduction:** A book with five sections and 25 topics previously required 32 reader requests; the combined endpoint requires one, a theoretical 96.9% reduction. Valid cached public reads can require zero reader requests. These figures exclude authentication and analytics and are not measured production benchmarks.

Premium content is not persisted in the browser cache. Public cache freshness is bounded by expiry; immediate cross-device invalidation is not implemented.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | React, Vite, React Router, Axios, CSS |
| Backend | Node.js, Express, REST APIs |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcrypt, email OTP |
| Integrations | Razorpay, Nodemailer |
| Security controls | Helmet, CORS, rate limiting, server-side access checks |
| Deployment | Netlify frontend; separate backend and database |

## Engineering documentation

- [Project overview](docs/PROJECT-OVERVIEW.md)
- [System architecture](docs/SYSTEM-ARCHITECTURE.md)
- [Conceptual database design](docs/DATABASE-DESIGN.md)
- [API architecture](docs/API-ARCHITECTURE.md)
- [Performance optimization](docs/PERFORMANCE-OPTIMIZATION.md)
- [Security and privacy](docs/SECURITY.md)
- [User workflows](docs/USER-WORKFLOWS.md)

## Project status and limitations

The optimization and branding changes have been merged into the application source main branch. Production deployment and automated regression tests have not been independently verified. The gallery documents existing public UI screenshots; authenticated admin, reader and payment screenshots and video walkthroughs are not yet included.

## Developer

**Kabeerul Ali** · MERN Stack Developer

[GitHub](https://github.com/kabeerul-ali) · [Portfolio](https://my-portfolio-kabeer.netlify.app/) · [Live application](https://kabeerlibrary.netlify.app/)

---

This repository contains documentation and project media only. Private source, credentials, payment secrets and user records are intentionally excluded.
