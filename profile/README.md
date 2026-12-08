<div align="center">

<img src="https://raw.githubusercontent.com/Gazzy-Software-Labs/.github/main/assets/hero.svg" alt="Gazzy Software Labs: useful software, built with care. Web apps, bots and AI automation, monitoring, DevOps." width="100%">

### Production software for real-world problems: bots, dashboards, realtime platforms and the infrastructure underneath.

**Full-stack engineering · Telegram & AI automation · Monitoring & DevOps** · New Delhi, India · Remote worldwide

[**Selected work**](#-selected-work) · [**Services**](#-what-i-build-for-clients) · [**Under the hood**](#-under-the-hood) · [**How I work**](#-how-i-work) · [**Tech stack**](#-tech-stack) · [**Start a project**](#-start-a-project)

</div>

---

Gazzy Software Labs is an engineer-led studio. You work directly with the engineer who designs, builds, tests, deploys and documents your software. There are no hand-offs and no account managers.

I take on the whole product: the interface people use, the API and database behind it, the bot or automation that runs in the background, and the server, CI and monitoring that keep it all running. Every project in the portfolio below is **running in production or tagged as a versioned release**. Each has automated tests, written architecture notes and measured results.

> **Available for freelance and contract work.** Fixed-scope builds, MVPs, rescue and hardening of existing systems, and ongoing maintenance.

---

## 🚀 Selected work

### 🛰️ NetDash: network monitoring that explains what broke
**In production 24/7 · React PWA · Netlify Functions · Supabase · Python · Telegram**

A monitoring system for homes, schools and offices. It tells you **what** failed, **where** it failed (your own network or your ISP) and **what to do next**. It combines a local Python collector with a cloud "sentinel" on a VPS, so it can tell a real ISP outage apart from a laptop that simply went to sleep.

<img src="https://raw.githubusercontent.com/Gazzy-Software-Labs/project-showcases/main/netdash/docs/screenshots/overview.png" alt="NetDash dashboard showing status, uptime, latency and per-access-point heartbeat bars" width="100%">

- **Diagnosis, not just alerts.** It covers 15+ failure classes, and each verdict comes with its evidence, a confidence level and a recommended action.
- **Privacy by construction.** Visitors get their own API that redacts IPs, MACs, SSIDs and firmware. Postgres row-level security blocks all anonymous access.
- **Resilient.** It buffers telemetry on disk while offline and replays it in order. Writes are idempotent, and the dashboard never shows a stale "all clear".
- **Tested across Linux, macOS and Windows.** CI runs Python and JS suites plus database access-rule tests. Headless-browser checks cover privacy, accessibility contrast and layout shift.

[**Showcase & screenshots →**](https://github.com/Gazzy-Software-Labs/project-showcases/tree/main/netdash) · [**Code highlights →**](https://github.com/Gazzy-Software-Labs/project-showcases/blob/main/netdash/docs/HIGHLIGHTS.md) <sub>Full source and a live walkthrough are available to prospective clients on request.</sub>

---

### 🌐 All-in-One Translator: an invisible AI interpreter for Telegram groups
**Released v1.3.0 · Python 3.12 · aiogram · Gemini · DeepL · OCR · FFmpeg · Telegram Stars payments**

Everyone writes in their own language, and each approved member privately reads every message in theirs. The bot uses Telegram's newest ephemeral messages, so **nothing public is ever posted to the group**. It translates text, stickers, GIFs, memes, videos and voice notes, and handles slang, sarcasm and mixed-language chat such as Hinglish.

| Measured result | |
|---|---|
| Translation (live, 15 source languages) | **0 errors · 0 silent misses · 0 entity violations** · p50 latency 1.15 s |
| Language gate (107 cases) | **0% unwanted / 0% missed translations** |
| Media (stickers, GIFs, video, voice) | **100% text recall · 0% false positives** · ~3 s end to end |
| Quality gates | **560+ automated tests** · mypy `--strict` · bandit · pip-audit |

- **Cost-aware AI routing.** Clean prose goes to DeepL and slang or romanized text goes to Gemini. Quota guards, circuit breakers and automatic failover keep it running on free tiers.
- **Built-in monetisation.** Telegram Stars plans with validated, exactly-once crediting and refunds.
- **Secure by default.** Message text is never written to disk or logs. It resists prompt injection and sandboxes all media processing.

[**Source →**](https://github.com/gazzylabs/all-in-one-translator) · [**Architecture →**](https://github.com/gazzylabs/all-in-one-translator/blob/main/ARCHITECTURE.md) · [**Security review →**](https://github.com/gazzylabs/all-in-one-translator/blob/main/SECURITY.md)

---

### 🏏 Khatik Premier League: live cricket scoring, ticketing and admin
**Client project · Fastify 5 · TypeScript · PostgreSQL · Drizzle · Socket.IO · React 19 · Razorpay · PWA**

A complete platform built for a community cricket league. It provides ball-by-ball live scoring that fans watch update in real time, fixtures, a points table with net run rate, player stats, paid ticketing with QR gate check-in, galleries, live streams and a role-based admin dashboard.

- **Event-sourced scoring engine** that handles extras, wickets, super overs, undo and audited corrections.
- **Correct under pressure.** It is tested so that 12 concurrent bookings for 5 seats produce exactly 5 confirmed tickets. Concurrent scoring writes are resolved safely. Payment webhooks are signature-verified and idempotent. A QR ticket can be scanned only once.
- **Tested on every device class.** Playwright suites run on Chrome, Safari, Firefox, iPhone and iPad. Bundle-size budgets and Lighthouse checks run in CI, and every page carries a strict Content-Security-Policy.
- **Deploys to free-tier cloud or a VPS** (Docker, Nginx) with nightly verified backups.

<sub>Client codebase (private). A demo with fictional data is available on request.</sub>

---

### 🌍 GeoCheck: see how a website responds from other countries
**FastAPI · SQLite · Docker · Railway · Webshare proxies**

One click tests a page from every proxy location plus the server itself, and reports reachability, timings, redirects, CDN edge, SSL expiry and bot-protection blocks. It has a public tester, an admin dashboard, SSRF protection, encrypted credentials and a bandwidth guard that stops before the proxy plan's allowance is at risk. 89 automated tests.

[**Showcase & screenshots →**](https://github.com/Gazzy-Software-Labs/project-showcases/tree/main/geocheck)

---

### 🎞️ ClearFrame Studio: video restoration that measures itself
**Python · ffmpeg · OpenCV · FastAPI · Hugging Face Spaces · Netlify**

Analyses a short clip frame by frame, picks a restoration profile from what it measures, checks its own result and steps down when a profile does more harm than good. AI-origin disclosure labels are preserved pixel for pixel, and every job gets a provenance report. The full backend suite passes 186/186.

[**Showcase & screenshot →**](https://github.com/Gazzy-Software-Labs/project-showcases/tree/main/clearframe-studio)

---

### ⚙️ All-Media Downloader: a self-hosted media bot
**Tagged v1.0.0 · Python · asyncio · yt-dlp · FFmpeg · SQLite WAL · systemd**

A Telegram bot that fetches public media from 1000+ sites, converts it and sends it back in chat. It runs in production on a VM with under 1 GB of RAM, so it was designed around hard resource limits: fair queues, per-user concurrency limits, an upload gate with a byte budget, disk-streamed uploads and coalesced metadata requests. Production runs under systemd with cgroup limits and health monitoring.

[**Source →**](https://github.com/gazzylabs/all-media-downloader) · [**Architecture →**](https://github.com/gazzylabs/all-media-downloader/blob/main/docs/ARCHITECTURE.md) · [**Design decisions →**](https://github.com/gazzylabs/all-media-downloader/blob/main/docs/DECISIONS.md)

---

### 🎬 Beyond Known: an AI content studio that publishes daily
**Python · Gemini · Supabase · GitHub Actions · Instagram Graph API**

A serverless pipeline that turns fresh sources into an original Instagram carousel or reel each day. Every claim must be backed by two separate source domains and pass a second AI review. If the evidence is too thin, the pipeline skips the day rather than publish something weak. Each day's run takes a lease lock, so a crash can never double-post. Quota guards stop a run before it can incur charges.

[**Source →**](https://github.com/gazzysoftwares/beyond-known)

---

### 🧩 Project Learnings: an interactive engineering knowledge base
**TypeScript · React · local-first**

An interactive app that teaches system design from production systems: request walkthroughs, simulations of queues and capacity, flashcards and mock interviews. It labels every statement as measured, derived from code or illustrative. That is the same standard I apply to client reporting.

[**Try it live →**](https://project-learnings.netlify.app) · [**Source →**](https://github.com/gazzylabs/project-learnings)

> 📂 **More case studies, with screenshots:** [project-showcases →](https://github.com/Gazzy-Software-Labs/project-showcases) · 🧠 **Technical deep dives:** [Project Learnings →](https://project-learnings.netlify.app)

---

## 💼 What I build for clients

| Service | What you get | Proven in |
|---|---|---|
| **Telegram bots & chat automation** | Bots with payments, inline mode, role-based commands, media processing and admin panels | Translator · Media Downloader · NetDash alerts |
| **AI-powered features** | LLM pipelines with cost routing, fallbacks, output validation, evaluation benchmarks and prompt-injection defences | Translator · Beyond Known |
| **Web apps, dashboards & PWAs** | Fast, installable, accessible React frontends with live data | NetDash · KPL · Project Learnings |
| **Realtime backends & APIs** | TypeScript and Node.js or Python services, PostgreSQL, WebSockets, payment gateways (Razorpay, Telegram Stars), ticketing | KPL · NetDash |
| **Monitoring, IoT & network tooling** | Collectors, uptime and incident systems, geo-reachability checks, alerting that avoids alert storms | NetDash · GeoCheck |
| **Video & media processing** | ffmpeg and OpenCV pipelines, measured quality checks, job queues with quotas and refunds | ClearFrame · Media Downloader |
| **DevOps, deployment & hardening** | CI/CD on GitHub Actions, Docker, Linux and systemd, VPS setup, Netlify, Render, Supabase and Neon, backups, security reviews | All projects |
| **Rescue & maintenance** | Stabilising, testing and documenting an existing codebase, then keeping it healthy | Same test, CI and docs standards as every project above |

## 🔩 Under the hood

Most projects share the same backbone, scaled up or down to fit the budget:

```mermaid
flowchart LR
    U["👤 Users"] --> W["Web app / PWA<br/>React · TypeScript"]
    U --> B["Telegram bot<br/>aiogram · python-telegram-bot"]
    W --> A["API<br/>Node.js · Fastify · FastAPI · serverless functions"]
    B --> A
    A <--> D[("PostgreSQL / SQLite")]
    A --> Q["Queues & workers<br/>bounded concurrency"]
    Q --> X["External services<br/>AI models · payments · media tools"]
    A -. realtime .-> W
    CI["GitHub Actions<br/>tests · build · deploy"] --> H["Hosting<br/>VPS · Docker · Netlify · Render"]
    H -. health checks .-> M["Monitoring & alerts<br/>uptime · incidents · Telegram"]
```

<details>
<summary><b>Example: the request path through All-Media Downloader</b></summary>

<br>

A production bot on a VM with under 1 GB of RAM. Every stage exists to keep memory, disk and bandwidth inside hard limits:

```mermaid
flowchart LR
    A["Telegram request"] --> B["Validate &<br/>rate-limit"]
    B --> C["Metadata cache<br/>single-flight"]
    C --> D["Fair download queue<br/>per-user limits"]
    D --> E["Download workers<br/>yt-dlp · FFmpeg"]
    E --> F["Upload gate<br/>in-flight byte budget"]
    F --> G["Stream from disk<br/>to chat"]
    G --> H["Cleanup &<br/>SQLite history"]
```

[Architecture walkthrough →](https://github.com/gazzylabs/all-media-downloader/blob/main/docs/ARCHITECTURE.md) · [Design decisions →](https://github.com/gazzylabs/all-media-downloader/blob/main/docs/DECISIONS.md)

</details>

<details>
<summary><b>What I pay attention to when building</b></summary>

<br>

| Principle | In practice |
|---|---|
| **Resource limits shape the design** | Concurrency, memory and bandwidth limits are made explicit with queues, admission control and budgets, not discovered in production. |
| **Failure behaviour is a feature** | Offline buffering and replay, idempotent writes, honest "can't load" states, and alerts that say what happened and what to do. |
| **Privacy by construction** | Separate redacted views for visitors, no message content in logs, least-privilege database access. |
| **Measured, not claimed** | Benchmarks and test results are kept in the repo and labelled as measured, derived from code or illustrative. |
| **Maintainability** | Architecture notes, decision records and CI checks, so the next change is easy, whoever makes it. |

[Explore the engineering lessons behind these projects →](https://project-learnings.netlify.app)

</details>

## 🧭 How I work

1. **Discovery.** A short call to understand the problem, the users and the constraints, including budget, hosting and deadlines.
2. **Written scope.** A fixed scope and milestones in plain language before any code is written.
3. **Build in the open.** You get access to the private repo from day one, regular demos and a preview deployment you can click through.
4. **Prove it works.** Automated tests, CI and measured results, not "it works on my machine".
5. **Hand over properly.** Deployment, architecture and admin docs, so your system never depends on one person. Ongoing support is optional.

**What clients can expect from every project:**
- ✅ A test suite and CI on every push
- ✅ Security basics built in: secrets management, rate limiting, CSP, least-privilege database access
- ✅ Architecture and decision records, plus runbooks for deploy, rollback and backup
- ✅ Hosting matched to your budget, including free-tier-first designs where they make sense
- ✅ Honest reporting: every figure is labelled as measured or estimated, and limitations are stated

## 🛠 Tech stack

| Area | Technologies |
|---|---|
| **Languages** | TypeScript · JavaScript · Python · SQL · Bash |
| **Frontend** | React 18/19 · Vite · Tailwind CSS · PWA & service workers |
| **Backend** | Node.js · Fastify · Netlify Functions · Python asyncio · aiogram · python-telegram-bot · Socket.IO |
| **Data** | PostgreSQL · Supabase (RLS, Realtime, Storage) · Neon · Drizzle ORM · SQLite (WAL) |
| **AI & media** | Google Gemini · DeepL · OCR (ONNX) · FFmpeg · yt-dlp |
| **Payments** | Razorpay · Telegram Stars |
| **Infra & ops** | Linux · systemd · Docker · Nginx · GitHub Actions · Netlify · Render · Cloudflare Pages · VPS |
| **Quality** | pytest · Playwright · mypy `--strict` · ruff · bandit · pip-audit · Lighthouse |

---

## 📬 Start a project

Have a product idea, a workflow to automate, or a system that needs fixing? Send a short note covering **what you're building**, **who it's for** and **your timeline**. I'll reply with next steps or a few clarifying questions.

<div align="center">

[![Email gazzylabs@gmail.com](https://img.shields.io/badge/Email-gazzylabs%40gmail.com-0F172A?style=for-the-badge&logo=gmail&logoColor=white)](mailto:gazzylabs@gmail.com)
<!-- TODO: add Upwork profile badge here -->

<sub>Prefer GitHub? <a href="https://github.com/Gazzy-Software-Labs/.github/issues/new?title=Project%20enquiry">Open a project enquiry</a>. It's public, so keep it non-confidential.</sub>

<br><br>

<sub><b>Gazzy Software Labs</b> · Full-stack engineering, automation and DevOps · New Delhi, India · Working with clients worldwide</sub>

</div>
