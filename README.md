<!--
  ============================================================================
  README TEMPLATE — how to use
  ----------------------------------------------------------------------------
  1. Find & replace the placeholders:
       PROJECT_NAME  -> display name of the project
       OWNER         -> GitHub user/org (e.g. jvitorsoaress)
       REPO          -> repository name
  2. Keep only the badges that are true for this project (see BADGES.md).
     Prefer DYNAMIC badges (CI, coverage, license, release): they update by
     themselves. Static "build-passing" badges are never verified — avoid them.
  3. Delete every section marked (optional) that does not apply.
  4. Remove every <!-- comment --> before publishing.
  ============================================================================
-->

<div align="center">

# PROJECT_NAME

**One sentence that says what it does and for whom.**
<!-- e.g. "REST API that automates invoice reconciliation for finance teams." -->

<!-- Row 1 — Health (dynamic: they reflect the real state of the repo) -->
[![CI](https://img.shields.io/github/actions/workflow/status/OWNER/REPO/ci.yml?branch=main&label=CI&logo=githubactions&logoColor=white)](https://github.com/OWNER/REPO/actions/workflows/ci.yml)
[![Coverage](https://img.shields.io/codecov/c/github/OWNER/REPO?logo=codecov&logoColor=white)](https://codecov.io/gh/OWNER/REPO)
[![License](https://img.shields.io/github/license/OWNER/REPO)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/OWNER/REPO)](https://github.com/OWNER/REPO/commits/main)
![Status](https://img.shields.io/badge/status-active-success)

<!-- Row 2 — Stack (static: update versions when you upgrade) -->
![.NET](https://img.shields.io/badge/.NET-8-512BD4?logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-12-239120?logo=dotnet&logoColor=white)
![EF Core](https://img.shields.io/badge/EF%20Core-8-512BD4?logo=dotnet&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-2022-CC2927)
![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white)

[Overview](#overview) •
[Architecture](#architecture) •
[Getting Started](#getting-started) •
[Testing](#testing) •
[Roadmap](#roadmap)

</div>

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Key Design Decisions](#key-design-decisions)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Testing](#testing)
- [API Documentation](#api-documentation-optional)
- [Observability](#observability-optional)
- [Security](#security)
- [Legacy Considerations](#legacy-considerations-optional)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

---

## Overview

<!-- Answer three questions in 3–6 lines. Avoid adjectives; prefer facts and numbers. -->

**Problem** — What pain exists today? Who feels it?
**Solution** — What this project does about it, in one or two sentences.
**Scope** — What is deliberately *out* of scope.

> **Context:** internal business system · legacy system under maintenance · integration service · enterprise web app
> <!-- Keep the one that applies and explain why the project exists in that context. -->

<!-- (optional) A screenshot or GIF is worth more than any paragraph: -->
<!-- ![Demo](docs/assets/demo.gif) -->

---

## Features

<!-- What the user/consumer can DO. Behaviour, not technology. -->

- [x] Feature already delivered
- [x] Another delivered feature
- [ ] Planned feature (see [Roadmap](#roadmap))

---

## Architecture

<!-- Describe the style (Clean Architecture, Hexagonal, N-Layer, Vertical Slices…) and WHY. -->

The solution follows **Clean Architecture**: dependencies point inward, so business rules do not depend on frameworks, databases or UI.

```mermaid
flowchart LR
    Client([Client]) --> API[Presentation<br/>ASP.NET Core API]
    API --> App[Application<br/>Use cases / Handlers]
    App --> Domain[Domain<br/>Entities / Rules]
    App --> Ports{{Interfaces}}
    Infra[Infrastructure<br/>EF Core / HTTP clients] -.implements.-> Ports
    Infra --> DB[(SQL Server)]
    Infra --> Ext[External APIs]
```

| Layer | Responsibility | Depends on |
|---|---|---|
| **Presentation** | HTTP, input validation, auth, mapping DTOs | Application |
| **Application** | Use cases, orchestration, transactions | Domain |
| **Domain** | Entities, value objects, business invariants | — |
| **Infrastructure** | Persistence, messaging, external integrations | Application, Domain |

---

## Key Design Decisions

<!--
  This is the section that most separates a senior README from the rest.
  For every relevant decision: what was chosen, why, and what it COST.
  For bigger decisions, write an ADR in docs/adr/ and link it here.
-->

| Decision | Reason | Trade-off |
|---|---|---|
| Clean Architecture | Business rules testable without infrastructure | More projects/boilerplate for a small domain |
| DTOs/ViewModels instead of exposing entities | Stable API contract; prevents over-posting | Mapping code to maintain |
| EF Core + Dapper for read-heavy queries | Productivity on writes, performance on reports | Two data-access styles to learn |
| Result pattern instead of exceptions for business errors | Explicit flow, cheaper than exceptions | Slightly more verbose handlers |

Full records: [`docs/adr/`](docs/adr/)

---

## Tech Stack

| Category | Technology |
|---|---|
| Language / Runtime | C# 12 · .NET 8 |
| Web | ASP.NET Core Web API |
| Data | EF Core 8 · SQL Server 2022 |
| Validation | FluentValidation |
| Testing | xUnit · FluentAssertions · Testcontainers |
| Observability | Serilog · OpenTelemetry |
| DevOps | Docker · GitHub Actions |

---

## Project Structure

<!-- Show only the first 2 levels. Explain the non-obvious folders. -->

```text
.
├── src/
│   ├── PROJECT_NAME.Api/              # Entry point, controllers, middlewares
│   ├── PROJECT_NAME.Application/      # Use cases, DTOs, interfaces (ports)
│   ├── PROJECT_NAME.Domain/           # Entities, value objects, domain rules
│   └── PROJECT_NAME.Infrastructure/   # EF Core, repositories, external clients
├── tests/
│   ├── PROJECT_NAME.UnitTests/
│   └── PROJECT_NAME.IntegrationTests/
├── docs/
│   └── adr/                           # Architecture Decision Records
├── .github/workflows/ci.yml
├── docker-compose.yml
└── README.md
```

---

## Getting Started

### Prerequisites

| Tool | Version |
|---|---|
| [.NET SDK](https://dotnet.microsoft.com/download) | 8.0+ |
| [Docker](https://www.docker.com/) | 24+ |
| Git | 2.40+ |

### Quick start (Docker)

```bash
git clone https://github.com/OWNER/REPO.git
cd REPO
cp .env.example .env
docker compose up -d --build
```

The API will be available at `http://localhost:8080` and Swagger at `http://localhost:8080/swagger`.

### Running locally (without Docker)

```bash
dotnet restore
dotnet ef database update --project src/PROJECT_NAME.Infrastructure --startup-project src/PROJECT_NAME.Api
dotnet run --project src/PROJECT_NAME.Api
```

---

## Configuration

<!-- Every variable the app reads. Never commit real secrets — use .env.example. -->

| Variable | Description | Required | Default |
|---|---|:---:|---|
| `ConnectionStrings__Default` | SQL Server connection string | ✅ | — |
| `Jwt__Secret` | Key used to sign tokens | ✅ | — |
| `ASPNETCORE_ENVIRONMENT` | `Development` / `Staging` / `Production` | ❌ | `Production` |
| `Serilog__MinimumLevel` | Log level | ❌ | `Information` |

---

## Testing

```bash
# All tests
dotnet test

# With coverage report
dotnet test --collect:"XPlat Code Coverage"
```

| Type | Scope | Tooling |
|---|---|---|
| Unit | Domain and application rules | xUnit, FluentAssertions |
| Integration | API + real database in container | WebApplicationFactory, Testcontainers |

<!-- State the strategy, not only the commands: what is tested, what is not, and why. -->

---

## API Documentation (optional)

- Swagger UI: `http://localhost:8080/swagger`
- Postman/Insomnia collection: [`docs/api/collection.json`](docs/api/)

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/v1/resources` | List resources (paginated) |
| `POST` | `/api/v1/resources` | Create a resource |

---

## Observability (optional)

- **Logs:** structured (JSON) with Serilog, correlated by `TraceId`
- **Health checks:** `GET /health` (liveness) and `GET /health/ready` (readiness)
- **Tracing/metrics:** OpenTelemetry exporter configurable via environment

---

## Security

- Authentication: JWT Bearer · Authorization: role/policy based
- Secrets read from environment / secret manager, never from the repository
- Input validated at the boundary; parameterized queries only
- Report vulnerabilities privately as described in [`SECURITY.md`](SECURITY.md)

---

## Legacy Considerations (optional)

<!-- Delete if the project is greenfield. -->

- **Constraints inherited:** what could not be changed and why
- **Strategy:** incremental refactoring (e.g. Strangler Fig) instead of a full rewrite
- **Safety net:** characterization tests written before changing legacy code
- **Modernization path:** what was introduced, in what order, and how risk was controlled

---

## Roadmap

<!-- Real, prioritized next steps. Link to issues when they exist. -->

- [ ] Rate limiting on public endpoints
- [ ] Distributed cache for read-heavy queries
- [ ] Contract tests for external integrations

Known limitations:

- Example: reports endpoint is synchronous and slow for > 100k rows (#12)

---

## Contributing

1. Fork the project and create a branch: `git checkout -b feat/my-feature`
2. Follow [Conventional Commits](https://www.conventionalcommits.org/): `feat: add invoice export`
3. Make sure `dotnet build` and `dotnet test` pass
4. Open a Pull Request describing **what** changed and **why**

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for details.

---

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for more information.

---

## Author

**Your Name** — Software Engineer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/YOUR_PROFILE)
[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)](https://github.com/OWNER)
