<div align="center">

# Divine Ositadinma

### Backend Software Engineer · Go · Rust

**I design and build secure, well-tested backend systems: APIs, authentication, data layers and distributed services.**

<p>
  <a href="https://www.linkedin.com/in/divine-ositadinma-69644539b"><img src="https://img.shields.io/badge/LinkedIn-Divine%20Ositadinma-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <img src="https://img.shields.io/badge/Open%20to-Backend%20Engineering%20Roles-2ea44f?style=for-the-badge" alt="Open to backend engineering roles" />
  <img src="https://img.shields.io/badge/Location-Lagos%2C%20Nigeria%20·%20Remote-555555?style=for-the-badge" alt="Lagos, Nigeria, remote" />
</p>

</div>

---

## Summary

Backend engineer focused on **Go** and **Rust**. I build services the way they're built in production: layered architecture, hardened authentication, versioned database migrations, automated tests and containerized deployments. My work ranges from a full-stack URL-shortening platform and an event-ticketing web app to gRPC microservices and a self-hosted networking tool.

**What I bring to a team**

- **Security by default.** Argon2 and bcrypt password hashing, JWT access and refresh tokens, atomic refresh-token rotation, and input validation that blocks open-redirect and credential-smuggling attacks.
- **Maintainable architecture.** Domain-driven layering, Rust workspaces split by responsibility, and Go microservices behind an API gateway.
- **Production discipline.** Integration and unit tests, reversible SQL migrations, indexed queries, Docker Compose environments and CI/CD with GitHub Actions.
- **End-to-end ownership.** From database schema and API design to a tested React/TypeScript client and deployment.

---

## Featured work
### [Paysplit](https://github.com/pay-split-inc/paysplit-api) — A Fintech Salary Distributor Platform
`Rust` `Axum` `Tokio` `SQLx` `PostgreSQL` `Docker` `River` `Redis` `Dojah` `Flutterwave` · Client: [`React` `TypeScript`](https://github.com/pay-split-inc/paysplit-web)

A full-stack fintech service that gives a salaried person a salary account. When their pay lands, their own rules share it out at once: into wallets for their goals, and to the people they support.

- JWT authentication with refresh-token rotation; passwords hashed with Argon2
- Background jobs with River; ACID transaction and ledger with Postgres; Database access with SQLx
- Caching, rate limits, lockout, OTP codes with Redis;
- Virtual Accounts and transfers with Flutterwave; KYC verification for BVN and NIN lookups,selfie liveness, face match against ID record with Dojah
- Email service with Brevo
- Web and HTTP services with Axum
- Frontend in domain, application, infrastructure and presentation layers, with tests in every layer and automated GitHub Actions deployment

### [HashRoute](https://github.com/dositadi/HashRoute) — URL-shortening platform
`Rust` `Axum` `Tokio` `SQLx` `PostgreSQL` `Docker` · Client: [`React` `TypeScript`](https://github.com/dositadi/HashRoute-Frontend)

A full-stack service for creating, managing and resolving short links.

- JWT authentication with refresh-token rotation; passwords hashed with Argon2
- Collision-resistant short codes from a 62-character alphabet, with retries that lengthen the code automatically
- URL validation that rejects `javascript:`, `data:`, `file:` and embedded-credential URLs, and normalizes links before storing them
- A single response envelope across all endpoints, reversible migrations, query indexes and integration tests
- Frontend in domain, application, infrastructure and presentation layers, with tests in every layer and automated GitHub Actions deployment

### [Crescendo](https://github.com/dositadi/crescendo) — Event discovery and ticketing
`Go` `chi` `pgx` `PostgreSQL` `HTMX` `Supabase` `Docker`

A web application where fans discover artist events, view them on a map, follow artists and buy tickets.

- Account lifecycle with JWT sessions and bcrypt: sign-up, login, logout and account deletion
- Geocoded event locations on interactive maps (OpenCage and Leaflet), plus search, filtering and sorting
- 189 commits, versioned migrations, middleware and handler tests, and a containerized setup

### [Cheffery](https://github.com/dositadi/cheffery) — AI recipe generation with microservices
`Go` `gRPC` `PostgreSQL` `Redis` `JWT` `Docker`

Generates complete recipes from the ingredients a user has on hand.

- Independent auth, AI-generation and recipe-storage services behind an API gateway
- gRPC between services, with Redis and PostgreSQL as the data layer

### [Refresh-token rotation with Redis](https://github.com/dositadi/handling-sessions-with-redis-and-golang) — Session security
`Go` `Redis` `Lua`

A reference implementation that guarantees **each session has exactly one valid refresh token at any moment**. Rotation runs atomically in Redis Lua scripts, so a replayed or stolen token can't fork a session. Covered by unit tests.

---

## Currently shipping

- **[Burrow](https://github.com/dositadi/burrow):** a self-hosted tunnel in Rust that exposes a local API to teammates without a third-party tunnel service
- **[Chain Craft](https://github.com/dositadi/chain-craft):** a blockchain engine in Go, built from first principles, starting with key pairs and account addresses
- **ML in production:** a [deep-learning image classifier](https://github.com/dositadi/bear-classifier), trained and packaged for deployment with an upload-and-predict interface

<details>
<summary><b>Other projects</b></summary>
<br/>

| Project | Description | Stack |
| :--- | :--- | :--- |
| [librer-a](https://github.com/dositadi/librer-a) | Bookstore REST API | Rust, Docker |
| [grep-lite](https://github.com/dositadi/grep-lite) | Pattern-search command-line tool | Rust |
| [groupie-tracker](https://github.com/dositadi/groupie-tracker) | Web app built on a third-party artists API | Go, Docker |
| [data-structures-and-algorithm](https://github.com/dositadi/data-structures-and-algorithm) | Linked lists, queues, heaps and more, built from scratch | Go |
| [dlbc-hymn-app](https://github.com/dositadi/dlbc-hymn-app) | Hymn book mobile application | Flutter, Dart |
| [qr_attendance_app](https://github.com/dositadi/qr_attendance_app) | QR-code attendance system | Flutter, Dart |

</details>

---

## Technical skills

| Area | Technologies |
| :--- | :--- |
| **Languages** | <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" /> <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust" /> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" /> <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" /> <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white" alt="SQL" /> <img src="https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white" alt="Dart" /> |
| **Backend** | <img src="https://img.shields.io/badge/Axum-000000?style=flat-square&logo=rust&logoColor=white" alt="Axum" /> <img src="https://img.shields.io/badge/Tokio-000000?style=flat-square&logo=rust&logoColor=white" alt="Tokio" /> <img src="https://img.shields.io/badge/chi-00ADD8?style=flat-square&logo=go&logoColor=white" alt="chi" /> <img src="https://img.shields.io/badge/gRPC-244C5A?style=flat-square&logo=google&logoColor=white" alt="gRPC" /> <img src="https://img.shields.io/badge/REST%20APIs-555555?style=flat-square" alt="REST APIs" /> <img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT" /> |
| **Data** | <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" /> <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis" /> <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase" /> |
| **DevOps** | <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" /> <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" /> <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" /> <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" /> |
| **Frontend and mobile** | <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" /> <img src="https://img.shields.io/badge/HTMX-3366CC?style=flat-square&logo=htmx&logoColor=white" alt="HTMX" /> <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter" /> |

---

## GitHub at a glance

<div align="center">
  <img height="165" src="https://streak-stats.demolab.com?user=dositadi&hide_border=true&theme=transparent" alt="GitHub contributions and streak" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=dositadi&layout=compact&langs_count=6&hide=jupyter%20notebook,html,css,cmake,c%2B%2B,c,swift,kotlin,objective-c&hide_border=true&theme=transparent" alt="Most used languages" />
</div>

---

<div align="center">

### Let's talk

I'm open to **backend engineering roles**, remote or in Lagos, and to collaborating on open-source infrastructure projects.

<a href="https://www.linkedin.com/in/divine-ositadinma-69644539b"><img src="https://img.shields.io/badge/Connect%20on%20LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Connect on LinkedIn" /></a>

</div>
