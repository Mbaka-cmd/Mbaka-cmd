<div align="center">

<img src="assets/profile-banner.svg" alt="MBaka-cmd | Software Engineer, Backend and Systems Architecture" width="100%">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&duration=3200&pause=1200&color=C9A24B&background=141414&center=true&vCenter=true&width=720&height=60&lines=Software+Engineer;Backend+%26+Systems+Architecture;Designing+Database-Driven+Applications;Engineering+Business+Management+Systems;Building+Scalable+Digital+Products;Founder+%40+Adalyn+Technologies" alt="Software Engineer, Backend and Systems Architecture, Founder at Adalyn Technologies">

</div>

**Software Engineer | Backend & Systems Architecture**
Building business systems, ERP, POS, school management platforms, APIs and digital products.
Founder @ Adalyn Technologies.

```text
┌────────────────────────────────────────────┐
│  MBaka-cmd                                 │
│  ────────────────────────────────────────  │
│  [01] software engineering                 │
│  [02] backend architecture                 │
│  [03] database systems                     │
│  [04] business automation                  │
│                                            │
│  DESIGN → ENGINEER → DEPLOY                │
└────────────────────────────────────────────┘
```

---

## ABOUT

I am a software engineer focused on designing and building practical digital systems that solve real operational problems.

My engineering interests span backend development, database architecture, enterprise applications, business automation, payment integrations, web applications and hardware-software integration.

I care about reliability, security, maintainability, scalable architecture, database integrity, API design, deployment and real-world usability.

**Website:** [adalyntechnologies.co.ke](https://adalyntechnologies.co.ke/)

---

## WHAT I ENGINEER

These are engineering capabilities, not a list of public products.

| Domain | Scope |
| :-- | :-- |
| **Business Management Systems** | POS, inventory, procurement and suppliers, sales, customers, reporting, ERP |
| **School Management Systems** | Students, fees, attendance, examinations, staff, parent and student portals, academic reporting |
| **E-commerce and Business Websites** | Catalogues, shopping flows, orders, payments, customer portals |
| **Portfolio and Corporate Websites** | Portfolios, company sites, landing pages, responsive interfaces |
| **Fintech and API Integrations** | M-Pesa STK Push, payment verification, REST APIs, JWT, webhooks, SMS |
| **Hardware and Software Integration** | RFID, sensors, GPS modules, microcontrollers, IoT workflows |

---

## TECHNOLOGY

Grouped by how I actually use each tool.

| Level | Technologies |
| :-- | :-- |
| **Practical experience** | Python, Django, Django REST Framework, PostgreSQL, HTML5, CSS3, JavaScript, REST APIs, M-Pesa Daraja, Africa's Talking, Git, GitHub |
| **Familiarity and working knowledge** | Flask, SQLAlchemy, SQLite, JWT, Linux, Nginx, Gunicorn, GitHub Actions |
| **Currently exploring** | React, IoT and embedded systems, AI integration |

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,django,postgres,js,html,css,git,github&theme=dark" alt="Practical experience: Python, Django, PostgreSQL, JavaScript, HTML, CSS, Git, GitHub">
</p>

---

## ARCHITECTURE NOTES

Generic, educational diagrams. They do not represent any specific system.

### Client-server architecture

```mermaid
flowchart LR
    A["Browser / Client"] --> B["Frontend (HTML, CSS, JavaScript)"]
    B -->|"HTTPS request"| C["Backend API"]
    C -->|"Query"| D[("Database")]
    D -->|"Result"| C
    C -->|"JSON response"| B
```

The browser renders the interface and sends requests to a backend API. The API owns the rules and is the only component that talks to the database.

### Backend request lifecycle

```mermaid
flowchart TD
    A["HTTP request"] --> B["URL routing"]
    B --> C["Authentication"]
    C --> D["Validation"]
    D --> E["Business logic"]
    E --> F[("Database")]
    F --> G["Response"]
```

Each request is routed, authenticated, validated and only then processed. Rejecting bad input early keeps business logic simple and the database consistent.

### Database-driven business systems

```mermaid
flowchart LR
    U["Users"] --> S["Application services"]
    S --> E["Business entities: customers, orders, invoices"]
    E --> R[("Relational database")]
```

Users act through application services, which enforce business rules on entities. The relational database keeps those entities consistent through keys, constraints and transactions.

### Payment integration workflow

```mermaid
sequenceDiagram
    participant C as Customer
    participant A as Application
    participant P as Payment provider
    C->>A: Initiate payment
    A->>P: Payment request
    P-->>C: Payment prompt
    P->>A: Callback or webhook
    A->>A: Verify callback
    A->>A: Update transaction once
    A-->>C: Notification by SMS or email
```

The payment result arrives asynchronously as a callback. The application verifies it and updates the transaction exactly once, so a repeated callback cannot double-credit an account.

### Deployment architecture

```mermaid
flowchart LR
    D["Domain"] --> N["Nginx: reverse proxy and HTTPS"]
    N --> G["Gunicorn: application server"]
    G --> A["Django application"]
    A --> P[("PostgreSQL")]
```

Nginx terminates HTTPS and forwards requests to Gunicorn, which runs the Django application against PostgreSQL.

---

## ENGINEERING CAPABILITIES

Representative problem and solution descriptions. They are not case studies and do not claim deployed products. No private project names, clients or source code are shown here.

**Business Management Systems**

| | |
| :-- | :-- |
| **Problem** | Disconnected operational processes, fragmented inventory and limited business visibility. |
| **General solution** | Integrated software systems that centralize business operations and reporting. |
| **Engineering** | Backend development, relational databases, business logic, APIs and reporting. |
| **Technologies** | Python, Django, PostgreSQL, JavaScript. |

**School Management Systems**

| | |
| :-- | :-- |
| **Problem** | Student, fee, attendance and results records scattered across paper and spreadsheets, with slow reporting to administrators and parents. |
| **General solution** | One system of record for student administration, fees, attendance, examinations, staff and portals. |
| **Engineering** | Relational data modelling, role-based access control, academic reporting, SMS notifications. |
| **Technologies** | Python, Django, PostgreSQL, Africa's Talking, M-Pesa. |

**E-commerce and Business Websites**

| | |
| :-- | :-- |
| **Problem** | Businesses that cannot sell or collect payment online, or whose catalogue and orders live in separate tools. |
| **General solution** | Catalogues, shopping flows and order management connected to payment collection. |
| **Engineering** | Backend development, order and payment workflows, responsive interfaces. |
| **Technologies** | Python, Django, PostgreSQL, HTML5, CSS3, JavaScript, M-Pesa. |

**Portfolio and Corporate Websites**

| | |
| :-- | :-- |
| **Problem** | A weak or inconsistent digital presence that does not communicate credibility. |
| **General solution** | Fast, responsive company sites, portfolios and landing pages that present a business clearly. |
| **Engineering** | Responsive front-end development, content structure, deployment. |
| **Technologies** | HTML5, CSS3, JavaScript, Python, Django. |

**Fintech and API Integrations**

| | |
| :-- | :-- |
| **Problem** | Manual payment confirmation, unreliable callbacks and no automatic link between a payment and the record it settles. |
| **General solution** | Application-initiated payments confirmed by verified callbacks and reflected in transaction records and notifications. |
| **Engineering** | REST API design, JWT authentication, webhook handling, idempotent transaction updates, SMS. |
| **Technologies** | Python, Django REST Framework, M-Pesa STK Push, Africa's Talking, PostgreSQL. |

**Hardware and Software Integration** (currently exploring)

| | |
| :-- | :-- |
| **Problem** | Physical events, such as a card tap, a sensor reading or a location update, that never reach the business system. |
| **General solution** | Devices that report to a backend, so physical events become data inside an application workflow. |
| **Engineering** | Device-to-server communication, data ingestion APIs, device identity. |
| **Technologies** | RFID, sensors, GPS modules, microcontrollers, Python. |

More at [adalyntechnologies.co.ke](https://adalyntechnologies.co.ke/).

---

## HOW I THINK ABOUT SOFTWARE

1. Software should solve operational problems.
2. Database design is foundational to application reliability.
3. Security must be considered from the beginning.
4. Business logic should be maintainable and testable.
5. APIs should be predictable and well structured.
6. Systems must be designed with deployment and growth in mind.
7. Good engineering considers the people using the software.

```text
PROBLEM
   ↓
REQUIREMENTS
   ↓
ARCHITECTURE
   ↓
DATABASE DESIGN
   ↓
IMPLEMENTATION
   ↓
TESTING
   ↓
DEPLOYMENT
   ↓
CONTINUOUS IMPROVEMENT
```

---

## PUBLIC GITHUB ACTIVITY

Figures come from public data only. Most of my development work lives in private repositories, so these cards reflect public activity.

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=Mbaka-cmd&show_icons=true&hide_border=true&bg_color=141414&title_color=C9A24B&icon_color=C9A24B&text_color=EDE6D3" alt="GitHub public statistics">
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Mbaka-cmd&layout=compact&langs_count=6&hide_border=true&bg_color=141414&title_color=C9A24B&text_color=EDE6D3" alt="Most used languages in public repositories">
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=Mbaka-cmd&background=141414&hide_border=true&ring=C9A24B&fire=C9A24B&currStreakNum=EDE6D3&sideNums=EDE6D3&currStreakLabel=C9A24B&sideLabels=EDE6D3&dates=8A8A8A" alt="Public contribution streak">
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Mbaka-cmd/Mbaka-cmd/output/github-snake-dark.svg">
    <img alt="Public contribution graph animation" src="https://raw.githubusercontent.com/Mbaka-cmd/Mbaka-cmd/output/github-snake.svg">
  </picture>
</p>

---

<div align="center">

**BUILDING SYSTEMS THAT SOLVE REAL PROBLEMS.**

DESIGN → ENGINEER → DEPLOY

MBaka-cmd | Software Engineer | Founder, Adalyn Technologies

[Website](https://adalyntechnologies.co.ke/) · [LinkedIn](https://www.linkedin.com/in/mercy-mbaka-4b4036354/) · [GitHub](https://github.com/Mbaka-cmd)

</div>
