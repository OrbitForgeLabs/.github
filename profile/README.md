<div align="center">

<img src="assets/orbitforge-banner.svg" alt="OrbitForgeLabs — Engineering with intention" width="100%" />

<p>
  <a href="#featured-product">Featured product</a>
  &nbsp;·&nbsp;
  <a href="#engineering">Engineering</a>
  &nbsp;·&nbsp;
  <a href="architecture.md">Architecture overview</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/OrbitForgeLabs">Repositories</a>
</p>

</div>

---

## Building software with intention

**OrbitForgeLabs** is an independent software development organization focused on useful digital products, clear architecture and deliberate engineering.

We favor practical solutions, reliable foundations and steady progress over unnecessary complexity.

<a id="featured-product"></a>

## Featured product

<div align="center">

<img src="assets/prepcircle-product-concept.svg" alt="PrepCircle concept: discover a practice partner, take turns in an interview, and exchange feedback. Concept illustration, not a product screenshot." width="100%" />

<h3>PrepCircle</h3>

**Peer-to-peer interview practice with AI-assisted preparation for developers.**

Find practice partners, arrange reciprocal interview sessions, switch between interviewer and candidate roles, and exchange structured feedback.

<img src="https://img.shields.io/badge/STATUS-IN_DEVELOPMENT-2563EB?style=for-the-badge" alt="In development" />
<img src="https://img.shields.io/badge/SOURCE-NOT_PUBLIC-64748B?style=for-the-badge" alt="Source not public" />

</div>

### Planned AI-assisted preparation

PrepCircle's roadmap extends the peer-practice experience with two AI-assisted preparation capabilities:

<div align="center">

<img src="assets/prepcircle-ai-roadmap.svg" alt="PrepCircle AI roadmap: a planned AI Interview Preparation Kit Generator and a planned RAG-based Technical Question Bank. Neither capability is implemented yet." width="100%" />

</div>

- **AI Interview Preparation Kit Generator** — builds a role-focused preparation kit from a developer's experience, technology stack and interview goals.
- **RAG-based Technical Question Bank** — retrieves relevant material from a curated technical knowledge base to support grounded preparation.

<sub>Both capabilities are planned, not yet implemented. AI is intended to support preparation before peer sessions—not replace the human practice and feedback at the heart of PrepCircle.</sub>

PrepCircle is being developed incrementally. This organization profile shares the product direction and engineering status without publishing the private implementation.

<a id="engineering"></a>

## Engineering snapshot

**In the current foundation**

<img src="https://img.shields.io/badge/.NET_10-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt=".NET 10" />
<img src="https://img.shields.io/badge/.NET_Aspire-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt=".NET Aspire" />
<img src="https://img.shields.io/badge/PostgreSQL_17-336791?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL 17" />
<img src="https://img.shields.io/badge/EF_Core_10-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="EF Core 10" />
<img src="https://img.shields.io/badge/OpenTelemetry-7B3FE4?style=flat-square&logo=opentelemetry&logoColor=white" alt="OpenTelemetry" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" />

**Selected for later phases**

<img src="https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white" alt="Angular" />
<img src="https://img.shields.io/badge/YARP-planned-64748B?style=flat-square" alt="YARP planned" />
<img src="https://img.shields.io/badge/RabbitMQ-planned-FF6600?style=flat-square&logo=rabbitmq&logoColor=white" alt="RabbitMQ planned" />

The current baseline includes the .NET solution, Aspire AppHost and ServiceDefaults, an Identity API skeleton, and a dedicated local PostgreSQL setup with EF Core/Npgsql connectivity. Angular, the gateway, messaging and the remaining business services are future work.

[**Read the architecture overview →**](architecture.md) for the current foundation, target component map and engineering decisions.

## How we work

- **Incremental delivery** — validate the foundation before expanding.
- **Clear ownership** — keep responsibilities and data boundaries explicit.
- **Reliability and security** — plan for failure, observability and safe handling of secrets.
- **Cost awareness** — prefer local development and zero-cost, open-source infrastructure.

---

<div align="center">

**ORBITFORGELABS**

*Engineering with intention. Building with purpose.*

</div>
