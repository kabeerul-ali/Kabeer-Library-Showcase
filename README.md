# 📚 Kabeer Library

> A MERN Stack-powered digital library where readers can explore free books and unlock lifetime premium reading access.

<p align="center">
  <a href="https://kabeerlibrary.netlify.app/"><strong>🌐 Visit Live Website</strong></a>
</p>

Kabeer Library is an online reading platform built with the MERN stack. Visitors can read free books without creating an account, while registered users can purchase premium access for a **one-time payment of ₹199** and read premium books for a lifetime.

This repository is a **public project showcase**. The original application source code is maintained separately in a private repository and is intentionally not included here.

## ✨ Highlights

- **Free online reading** — visitors can read available free books without signing in.
- **Premium reading** — premium content is available to logged-in users with premium access.
- **One-time lifetime plan** — premium access is priced at ₹199, with no recurring subscription.
- **Online-only reading** — books are read on the website; PDF downloading is not provided.
- **Email OTP verification** — Nodemailer is used to send OTPs for email verification.
- **Secure payment flow** — Razorpay is integrated for online premium payments.
- **User account management** — users can update their profile details and password.
- **Discount coupons** — administrators can create and manage discount coupons.
- **Admin control panel** — administrators manage books, access, coupons and platform content.
- **Analytics dashboard** — administrators can review visitor and user statistics, including total visitors, unique visitors, returning/previous visitors and premium users, with time-based reporting.

## 👥 User Experience

### Visitors and free readers

1. Open the live website.
2. Browse the library.
3. Open and read books marked as free.
4. No account is required for free reading.

### Premium readers

1. Register or log in to an account.
2. Complete email verification using the OTP sent by email.
3. Choose premium access.
4. Apply an eligible discount coupon, if available.
5. Complete the one-time payment through Razorpay.
6. Access premium books for a lifetime.
7. Read books online on the platform.

> Premium access is a lifetime entitlement after successful purchase; it is not a monthly or yearly recurring plan.

## 🛠️ Admin Capabilities

The administrator has broad control over the library platform, including:

- Add/upload books.
- Edit existing book information and content.
- Delete books.
- Organize books into free and premium access categories.
- Manage library content and premium access.
- Create and manage discount coupons.
- Manage users and platform-level settings.
- View platform analytics and visitor statistics.

### Analytics and reporting

The admin dashboard provides platform-level insights such as:

- Total visitors.
- Unique visitors.
- Returning / previous visitors.
- Premium user count.
- Daily, weekly, monthly and overall statistics.

## ⚙️ Technology Stack

| Layer / Purpose | Technology |
| --- | --- |
| Frontend | React.js |
| Backend | Node.js |
| API framework | Express.js |
| Database | MongoDB |
| Payment integration | Razorpay |
| Email OTP delivery | Nodemailer |

## 🔐 Authentication, Payments & Access

- Free books can be read without login.
- Login is required for premium access.
- Email OTP verification is used as part of account verification.
- Razorpay handles online premium payments.
- Premium plan: **₹199 one-time payment for lifetime access**.
- Premium books are available for online reading only; PDF download is not offered.

## 🖼️ Media & Screenshots

Project screenshots, walkthrough images, GIFs and demo videos will be added to the `library/` folder.

Suggested media structure:

```text
library/
├── screenshots/
├── demo-videos/
└── walkthroughs/
```

The folders above are suggestions; add media whenever it is ready. You can reference images in this README using relative paths, for example:

```md
![Library home page](library/screenshots/home-page.png)
```

## 🌐 Live Demo

**[Open Kabeer Library](https://kabeerlibrary.netlify.app/)**

## 📌 About This Repository

This repository exists to document and showcase the Kabeer Library project publicly. It contains project information and media only—not the private application's source code, environment variables, API keys, payment secrets, user data or deployment credentials.

The live application and its private source repository are maintained separately.

---

<p align="center">
  <strong>Kabeer Library</strong><br />
  Read. Explore. Learn.
</p>
