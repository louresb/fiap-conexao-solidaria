# FIAP Conexão Solidária

[![Platform CI/CD](https://github.com/louresb/fiap-conexao-solidaria/actions/workflows/ci.yml/badge.svg)](https://github.com/louresb/fiap-conexao-solidaria/actions/workflows/ci.yml)
[![Version](https://img.shields.io/github/v/tag/louresb/fiap-conexao-solidaria?label=version&sort=semver)](https://github.com/louresb/fiap-conexao-solidaria/tags)

Project developed for the Hackathon of FIAP’s postgraduate program in .NET Systems Architecture. The platform connects organizations, donors, and campaigns with payments, asynchronous processing, transparency, and end-to-end auditing.

> [!IMPORTANT]
> **Winning project of the Hackathon of FIAP’s postgraduate program in .NET Systems Architecture. 🏆**

![Conexão Solidária home page](docs/product/screenshots/home.jpg)

## Product

| Area | Implementation |
|---|---|
| Experience | Public portal, donor area, and campaign management in Blazor Web App, with Portuguese and English |
| Security | Keycloak OIDC, JWT, RBAC, rate limiting, and logical tenant isolation |
| Donations | Sandbox Pix, card, and boleto payments, with Outbox/Inbox and idempotent processing |
| Transparency | Active campaigns, funds raised, fuzzy search, and caching with `X-Cache: HIT/MISS` |
| Auditing | Append-only events by tenant and correlation, persisted in MongoDB |
| Knowledge | RAG assistant with verified sources, tenant isolation, and deterministic fallback |
| Operations | Logs, metrics, and traces with Serilog, OpenTelemetry, Prometheus, Grafana, Loki, Tempo, and Zabbix |

## Architecture

[![Platform logical architecture](docs/architecture/platform-architecture-final.png)](https://lucid.app/lucidchart/6e80164b-4cca-4f4e-9aa7-a6f7ab7cd923/edit?invitationId=inv_0c5180ba-f12a-4d44-a002-8ae873e177de&page=26DfIEDjgP1E#)

The solution uses .NET 10, Blazor, YARP, and Keycloak in independent deployment units. MassTransit and RabbitMQ support asynchronous flows; PostgreSQL preserves transactional state; Redis and OpenSearch serve read projections; MongoDB maintains the audit trail. `TenantId`, `CorrelationId`, and `TraceId` span requests, events, and telemetry.

- [Architectural decisions](docs/architecture/decisions/README.md)
- [Security model](docs/security/security-model.md)

### Multi-cloud delivery

[![AWS and Azure delivery topology](docs/architecture/platform-deployment-final.png)](https://lucid.app/lucidchart/8cc6f156-fa26-45d7-91a3-c1571126d5fb/edit?invitationId=inv_8378f368-9687-45b8-8d96-f7206c9b6397&page=phEfYmhT_bZQ#)

The same set of images and the same Helm chart are promoted by GitHub Actions to GHCR, ACR, and ECR. The AKS and EKS environments maintain independent configurations and data, while Terraform, Helm values, and OIDC authentication preserve reproducible delivery without permanent credentials in GitHub.

- [Azure and AWS publishing runbook](docs/operations/cloud-deployment.md)

## Run locally

### Prerequisites

- Windows PowerShell 5.1 or PowerShell 7
- Docker Desktop with Kubernetes enabled
- `kubectl` with the `docker-desktop` context
- .NET SDK defined in [`global.json`](global.json)

```powershell
git clone https://github.com/louresb/fiap-conexao-solidaria.git
cd fiap-conexao-solidaria
kubectl config use-context docker-desktop
.\scripts\Deploy-KubernetesLocal.ps1 -Reset
```

The script generates local credentials, builds immutable images, installs the platform, configures Keycloak users, and opens the required port-forwards.

> [!NOTE]
> Local secrets are generated in `.env`, which is not versioned. Cloud environments use Azure Key Vault and AWS Secrets Manager through Secrets Store CSI.

### Validate the platform

```powershell
.\scripts\Test-KubernetesLocal.ps1
kubectl get pods -n conexao-solidaria
```

The smoke test covers readiness, Redis MISS/HIT, fuzzy search, JWT/RBAC, tenant isolation, payment, RabbitMQ, asynchronous updates, auditing, RAG with sources, and observability. The main journey is also validated by Playwright tests.

> [!TIP]
> To reapply the platform without rebuilding the images, use `.\scripts\Deploy-KubernetesLocal.ps1 -SkipBuild`.

<details>
<summary>Local endpoints and evaluation accounts</summary>

| Service | Address |
|---|---|
| Product | http://localhost:31080 |
| Gateway and health checks | http://localhost:31081 |
| Keycloak | http://localhost:31082 |
| RabbitMQ Management | http://localhost:32672 |
| Grafana | http://localhost:31090 |
| Prometheus | http://localhost:31091 |
| Zabbix | http://localhost:31092 |
| Tempo | http://localhost:31093 |
| Identity API - Scalar | http://localhost:31101/scalar/v1 |
| Campaigns API - Scalar | http://localhost:31102/scalar/v1 |
| Payments API - Scalar | http://localhost:31103/scalar/v1 |
| Audit API - Scalar | http://localhost:31104/scalar/v1 |
| Knowledge API - Scalar | http://localhost:31105/scalar/v1 |
| Donations API - Scalar | http://localhost:31106/scalar/v1 |

- Manager: `gestor.esperanca@conexaosolidaria.local`
- Donor: `doador.esperanca@conexaosolidaria.local`
- Passwords are in `DEMO_MANAGER_PASSWORD` and `DEMO_DONOR_PASSWORD` in `.env`.
- Grafana uses `admin`, Zabbix uses `Admin`, and RabbitMQ uses `conexao`; their passwords are also in `.env`.

</details>

To shut down the local environment without removing persisted data:

```powershell
.\scripts\Stop-KubernetesLocal.ps1
```

## Quality and delivery

```powershell
dotnet restore ConexaoSolidaria.slnx --locked-mode
dotnet build ConexaoSolidaria.slnx --configuration Release --no-restore
dotnet test ConexaoSolidaria.slnx --configuration Release --no-build --no-restore --filter "Category!=E2E"
```

The [`Platform CI/CD`](.github/workflows/ci.yml) workflow runs the build, tests, E2E, Helm/Terraform validation, Trivy, SBOM, and builds the nine images. Publishing to private registries and Kubernetes deployments use images identified by the commit SHA.

## Discovery

[![Consolidated Event Storming](docs/discovery/event-storming/event-storming-consolidado.jpg)](https://miro.com/app/board/uXjVH48WBvk=/?moveToWidget=3458764679031794026&cot=14)

[![Integration events and projections](docs/discovery/event-storming/eventos-de-integracao.jpg)](https://miro.com/app/board/uXjVH48WBvk=/?moveToWidget=3458764679107645340&cot=14)

<details>
<summary>Credits</summary>

- [OpenAI Codex](https://openai.com/codex/) — implementation support and technical review.
- [Google Gemini](https://gemini.google.com/) — generation of institutional and campaign images.
- [Miro](https://miro.com/) — Event Storming.
- [Lucidchart](https://www.lucidchart.com/) — architecture diagrams.

</details>
