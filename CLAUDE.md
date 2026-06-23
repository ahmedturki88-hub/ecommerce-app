# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the App

```bash
# Trust dev certs first (once per machine)
dotnet dev-certs https --trust

# Start all services via Aspire orchestration
dotnet run --project src/ECommerce.AppHost
```

The Aspire dashboard URL (with auth token) is printed to the terminal on startup. The Blazor frontend is exposed as an external HTTP endpoint.

There are no test projects — the solution has no `.Tests` projects, xUnit, or NUnit references.

## Architecture

This is a **.NET 10 / ASP.NET Core** microservices app orchestrated with **.NET Aspire**. All services run from a single `dotnet run` command; no Docker or external databases are required (EF Core in-memory).

```
Web (Blazor)
    └─→ Gateway (YARP reverse proxy)
            ├─→ /catalog/** → Catalog.Api
            └─→ /ordering/** → Ordering.Api
                                   └─→ Catalog.Api (inter-service: product validation)
```

**Projects:**

| Project | Role |
|---|---|
| `ECommerce.AppHost` | Aspire orchestrator — defines service graph and startup order |
| `ECommerce.ServiceDefaults` | Shared config: OpenTelemetry, service discovery, health checks, resilience |
| `ECommerce.Gateway` | YARP reverse proxy; strips path prefix and forwards to upstream clusters |
| `ECommerce.Catalog.Api` | Minimal API for products; seeds 4 demo products on startup |
| `ECommerce.Ordering.Api` | Minimal API for orders; validates products via HTTP call to Catalog |
| `ECommerce.Web` | Blazor Web App (interactive server render mode) with Products/Orders pages |

## Key Conventions

**Service discovery** — No hard-coded URLs. Services reference each other by name (`https+http://catalog`, `https+http://ordering`); Aspire resolves these at runtime. The orchestration graph and references are defined in [src/ECommerce.AppHost/AppHost.cs](src/ECommerce.AppHost/AppHost.cs).

**HTTP clients** — All outbound HTTP uses typed clients injected via DI with built-in resilience (retry, timeout, circuit-breaker) configured in [src/ECommerce.ServiceDefaults/Extensions.cs](src/ECommerce.ServiceDefaults/Extensions.cs).

**Minimal APIs** — No MVC controllers. Routes are registered with `.MapGroup()` in `Endpoints/` files within each API project.

**Data** — EF Core in-memory database; data is lost on restart. `CatalogDbContext` seeds 4 products. Ordering has a cascade-delete relationship between `Order` and `OrderItem`.

**DTOs vs entities** — API request/response types are kept separate from EF entity models.

**Observability** — OpenTelemetry traces, metrics, and structured logs are wired up in `ServiceDefaults`. The Aspire dashboard visualizes all of this.

## API Surface

**Catalog** (`/catalog/api/products`):
- `GET /` — list all products
- `GET /{id}` — get product by ID
- `POST /` — create product (`Name`, `Description`, `Price`, `AvailableStock`)

**Ordering** (`/ordering/api/orders`):
- `GET /` — list all orders
- `GET /{id}` — get order by ID
- `POST /` — create order (validates each product ID against Catalog before persisting)
