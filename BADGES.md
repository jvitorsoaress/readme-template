# Badge Catalog

Copy/paste reference for README badges, generated with [shields.io](https://shields.io/).
Replace `OWNER` and `REPO` with the GitHub user/org and repository name.

## Rules of thumb

1. **Dynamic over static.** A badge should reflect a fact. `build-passing` written by hand is a lie the day the build breaks — use the GitHub Actions badge instead.
2. **Link every badge** to its source (`[![alt](img)](link)`): CI → workflow runs, coverage → report, license → `LICENSE`.
3. **Two rows at most:** health (CI, coverage, license, release, status) and stack (language, framework, database). More than ~10 badges becomes noise.
4. **Pin the major version** you actually use (`Angular-20`, `.NET-8`) and update it when you upgrade.
5. **Use the official brand color** (hex, no `#`) and `logoColor=white` on dark backgrounds for consistency.

## Static badge syntax

```text
https://img.shields.io/badge/<LABEL>-<MESSAGE>-<COLOR>?logo=<slug>&logoColor=white
```

| Character in text | Write as |
|---|---|
| space | `%20` or `_` |
| `-` (dash) | `--` |
| `_` (underscore) | `__` |
| `+` | `%2B` |
| `#` | `%23` |

Logo slugs come from [Simple Icons](https://simpleicons.org/). Some brands (e.g. several Microsoft products, LinkedIn) were removed from Simple Icons; if a slug does not exist, the badge simply renders without a logo — check before using.

Optional `style=` parameter: `flat` (default), `flat-square`, `for-the-badge`, `plastic`. Pick one and use it in every badge of the README.

---

## Health (dynamic)

```markdown
[![CI](https://img.shields.io/github/actions/workflow/status/OWNER/REPO/ci.yml?branch=main&label=CI&logo=githubactions&logoColor=white)](https://github.com/OWNER/REPO/actions/workflows/ci.yml)
[![Coverage](https://img.shields.io/codecov/c/github/OWNER/REPO?logo=codecov&logoColor=white)](https://codecov.io/gh/OWNER/REPO)
[![Quality Gate](https://img.shields.io/sonar/quality_gate/OWNER_REPO?server=https%3A%2F%2Fsonarcloud.io&logo=sonarcloud)](https://sonarcloud.io/project/overview?id=OWNER_REPO)
[![License](https://img.shields.io/github/license/OWNER/REPO)](LICENSE)
[![Release](https://img.shields.io/github/v/release/OWNER/REPO)](https://github.com/OWNER/REPO/releases)
[![Last commit](https://img.shields.io/github/last-commit/OWNER/REPO)](https://github.com/OWNER/REPO/commits/main)
[![Issues](https://img.shields.io/github/issues/OWNER/REPO)](https://github.com/OWNER/REPO/issues)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](CONTRIBUTING.md)
```

## Project status (static)

```markdown
![Status](https://img.shields.io/badge/status-active-success)
![Status](https://img.shields.io/badge/status-in%20development-yellow)
![Status](https://img.shields.io/badge/status-maintenance-blue)
![Status](https://img.shields.io/badge/status-archived-lightgrey)
```

## License (static — use only if the repo has no LICENSE file detected by GitHub)

```markdown
![License](https://img.shields.io/badge/license-MIT-blue)
![License](https://img.shields.io/badge/license-Apache%202.0-blue)
![License](https://img.shields.io/badge/license-GPL--3.0-blue)
```

---

## Back-end

```markdown
![.NET](https://img.shields.io/badge/.NET-8-512BD4?logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-12-239120?logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-8-512BD4?logo=dotnet&logoColor=white)
![EF Core](https://img.shields.io/badge/EF%20Core-8-512BD4?logo=dotnet&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-20%2B-5FA04E?logo=nodedotjs&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-10-E0234E?logo=nestjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)
![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3-6DB33F?logo=springboot&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white)
![Go](https://img.shields.io/badge/Go-1.23-00ADD8?logo=go&logoColor=white)
```

## Front-end

```markdown
![Angular](https://img.shields.io/badge/Angular-20-DD0031?logo=angular&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-15-000000?logo=nextdotjs&logoColor=white)
![Vue](https://img.shields.io/badge/Vue-3-4FC08D?logo=vuedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES2023-F7DF1E?logo=javascript&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![RxJS](https://img.shields.io/badge/RxJS-7-B7178C?logo=reactivex&logoColor=white)
```

## Data & messaging

```markdown
![SQL Server](https://img.shields.io/badge/SQL%20Server-2022-CC2927)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-7-47A248?logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-7-FF4438?logo=redis&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-3-FF6600?logo=rabbitmq&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Kafka-3-231F20?logo=apachekafka&logoColor=white)
```

## DevOps & cloud

```markdown
![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-1.31-326CE5?logo=kubernetes&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI-2088FF?logo=githubactions&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-cloud-0078D4)
![AWS](https://img.shields.io/badge/AWS-cloud-232F3E)
![Terraform](https://img.shields.io/badge/Terraform-1.9-844FBA?logo=terraform&logoColor=white)
```

## Testing & quality

```markdown
![xUnit](https://img.shields.io/badge/tested%20with-xUnit-5E2750)
![Jest](https://img.shields.io/badge/tested%20with-Jest-C21325?logo=jest&logoColor=white)
![Vitest](https://img.shields.io/badge/tested%20with-Vitest-6E9F18?logo=vitest&logoColor=white)
![Cypress](https://img.shields.io/badge/e2e-Cypress-69D3A7?logo=cypress&logoColor=black)
![Playwright](https://img.shields.io/badge/e2e-Playwright-2EAD33)
![ESLint](https://img.shields.io/badge/lint-ESLint-4B32C3?logo=eslint&logoColor=white)
![Prettier](https://img.shields.io/badge/code%20style-Prettier-F7B93E?logo=prettier&logoColor=black)
![Conventional Commits](https://img.shields.io/badge/Conventional%20Commits-1.0.0-FE5196?logo=conventionalcommits&logoColor=white)
```

---

## Ready-made sets

**Angular + Node** (the example from the original request, with brand colors and a real CI badge):

```markdown
[![CI](https://img.shields.io/github/actions/workflow/status/OWNER/REPO/ci.yml?branch=main&label=CI&logo=githubactions&logoColor=white)](https://github.com/OWNER/REPO/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/OWNER/REPO)](LICENSE)
![Status](https://img.shields.io/badge/status-active-success)

![Angular](https://img.shields.io/badge/Angular-20-DD0031?logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-18%2B-5FA04E?logo=nodedotjs&logoColor=white)
```

**.NET API**:

```markdown
[![CI](https://img.shields.io/github/actions/workflow/status/OWNER/REPO/ci.yml?branch=main&label=CI&logo=githubactions&logoColor=white)](https://github.com/OWNER/REPO/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/OWNER/REPO)](LICENSE)
![Status](https://img.shields.io/badge/status-active-success)

![.NET](https://img.shields.io/badge/.NET-8-512BD4?logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-12-239120?logo=dotnet&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-2022-CC2927)
![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white)
```
