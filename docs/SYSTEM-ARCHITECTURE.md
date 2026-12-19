# System architecture

```mermaid
flowchart LR
 U[Reader or administrator] --> F[React / Vite]
 F --> C[Public session cache]
 F --> A[Express REST API]
 A --> M[(MongoDB / Mongoose)]
 A --> R[Razorpay]
 A --> E[Nodemailer SMTP]
```

The frontend uses Axios and React Router. Express routes separate authentication, content, payment, coupons and analytics. The combined reader endpoint assembles published sections and topics with their content blocks.
