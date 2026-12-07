<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/assets/banner-light.svg">
    <img src=".github/assets/banner-dark.svg" width="100%" alt="Microservices Part 1: a request travels from the client through the gateway and orders to inventory.">
  </picture>
</p>

A small e-commerce backend split into microservices with Spring Cloud. An API gateway checks JWTs, a config server supplies each service's settings from a Git repository, Eureka handles discovery, and an order service calls an inventory service with a circuit breaker and a rate limiter.

![Java](https://img.shields.io/badge/Java-21-3A1020?logo=openjdk&logoColor=5CE1E6)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.5.6-3A1020?logo=springboot&logoColor=5CE1E6)
![Spring Cloud](https://img.shields.io/badge/Spring_Cloud-Gateway_Config_Eureka-3A1020?logo=spring&logoColor=FFD6A5)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-3A1020?logo=postgresql&logoColor=FFD6A5)
![Zipkin](https://img.shields.io/badge/Zipkin-tracing-3A1020?logoColor=FFD6A5)

## Architecture

```mermaid
flowchart LR
    C["Client"] -->|"/orders/**, /inventory/**"| GW["api-gateway :8080<br/>JWT filter, logging filters"]
    GW -->|lb://ORDER-SERVICE| OS["order-service :6969<br/>context /orders"]
    GW -->|lb://inventory-service| IS["inventory-service :6968<br/>context /inventory"]
    OS -->|"OpenFeign<br/>circuit breaker + rate limiter"| IS
    IS -.->|"OpenFeign"| OS
    OS --- ODB[("orderService<br/>PostgreSQL")]
    IS --- IDB[("inventoryService<br/>PostgreSQL")]

    CFG["config-server :8888<br/>reads a Git config repo"] -.->|settings at start-up, refresh at runtime| GW
    CFG -.-> OS
    CFG -.-> IS
    EU["discovery-service :8761<br/>Eureka"] -.- GW
    EU -.- OS
    EU -.- IS
    Z["Zipkin :9411"] -.- OS
```

Solid arrows are requests. Dotted arrows are configuration, registration and tracing.

## Services

| Service | Port | What it does |
|---|---|---|
| `discovery-service` | 8761 | Eureka server |
| `config-server` | 8888 | Spring Cloud Config server backed by a Git repository |
| `api-gateway` | 8080 | Routes `/orders/**` and `/inventory/**`, validates JWTs, logs requests |
| `order-service` | 6969 | Orders under `/orders/core`: `GET /helloOrders`, `POST /create-order`, `GET /`, `GET /{id}` |
| `inventory-service` | 6968 | Products under `/inventory/products`: `GET /`, `GET /{id}`, `GET /fetchOrder`, `PUT /reduce-stocks` |

## What it demonstrates

- **Gateway filters.** A custom `Authentication` filter reads the `Authorization` header and validates the JWT. `GlobalLoggingFilter` logs every request and `LoggingOrdersFilter` logs order routes.
- **Centralised config.** Each service imports its settings from the config server (`spring.config.import`). Beans marked `@RefreshScope` pick up changed values without a restart.
- **Fault tolerance.** `order-service` calls inventory through OpenFeign and wraps the call in a Resilience4j circuit breaker (`inventoryCircuitBreaker`) and rate limiter (`inventoryRateLimiter`), with a fallback method. A retry (`inventoryRetry`) is configured but commented out.
- **Tracing.** The gateway, order and inventory services use Micrometer tracing with the Zipkin reporter, sampled at 100% (set in the shared config).
- **Database per service.** Order and inventory each use their own PostgreSQL database.

## Run it locally

You need JDK 21, PostgreSQL, a Zipkin server (optional) and access to the Git config repository.

1. The config server reads its settings from the Git repository named in `config-server/src/main/resources/application.yml`. That repository holds one file per service (`api-gateway.yml`, `order-service.properties`, `inventory-service.properties` and a shared `application.yml`). Provide your own repository, then set the `USERNAME` and password variables that the file references.
2. Create the PostgreSQL databases `orderService` and `inventoryService`.
3. Start the services in this order, each in its own terminal:

```bash
cd discovery-service  && ./mvnw spring-boot:run   # 1. Eureka on :8761
cd config-server      && ./mvnw spring-boot:run   # 2. Config on :8888
cd inventory-service  && ./mvnw spring-boot:run   # 3
cd order-service      && ./mvnw spring-boot:run   # 4
cd api-gateway        && ./mvnw spring-boot:run   # 5
```

Open <http://localhost:8761> to see the registered services.

## Known issues

- The config server's own Eureka client points at port `8766`, while the discovery service runs on `8761`. Change one of them if you want the config server to register.
- The gateway route for orders lists an `Authorization` filter with allowed roles. Only the `Authentication` filter is implemented in this repository.
- The services use different Spring Cloud versions (2025.0.0 for gateway, config and discovery; 2023.0.3 for order and inventory).

## Project structure

```
api-gateway/        Spring Cloud Gateway, JWT service, custom filters
config-server/      Config server
discovery-service/  Eureka server
order-service/      orders, Feign client, Resilience4j
inventory-service/  products and stock
```

## Author

**Shaik Nayeem Basha**, Associate Software Engineer.
[GitHub](https://github.com/Nayeemshaik29) · [LinkedIn](https://www.linkedin.com/in/nayeem-shaik29/)
