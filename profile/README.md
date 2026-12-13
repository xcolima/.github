# Colima

Plataforma B2B de un mayorista de materiales de construcción, ferretería y algunos productos agrícolas.
Las ferreterías afiliadas consultan el catálogo, crean órdenes y las confirman con un pago simulado.

Es un proyecto de portafolio y aprendizaje. Empresas, marcas, productos y cuentas son ficticios.

## Qué se puede hacer

- Iniciar sesión y elegir entre las ferreterías del usuario.
- Ver el catálogo de la sede con su stock, y filtrar por marca.
- Armar un carrito y crear una orden, que reserva el stock.
- Pagarla dentro de 15 minutos o anularla. Si el plazo vence, se libera el stock.
- Consultar las órdenes propias y recibir avisos de sus cambios.

## Arquitectura

```mermaid
flowchart LR
    web[app-web] -->|HTTP| bff[b2b-bff]
    bff -->|HTTP| auth[b2b-auth]
    bff -->|HTTP| pim[b2b-pim]
    bff -->|comandos por Kafka| oms[b2b-oms]
    bff -->|consultas HTTP| oms
    oms -->|HTTP: reservas| pim
    oms -->|eventos por Kafka| cct[b2b-cct]
    bff -->|HTTP: avisos| cct
    oms -->|token de servicio| auth
```

## Repositorios

| Repositorio | Qué hace | Tecnología |
|---|---|---|
| [app-web](https://github.com/xcolima/app-web) | Tienda web | React, TypeScript, Tailwind |
| [b2b-bff](https://github.com/xcolima/b2b-bff) | Entrada de la web y ferreterías del usuario | Java 21, Spring Boot |
| [b2b-auth](https://github.com/xcolima/b2b-auth) | Credenciales y tokens de usuario y de servicio | Python, FastAPI |
| [b2b-pim](https://github.com/xcolima/b2b-pim) | Marcas, productos, sedes, stock y reservas | Java 21, Spring Boot |
| [b2b-oms](https://github.com/xcolima/b2b-oms) | Órdenes, pago simulado y vencimiento | Java 21, Spring Boot |
| [b2b-cct](https://github.com/xcolima/b2b-cct) | Avisos a partir de los eventos de órdenes | Java 21, Spring Boot |
| [b2b-infra](https://github.com/xcolima/b2b-infra) | Docker Compose, PostgreSQL, Kafka y SeaweedFS | Docker |

## Cómo se trabaja

- **Contrato primero:** cada servicio guarda sus contratos OpenAPI y AsyncAPI en `contracts/`.
- **Sin JPA:** SQL con `JdbcClient` y migraciones Flyway.
- **Órdenes con Kafka:** request-reply para los comandos y outbox para los eventos.
- **Pruebas:** unitarias y de componente con Testcontainers; el CI de los servicios en Java y Python exige
  80 % de cobertura.
- **Ramas:** `feature/*` → `preprod` → `main`. Solo `main` publica la imagen en GHCR.

## Levantarlo en local

Necesitas Docker con Compose y OpenSSL. Todos los repositorios van en la misma carpeta, y `b2b-infra` se
clona con el nombre `infra`.

```bash
for repo in app-web b2b-auth b2b-bff b2b-cct b2b-oms b2b-pim; do
  git clone "https://github.com/xcolima/$repo.git"
done
git clone https://github.com/xcolima/b2b-infra.git infra

cd infra
cp .env.example .env        # completa las contraseñas
../b2b-auth/dev-keys.sh     # clave de firma, una sola vez
docker compose --profile app up -d --build --wait
```

La web queda en http://localhost:8088. Si tu usuario de Linux no es el 1000, define `APP_UID` y `APP_GID`
en `.env`.

## Estado

El flujo completo funciona en local con Docker. Todavía no está desplegado en un servidor.
