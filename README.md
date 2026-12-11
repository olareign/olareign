<h1 align="center">Abdulrasaq Taofeeq Olarewaju</h1>

<p align="center">
  <strong>Backend Engineer · Development Team Lead</strong><br>
  Node.js · TypeScript · NestJS · PostgreSQL · Redis · BullMQ<br>
  Ilorin, Nigeria · remote
</p>

<p align="center">
  <strong>Open to backend roles, remote or in Nigeria, from January 2027.</strong><br>
  <a href="mailto:abdulrasaqolarewaju88@gmail.com">Email</a> ·
  <a href="https://www.linkedin.com/in/abdulrasaq-taofeeq-olarewaju">LinkedIn</a> ·
  <a href="https://abdulrasaq-taofeeq.vercel.app">Portfolio</a> ·
  <a href="https://dosinex.com">Dosinex</a>
</p>

---

I design and ship APIs, data models and background jobs in TypeScript, and I lead a development team at Tobams Group. 4+ years in production. I test against real databases, keep schema changes in migrations, and build in rate limits, logging and CI checks from the start.

### Dosinex · my own product · [dosinex.com](https://dosinex.com) · [code](https://github.com/olareign/dosinex)

A portfolio page, a downloadable CV, AI that tailors the CV to a job, and an inbox for enquiries, for any profession.

- Next.js web app and a NestJS API in one Turborepo, sharing one Postgres database (Neon) through a shared package with its own migration runner
- BullMQ jobs on Redis for scheduled reminders, and Redis rate limits and counters on the web side
- AI tailoring with strict structured output: a free model for everyone, Claude for paid accounts
- Moving modules from the web app into the API one at a time
- About 100 test files (Vitest)

### ajo-api · backend for a savings app · [code](https://github.com/olareign/ajo-api)

NestJS API and worker for Àjọ, a savings app for rotating savings groups (àjọ, èsúsú) at home and abroad.

- Ledger, wallet, payments, currency exchange, KYC and the group savings engine
- PostgreSQL through TypeORM, schema changed only by migrations, and a BullMQ worker as its own process
- Rate limits held across instances with an atomic Redis script; no CORS, the web app reaches the API through its own server
- About 100 test files, with integration tests on real Postgres and Redis (Testcontainers)
- CI runs a dependency audit, Gitleaks and CodeQL, and checks the OpenAPI contract
- Web client, spec and threat model: [olareign/Ajo](https://github.com/olareign/Ajo)

### Work

- **Development Team Lead, Tobams Group** (2023 – now). I lead the development team and own delivery of AI-based learning products, from API design to testing and deployment. I interview and mentor engineers.
- **Full-Stack Developer, Pacifylabs** (2022 – 2026). I built SafePick (child pickup authorization) and the Rakuxon products, and worked on the backend of KudiPay, SCIMS and EduMimi. I taught JavaScript and mentored junior developers.

### Stack

**Backend** · Node.js · TypeScript · NestJS · Express · REST · OpenAPI<br>
**Data and queues** · PostgreSQL · MongoDB · MySQL · Redis · BullMQ<br>
**Testing and CI** · Vitest · Jest · Testcontainers · GitHub Actions · Docker<br>
**AI** · OpenAI and Claude APIs, structured output · learning Python for AI engineering<br>
**Frontend and hosting** · React · Next.js · Vercel · Render · AWS S3

### Also

**System Design Studio**, my learning platform for system design, is in progress. I've written four books for developers, each with a public code repo: [Python Before AI](https://github.com/olareign/Python-Before-AI-Nine-Projects-for-Future-AI-Engineers), [The Server Side of Next.js](https://github.com/olareign/The-Server-Side-of-Next.js), [React to Engineer](https://github.com/olareign/React-to-Engineer) and [C# for TypeScript Engineers](https://github.com/olareign/CSharp-for-TypeScript-Engineers).
