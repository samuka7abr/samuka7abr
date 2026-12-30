# larica

An event-driven food delivery platform built in Go, with an orchestrated saga, fault-tolerant order processing and live driver tracking.

[![Tech stack](https://skillicons.dev/icons?i=go,kafka,postgres,redis,docker,prometheus,grafana,githubactions)](https://skillicons.dev)

## Architecture

Apache Kafka is the event backbone. The Order service owns the saga and is the only service that changes an order's status. Every stage of the order lifecycle is coordinated through asynchronous commands and events; price quotes use synchronous gRPC.

```mermaid
flowchart LR
    customer["Customer / Web app"]

    subgraph CORE["Order orchestration"]
        order["Order Service<br/>HTTP API · Saga coordinator"]
    end

    kafka[["Apache Kafka<br/>Commands · Events · Lifecycle"]]

    subgraph DOMAIN["Domain services"]
        payment["Payment<br/>Charge / Refund"]
        restaurant["Restaurant<br/>Menu / Accept / Reject"]
        delivery["Delivery<br/>Driver assignment / Tracking"]
        notification["Notification<br/>Order updates"]
    end

    subgraph LIVE["Real-time tracking"]
        drivers["Driver simulator"]
        redis[("Redis<br/>Driver positions")]
        realtime["Real-time gateway<br/>Web app / SSE"]
    end

    customer -->|HTTP: orders| order
    customer -->|HTTP: menus| restaurant
    order -->|gRPC: price quote| restaurant

    order -->|Saga commands and events| kafka
    kafka -->|Payment, restaurant and delivery replies| order
    kafka <-->|Payment commands / results| payment
    kafka <-->|Restaurant commands / decisions| restaurant
    kafka <-->|Delivery commands / updates| delivery
    kafka -->|Lifecycle events| notification
    kafka -->|Order status events| realtime

    drivers <-->|gRPC stream| delivery
    delivery -->|Position updates| redis
    redis -->|Driver positions| realtime
    realtime -->|SSE: status and location| customer

    classDef backbone fill:#172554,stroke:#60a5fa,color:#ffffff,stroke-width:3px
    classDef orchestrator fill:#164e63,stroke:#22d3ee,color:#ffffff,stroke-width:2px
    classDef service fill:#334155,stroke:#94a3b8,color:#ffffff
    classDef tracking fill:#134e4a,stroke:#2dd4bf,color:#ffffff

    class kafka backbone
    class order orchestrator
    class payment,restaurant,delivery,notification service
    class drivers,redis,realtime tracking
```

### Order lifecycle

Order created → Payment charged → Restaurant accepts → Driver assigned → Pickup → Delivery completed.

If the order fails or is cancelled after payment, the saga coordinates compensation and issues a refund.

### Reliability

- **Transactional outbox:** state changes and events are committed together; a relay publishes events to Kafka in order.
- **Idempotent consumers:** duplicate deliveries cannot repeat a charge, refund or other committed side effect.
- **Database per service:** isolated PostgreSQL databases and credentials.
- **Resilience:** saga deadlines, compensation and recovery from service or broker outages.
- **Observability:** OpenTelemetry traces span the entire order lifecycle, with correlated logs and Prometheus metrics, Grafana dashboards and Tempo traces.

## Web app

Mobile-first restaurant ordering, cart and live delivery tracking, built with plain HTML, CSS, JavaScript and Leaflet. Order and driver updates are streamed over SSE.

| Cart | On the way |
| :---: | :---: |
| <img src="docs/images/web-cart.png" alt="Cart and delivery address" width="280"> | <img src="docs/images/web-tracking.png" alt="Live driver tracking" width="280"> |

### Widescreen

![Live order tracking on a desktop screen](docs/images/web-tracking-desktop.png)

## Real-time dashboard

Driver-to-customer latency, active connections, position updates, assignment time and stuck orders. Open the dashboard at <http://localhost:3000/d/larica-realtime>.

![Real-time tracking dashboard](docs/images/dashboard-realtime.png)

## Performance

Local benchmark on a 4 CPU / 16 GiB machine running the load generator, Kafka, PostgreSQL and all services via Docker Compose.

| Orders/s | Drivers | p95 `POST /orders` | Errors | Within limits |
| ---: | ---: | ---: | ---: | :---: |
| 10 | 300 | 8 ms | 0% | Yes |
| 25 | 750 | 13 ms | 0% | Yes |
| 50 | 1,500 | 24 ms | 0% | Yes |
| 100 | 3,000 | 51 ms | 0% | No |

At 100 orders/s, the saturated machine could not generate 10% of the requested orders.

With 3 orders/s and up to 5,000 connected drivers, all measured limits were met, with p99 driver-to-stream latency at or below 100 ms (excluding the network to the client).

These are local results, not production benchmarks. Reproduce them with `make load`.

## Demo

<p align="center">
  <img src="docs/images/demo.gif" alt="An order progressing from checkout to delivery with live driver tracking" width="300">
  <br>
  <sub>Local demo with simulated drivers and accelerated travel time.</sub>
</p>

## Run locally

Requires Go 1.27 and Docker Compose.

```sh
make up      # Start the platform
make demo    # Create and follow an order
make down    # Stop the platform
```

Grafana: <http://localhost:3000> · Menus API: <http://localhost:8081/restaurants> · `make clean` removes local data.

## Testing and failure recovery

```sh
make lint test   # Linters and integration tests
make web-test    # Web app tests
make e2e         # End-to-end tests
make chaos       # Failure injection and invariant checks
make load        # Performance benchmarks
```

Use `make proto` and `make sqlc` to regenerate contracts and queries, or `make help` for other commands.

Chaos tests inject service, network, Kafka, PostgreSQL and Redis failures, then verify that no order is lost, no charge is duplicated, each cancelled charge is refunded once and no order remains stuck.

Payments, restaurant responses, drivers and notifications are simulated. This is a study project focused on the application and distributed-system behavior, not production infrastructure.
