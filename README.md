# FixFlow — Multi-Tenant Field Service Management API

Multi-tenant SaaS backend and client workspace for field service operations built with .NET 10, ASP.NET Core, PostgreSQL 16 (Npgsql / Supabase-ready), EF Core Global Query Filters, and JWT-scoped tenant isolation.

![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?logo=dotnet)
[![CI](https://github.com/pabloordenes/fixflow-multitenant-saas/actions/workflows/ci.yml/badge.svg)](https://github.com/pabloordenes/fixflow-multitenant-saas/actions/workflows/ci.yml)
![Status](https://img.shields.io/badge/Status-Active%20Development-yellow)

> **Status: Active Development (Early Stage).** Core multi-tenant PostgreSQL persistence (`fixflow` schema), JWT authentication, and automated isolation/auth/model tests are implemented and verified in CI. Work Order CRUD endpoints, Web admin modules, and Mobile offline sync are not yet implemented.

---

## Problem & Scope

Field service contractors need a single SaaS platform where multiple independent companies (tenants) manage customers, products, technicians, and work orders in a shared relational database without cross-tenant data leakage.

| Scope | Status |
| :--- | :--- |
| **Implemented** | Multi-tenant PostgreSQL 16 schema (`ApplicationDbContext` under `fixflow` schema, Supabase-compatible retry policy & `xmin` concurrency), EF Core Global Query Filters across 7 tenant-owned entities, `SaveChanges`/`SaveChangesAsync` write-path tenant guard, JWT authentication (`POST /api/auth/register`, `POST /api/auth/login`) with BCrypt hashing, Development database seeder (`DbSeeder`), Docker Compose local stack (`postgres:16-alpine` + Azurite + API), GitHub Actions CI, 18 xUnit tests across 4 suites, MAUI auth client (`AuthApiClient` + `AuthInterceptor`), MVC Web host scaffold. |
| **Planned / In Progress** | Work Order / Customer / Product REST controllers, Health Check endpoint, role-based authorization policies, Web admin portal business modules, Mobile local SQLite offline sync, and object storage integration (Azurite is provisioned in Docker Compose pending migration to Supabase Storage). |

---

## Architecture Overview

```mermaid
flowchart LR
    Mobile["FixFlow.Mobile (.NET MAUI)<br/>AuthApiClient + AuthInterceptor"] -->|HTTPS + JWT| API["FixFlow.API (.NET 10)<br/>AuthController / AuthService"]
    Web["FixFlow.Web (ASP.NET Core MVC)<br/>Scaffold"] -->|ApiSettings:BaseUrl| API
    API --> Tenant["CurrentTenantService<br/>(reads tenantId JWT claim)"]
    API --> DbContext["ApplicationDbContext (EF Core 10)<br/>fixflow schema · Query Filters · SaveChanges Guard"]
    Tenant --> DbContext
    DbContext --> PG[("PostgreSQL 16<br/>(Npgsql / Supabase)")]
    Shared["FixFlow.Shared<br/>DTOs, Enums, IMustHaveTenant"] -.-> API
    Shared -.-> Web
    Shared -.-> Mobile
```

### Solution Structure

```text
FixFlow.sln
├── .github/workflows/ci.yml          # Restore, Release build (Shared/API/Web), and xUnit test run
├── docker-compose.yml                # PostgreSQL 16 (with healthcheck), Azurite, and FixFlow.API
├── global.json                       # Pinned .NET SDK 10.0.300
├── src/
│   ├── FixFlow.API/                  # ASP.NET Core Web API, EF Core Npgsql DbContext, Auth, Tenant service
│   ├── FixFlow.Shared/               # Shared DTOs, enums (WorkOrderStatus, AttachmentType), IMustHaveTenant
│   ├── FixFlow.Web/                  # ASP.NET Core MVC admin portal scaffold
│   └── FixFlow.Mobile/               # .NET MAUI client (CommunityToolkit.Mvvm, JWT AuthInterceptor)
└── tests/
    └── FixFlow.API.IntegrationTests/ # xUnit + WebApplicationFactory + SQLite isolation/auth & Npgsql model tests
```

---

## Key Engineering Decisions & Trade-offs

| Area | Implementation | Why / Trade-off |
| :--- | :--- | :--- |
| **Logical Multi-Tenancy (Read Path)** | `ApplicationDbContext` configures `HasQueryFilter(x => x.TenantId == _currentTenantService.TenantId)` for all 7 `IMustHaveTenant` entities (`User`, `Customer`, `Product`, `WorkOrder`, `WorkOrderProduct`, `WorkOrderAttachment`, `WorkOrderHistory`). | Single shared PostgreSQL database lowers operational cost while enforcing tenant filtering automatically on every LINQ query. Requires deliberate use of `IgnoreQueryFilters()` only for unauthenticated flows (login/registration). |
| **Tenant Write-Path Guard** | `ApplicationDbContext` overrides `SaveChanges` and `SaveChangesAsync` to stamp `TenantId` on `Added` entities and reject cross-tenant or tampered `TenantId` on `Modified`/`Deleted` entities with `UnauthorizedAccessException`. | Prevents IDOR and accidental cross-tenant writes even when payloads are tampered with. When `CurrentTenantService.TenantId == Guid.Empty` (registration or startup `DbSeeder`), explicit `TenantId` values are allowed. |
| **PostgreSQL Schema, Concurrency & Resilience** | `Program.cs` configures `UseNpgsql` with `MigrationsHistoryTable("__EFMigrationsHistory", "fixflow")`, `EnableRetryOnFailure(5, 10s)`, `CommandTimeout(30)`, `HasDefaultSchema("fixflow")`, and `WorkOrder.Version` (`uint`) mapped via `.IsRowVersion()` to PostgreSQL's `xmin` system column. | Isolates FixFlow tables inside the `fixflow` schema for Supabase compatibility, handles transient cloud connection drops, and provides optimistic concurrency without maintaining manual rowversion byte arrays. |
| **Claim-Based Tenant Resolution & Auth** | `CurrentTenantService` extracts `CustomClaimTypes.TenantId` from `HttpContext.User` (falling back to `Guid.Empty`). `AuthService` hashes passwords with `BCrypt.Net-Next` and issues HS256 JWTs (`JwtBearerDefaults`) with `tenantId` and `ClaimTypes.Role` claims. | Eliminates trusting client-supplied tenant headers (`X-Tenant-Id`); tenant identity is bound to the signed JWT. Trade-off: no refresh tokens or server-side revocation yet. |
| **Fast Deterministic Test Strategy** | `CustomWebApplicationFactory` + `SqliteTestDbContext` run HTTP auth and multi-tenant isolation tests in memory, complemented by `PostgresModelConfigurationTests` validating the real Npgsql EF Core model (schema, `xmin`, decimal `(18,2)`, composite index, pending migration drift). | Executes in seconds in GitHub Actions without Docker-in-Docker while still guarding PostgreSQL-specific model mappings and migration drift. Trade-off: does not execute live PostgreSQL SQL queries yet. |

---

## API, Consumers & Workers Highlights

No background workers or message consumers exist in this repository yet. Implemented HTTP endpoints:

| Endpoint | Auth | Purpose |
| :--- | :--- | :--- |
| `POST /api/auth/register` | `[AllowAnonymous]` | Creates a new `Tenant` and initial admin `User` with a BCrypt-hashed password; returns `409 Conflict` on duplicate email. |
| `POST /api/auth/login` | Public | Validates credentials and active tenant status (`401` on invalid credentials, `403` on inactive tenant) and returns a signed JWT with `tenantId` and role claims. |
| `GET /WeatherForecast` | Public | Default ASP.NET Core template endpoint (pending removal). |

---

## Running Locally

### Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/) (`10.0.300` pinned in `global.json`)
- Docker Desktop (for local PostgreSQL 16 via `docker-compose.yml`) or a PostgreSQL / Supabase instance
- `dotnet-ef` CLI tool (optional, for applying EF Core migrations)

### Required Configuration / Environment Variables

Configure via User Secrets (`dotnet user-secrets` in `src/FixFlow.API`), environment variables, or local Development settings:

| Key | Project | Description |
| :--- | :--- | :--- |
| `ConnectionStrings__DefaultConnection` | `FixFlow.API` | PostgreSQL connection string (e.g., `Host=localhost;Port=5432;Database=fixflow_db;Username=<YOUR_USER>;Password=<YOUR_PASSWORD>`) |
| `JwtSettings__Issuer` | `FixFlow.API` | Expected JWT `iss` claim (`<YOUR_ISSUER>`) |
| `JwtSettings__Audience` | `FixFlow.API` | Expected JWT `aud` claim (`<YOUR_AUDIENCE>`) |
| `JwtSettings__SecretKey` | `FixFlow.API` | Symmetric signing key (`<YOUR_SECRET_KEY>`, at least 32 characters) |
| `ASPNETCORE_ENVIRONMENT` | `FixFlow.API` | Set to `Development` to enable Swagger UI, OpenAPI document, and `DbSeeder.SeedAsync` |
| `ApiSettings__BaseUrl` | `FixFlow.Web` | Base URL for `FixFlow.API` (defaults to `https://localhost:7016` in `appsettings.json`) |

### Option 1: Docker Compose (PostgreSQL 16 + Azurite + API)

```bash
docker compose up --build
```

> Note: `docker-compose.yml` configures local dev defaults for `ConnectionStrings__DefaultConnection` and `AzureWebJobsStorage`; supply `JwtSettings__Issuer`, `JwtSettings__Audience`, and `JwtSettings__SecretKey` before calling auth endpoints inside the container.

### Option 2: Run Locally with `dotnet`

1. Start PostgreSQL 16 (`docker compose up -d fixflow-db`) or point `ConnectionStrings__DefaultConnection` to Supabase / local PostgreSQL.
2. Apply EF Core migrations:

   ```bash
   dotnet ef database update --project src/FixFlow.API/FixFlow.API.csproj
   ```

3. Run the API (Development startup runs `DbSeeder.SeedAsync`):

   ```bash
   dotnet run --project src/FixFlow.API/FixFlow.API.csproj --launch-profile https
   ```

4. Optionally run the MVC Web project:

   ```bash
   dotnet run --project src/FixFlow.Web/FixFlow.Web.csproj --launch-profile https
   ```

### Local URLs (`launchSettings.json` & `Program.cs`)

| Service / Endpoint | URL |
| :--- | :--- |
| **FixFlow.API (HTTPS / HTTP)** | `https://localhost:7016` / `http://localhost:5130` (Docker: `http://localhost:8080`) |
| **Swagger UI (Development only)** | `https://localhost:7016/swagger` or `http://localhost:5130/swagger` |
| **OpenAPI JSON (Development only)** | `https://localhost:7016/openapi/v1.json` |
| **FixFlow.Web (HTTPS / HTTP)** | `https://localhost:7032` / `http://localhost:5067` |
| **Health Check** | *Not yet implemented* (`MapHealthChecks` is not registered in `Program.cs`) |

---

## Testing & Known Limitations

### Running Tests

```bash
dotnet test tests/FixFlow.API.IntegrationTests/FixFlow.API.IntegrationTests.csproj --configuration Release --verbosity normal
```

Current test suites (18 tests in `tests/FixFlow.API.IntegrationTests`):
- **`AuthEndpointsIntegrationTests` (4 tests):** Tenant registration & duplicate email `409 Conflict`, valid login issuing a JWT with `tenantId` claim, invalid password `401 Unauthorized`, inactive tenant `403 Forbidden`.
- **`CurrentTenantServiceTests` (3 tests):** Valid GUID claim extraction, missing `HttpContext`/claim returning `Guid.Empty`, malformed claim returning `Guid.Empty`.
- **`MultiTenantIsolationTests` (5 tests):** Global Query Filter isolation across all 7 tenant-scoped entities with distinct `DbContext` instances and cached EF Core model; `SaveChangesAsync` tenant stamping on `Added`, `UnauthorizedAccessException` on cross-tenant/tampered `Modified` and `Deleted`, and explicit `TenantId` allowance during anonymous registration.
- **`PostgresModelConfigurationTests` (6 tests):** Verifies `fixflow` default schema on all entities, `WorkOrder.Version` mapped to PostgreSQL `xmin`, decimal `(18,2)` precision on monetary/quantity fields, unique composite index on `Customer(TenantId, Rut)`, global query filters on all 7 tenant entities, and zero pending EF Core migration drift.

### Known Limitations & Next Steps

1. **Permissive CORS policy:** `Program.cs` currently registers `AllowFrontend` with `AllowAnyOrigin().AllowAnyHeader().AllowAnyMethod()`, which must be restricted to explicit origins before production deployment.
2. **Missing operational endpoints & domain controllers:** No `/health` endpoint is configured yet, `WeatherForecastController` is still present, and Work Order/Customer/Product CRUD endpoints have not been implemented yet.
3. **No refresh tokens or Testcontainers PostgreSQL runtime tests:** Auth uses stateless access tokens without rotation/revocation, and runtime integration tests currently execute against SQLite (`SqliteTestDbContext`) while PostgreSQL specifics are verified at the EF Core model level.
