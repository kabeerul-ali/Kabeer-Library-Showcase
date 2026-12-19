# Conceptual database design

```mermaid
erDiagram
 BOOK ||--o{ SECTION : contains
 SECTION ||--o{ TOPIC : contains
 TOPIC ||--o{ CONTENT : contains
 USER ||--o{ PAYMENT : makes
```

Books carry publication and access flags. Sections and topics are ordered and published independently. Content blocks belong to topics. User premium entitlement controls restricted reading. Payments and coupons support premium purchase workflows. This is a conceptual model, not a complete schema export.
