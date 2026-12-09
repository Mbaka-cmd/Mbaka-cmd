<p align="center">
  <img src="assets/profile-banner.svg" alt="Mercy K. Mbaka, Founder and Software Engineer at Adalyn Technologies. Software Built Around Your Business." width="100%">
</p>

<div align="center">

**Mercy Kathomi Mbaka**
Kenyan Software Engineer | Technology Founder | Emerging Voice in African Digital Transformation

Founder of [Adalyn Technologies](https://adalyntechnologies.co.ke/)

**Building Practical Digital Infrastructure for Africa.**

</div>

## ENGINEERING ACTIVITY

Most of my work is in private repositories. Contribution counts include private activity; repository names and code stay private.

<p align="center">
  <img src="https://ghchart.rshah.org/Mbaka-cmd" alt="Public contribution heatmap" width="100%">
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=Mbaka-cmd&background=141414&hide_border=true&ring=C9A24B&fire=C9A24B&currStreakNum=EDE6D3&sideNums=EDE6D3&currStreakLabel=C9A24B&sideLabels=EDE6D3&dates=8A8A8A" alt="Public contribution streak">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Mbaka-cmd/Mbaka-cmd/output/profile-stats.svg" alt="Public repositories, followers and contributions" width="100%">
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Mbaka-cmd/Mbaka-cmd/output/github-snake-dark.svg">
    <img alt="Contribution graph animation" src="https://raw.githubusercontent.com/Mbaka-cmd/Mbaka-cmd/output/github-snake.svg" width="100%">
  </picture>
</p>

## ABOUT

I am a software engineer and the founder of Adalyn Technologies. I build practical digital systems that solve real business and operational problems.

My focus is backend engineering and database architecture: the foundations that decide whether software is reliable, secure and maintainable. I build for actual deployment and real users, with attention to the realities of local payments, infrastructure and connectivity. I value clear thinking, disciplined engineering and software that does exactly what it promises.

## WHAT I ENGINEER

Engineering capabilities across the systems that African businesses and schools depend on. These are capabilities, not public products.

- **Business management systems:** POS, inventory, procurement, sales, customers, reporting, ERP
- **School management systems:** students, fees, attendance, examinations, staff, parent and student portals
- **E-commerce and business websites:** catalogues, orders, online payments, customer portals
- **Portfolio and corporate websites:** responsive sites and landing pages
- **Fintech and API integrations:** M-Pesa STK Push, payment verification, REST APIs, JWT, webhooks, SMS
- **Hardware and software integration:** RFID, sensors, GPS, microcontrollers, IoT workflows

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

## BUILDING FOR AFRICA

Practical digital infrastructure means locally engineered software that fits how African businesses, schools and institutions actually operate, within real constraints of cost, connectivity and hardware. My interests, and where they meet my engineering:

- **Locally engineered solutions:** ERP, POS and school systems built around real workflows.
- **Fintech and financial inclusion:** M-Pesa integrations, payment verification and reconciliation.
- **Practical AI in resource-constrained environments:** efficient tools for modest hardware and connectivity.
- **Women building technology companies.**
- **Public-interest technology and civic innovation.**
- **Agritech and enterprise digital transformation.**

Each starts from the same question: what does this business, school or institution need in order to run well? I am an emerging voice and welcome conversations, panels, research and collaboration on these themes.

## BEYOND THE CODE

I am a mother, software engineer and technology founder. My journey is driven by the ambition to build meaningful technology, solve real-world challenges and create lasting impact.

I believe in discipline, continuous learning and building things that matter.

---

<div align="center">

**Software Built Around Your Business.**

[Website](https://adalyntechnologies.co.ke/) &middot; [LinkedIn](https://www.linkedin.com/in/mercy-mbaka-4b4036354/) &middot; [GitHub](https://github.com/Mbaka-cmd)

</div>
