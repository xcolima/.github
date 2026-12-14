# Colima

B2B platform for a wholesaler of building materials, hardware and some agricultural products.
Affiliated hardware stores browse the catalog, place orders and confirm them with a simulated payment.

This is a portfolio and learning project. Companies, brands, products and accounts are fictitious.

**Live demo:** [colima.vizook.com](https://colima.vizook.com)

## What you can do

- Sign in and pick one of your hardware stores.
- Browse the catalog of the store's warehouse with its stock, and filter by brand.
- Fill a cart and place an order, which reserves the stock.
- Pay within 15 minutes or cancel it. If the time runs out, the stock is released.
- Check your orders and get notified when they change.

The application's screens are in Spanish.

## Architecture

```mermaid
flowchart LR
    web[app-web] -->|HTTP| bff[b2b-bff]
    bff -->|HTTP| auth[b2b-auth]
    bff -->|HTTP| pim[b2b-pim]
    bff -->|commands over Kafka| oms[b2b-oms]
    bff -->|HTTP queries| oms
    oms -->|HTTP: reservations| pim
    oms -->|events over Kafka| cct[b2b-cct]
    bff -->|HTTP: notifications| cct
    oms -->|service token| auth
```

## Repositories

| Repository | What it does | Technology |
|---|---|---|
| [app-web](https://github.com/xcolima/app-web) | Online store | React, TypeScript, Tailwind |
| [b2b-bff](https://github.com/xcolima/b2b-bff) | Entry point for the web and the user's hardware stores | Java 21, Spring Boot |
| [b2b-auth](https://github.com/xcolima/b2b-auth) | Credentials, user tokens and service tokens | Python, FastAPI |
| [b2b-pim](https://github.com/xcolima/b2b-pim) | Brands, products, warehouses, stock and reservations | Java 21, Spring Boot |
| [b2b-oms](https://github.com/xcolima/b2b-oms) | Orders, simulated payment and expiration | Java 21, Spring Boot |
| [b2b-cct](https://github.com/xcolima/b2b-cct) | Notifications built from order events | Java 21, Spring Boot |
| [b2b-infra](https://github.com/xcolima/b2b-infra) | Docker Compose, PostgreSQL, Kafka, SeaweedFS and the deployment | Docker, GitHub Actions |
| b2b-configs (private) | Configuration and encrypted secrets of each service and environment | YAML, SOPS, age |

## Configuration

All services are configured from one private repository, `b2b-configs`: a file per service and environment,
secrets encrypted with SOPS and age, and the released version set by `image.tag`.

## How we work

- **Contract first:** each service keeps its OpenAPI and AsyncAPI contracts in `contracts/`.
- **No JPA:** SQL with `JdbcClient` and Flyway migrations.
- **Orders over Kafka:** request-reply for commands and an outbox for events.
- **Testing:** unit and component tests with Testcontainers; CI for the Java and Python services requires
  80 % coverage.
- **Branches:** `feature/*` → `preprod` → `main`. Only `main` publishes the image to GHCR.

## Run it locally

You need Docker with Compose and OpenSSL. All repositories go in the same folder, and `b2b-infra` must be
cloned as `infra`.

```bash
for repo in app-web b2b-auth b2b-bff b2b-cct b2b-oms b2b-pim; do
  git clone "https://github.com/xcolima/$repo.git"
done
git clone https://github.com/xcolima/b2b-infra.git infra

cd infra
cp .env.example .env        # fill in the passwords
../b2b-auth/dev-keys.sh     # signing key, only once
docker compose --profile app up -d --build --wait
```

The web app runs at http://localhost:8088. If your Linux user id is not 1000, set `APP_UID` and `APP_GID`
in `.env`.

## Status

Deployed: the web app runs on Vercel, and the services run with Docker Compose on a single server, released with
a manual GitHub Actions workflow in `b2b-infra`.
