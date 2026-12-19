<div align="center">

# Hi, I'm Divine Ositadinma 👋

<a href="https://github.com/dositadi">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=00ADD8&center=true&vCenter=true&width=620&lines=Backend+Engineer+%7C+Go+%26+Rust;I+build+APIs%2C+auth+systems+and+services;PostgreSQL+%E2%80%A2+Redis+%E2%80%A2+gRPC+%E2%80%A2+Docker;Open+to+backend+engineering+roles" alt="Typing intro" />
</a>

<p>
  <a href="https://www.linkedin.com/in/divine-ositadinma-69644539b"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <img src="https://img.shields.io/badge/Open%20to-Backend%20Roles-2ea44f?style=for-the-badge" alt="Open to backend roles" />
  <img src="https://img.shields.io/badge/Based%20in-Lagos%2C%20Nigeria-008751?style=for-the-badge" alt="Lagos, Nigeria" />
</p>

</div>

---

## 🧭 About me

I'm a **backend engineer** who builds production-style services in **Go** and **Rust**. I care about the parts that break in real systems: authentication, session security, data integrity, and code that the next engineer can read.

- 🔐 **Security-minded:** Argon2 and bcrypt password hashing, JWT access and refresh tokens, atomic refresh-token rotation, redirect validation against open-redirect and credential-smuggling attacks.
- 🧱 **Clean architecture:** layered domain / application / infrastructure designs, Rust workspaces split into crates, Go microservices behind an API gateway.
- 🧪 **Tested and shippable:** integration tests, unit tests at every layer, versioned SQL migrations, Docker Compose setups, GitHub Actions deploys.
- 📚 **I learn in public:** most of what I learn ends up as a repo you can run.

---

## 🚀 Featured projects

### 🔗 [HashRoute](https://github.com/dositadi/HashRoute) · URL shortener · Rust
A JSON API for shortening and managing links, with a [React/TypeScript frontend](https://github.com/dositadi/HashRoute-Frontend).
- **Axum + Tokio + SQLx + PostgreSQL**, Argon2 password hashing, JWT auth with refresh-token rotation
- Collision-safe 6-character codes from a 62-character alphabet, with retries that grow the code length
- Rejects `javascript:`, `data:`, `file:` and credential-smuggling URLs; normalizes URLs before storing them
- One response envelope for every endpoint, reversible migrations, indexes, integration tests, Docker Compose
- The frontend is layered by domain, has tests in every layer and deploys with GitHub Actions

### 🎵 [Crescendo](https://github.com/dositadi/crescendo) · Artist events and ticketing · Go
A web app where fans discover artist events, see them on a map, favorite artists and buy tickets.
- **Go + chi + pgx + PostgreSQL**, JWT sessions, bcrypt, Supabase Storage for avatars
- HTMX and Tailwind frontend, Leaflet maps with OpenCage geocoding
- 189 commits, versioned migrations, middleware and handler tests, Dockerized

### 👨‍🍳 [Cheffery](https://github.com/dositadi/cheffery) · AI recipe generator · Go microservices
Turns the ingredients you have into a full recipe with step-by-step instructions.
- Microservices behind an **API gateway**: auth, AI recipe generation and a recipe store
- **gRPC** between services, **Redis**, **PostgreSQL (pgx)**, JWT auth, Docker

### 🔐 [Redis session handling in Go](https://github.com/dositadi/handling-sessions-with-redis-and-golang) · Auth deep-dive
Refresh-token rotation where each session has **exactly one live refresh token**, enforced atomically with **Redis Lua scripts**, so a stolen or replayed token can't fork a session. Fully tested.

### 🕳️ [Burrow](https://github.com/dositadi/burrow) · Self-hosted tunnel · Rust
Lets a teammate call the API running on your laptop, without a third-party tunnel service. Built on Tokio, with a clap CLI and tests.

<details>
<summary><b>More projects</b></summary>

| Project | What it is | Stack |
| :--- | :--- | :--- |
| [chain-craft](https://github.com/dositadi/chain-craft) | A blockchain built from scratch | Go |
| [librer-a](https://github.com/dositadi/librer-a) | Bookstore API | Rust, Docker |
| [grep-lite](https://github.com/dositadi/grep-lite) | Pattern search CLI | Rust |
| [portfolio-api](https://github.com/dositadi/portfolio-api) | Portfolio backend, layered Rust workspace | Rust, Axum |
| [groupie-tracker](https://github.com/dositadi/groupie-tracker) | Web app that consumes and displays an artists API | Go, Docker |
| [bear-classifier](https://github.com/dositadi/bear-classifier) | Image classifier: grizzly, black or teddy bear | Python, deep learning |
| [data-structures-and-algorithm](https://github.com/dositadi/data-structures-and-algorithm) | Lists, queues, heaps and more, from scratch | Go |
| [dlbc-hymn-app](https://github.com/dositadi/dlbc-hymn-app) | Hymn book mobile app | Flutter, Dart |
| [qr_attendance_app](https://github.com/dositadi/qr_attendance_app) | QR code attendance app | Flutter, Dart |

</details>

---

## 🛠️ Tech stack

**Languages**
<p>
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white" alt="Dart" />
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white" alt="SQL" />
</p>

**Backend and frameworks**
<p>
  <img src="https://img.shields.io/badge/Axum-000000?style=flat-square&logo=rust&logoColor=white" alt="Axum" />
  <img src="https://img.shields.io/badge/Tokio-000000?style=flat-square&logo=rust&logoColor=white" alt="Tokio" />
  <img src="https://img.shields.io/badge/chi-00ADD8?style=flat-square&logo=go&logoColor=white" alt="chi" />
  <img src="https://img.shields.io/badge/gRPC-244c5a?style=flat-square&logo=google&logoColor=white" alt="gRPC" />
  <img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT" />
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/HTMX-3366CC?style=flat-square&logo=htmx&logoColor=white" alt="HTMX" />
  <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter" />
</p>

**Data and infrastructure**
<p>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
</p>

---

## 📊 GitHub activity

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=dositadi&show_icons=true&include_all_commits=true&count_private=true&hide_border=true&theme=transparent" alt="GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=dositadi&layout=compact&langs_count=6&hide_border=true&theme=transparent" alt="Top languages" />
  <br/>
  <img src="https://streak-stats.demolab.com?user=dositadi&hide_border=true&theme=transparent" alt="GitHub streak" />
</div>

---

## 🌱 Right now

- 🦀 Going deeper into **Rust** for backend services: Axum, SQLx, Tokio
- ⛓️ Building a **blockchain from scratch** in Go
- 🤖 Learning **machine learning**, from data cleaning to deep learning image models

## 🤝 Let's work together

I'm **open to backend engineering roles** (remote or Lagos) and open-source collaboration.
The fastest way to reach me is **[LinkedIn](https://www.linkedin.com/in/divine-ositadinma-69644539b)**.

<div align="center">

⭐ *If one of my projects helps you, a star is appreciated.*

</div>
