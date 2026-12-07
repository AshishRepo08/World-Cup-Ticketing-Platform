# FIFA World Cup Ticket Platform

A microservices-based ticketing platform for FIFA World Cup matches, built with Java 21 and Spring Boot. The project demonstrates match scheduling, ticket inventory reservation, order placement, Apache Kafka event delivery, and email notifications through Mailpit.

## Architecture

```mermaid
flowchart LR
    Client[Client]
    Gateway[API Gateway :9000]
    Schedule[Match Schedule Service :8080]
    Inventory[Inventory Service :8082]
    Order[Order Service :9001]
    Mongo[(MongoDB :27017)]
    InventoryDB[(MySQL :3316)]
    OrderDB[(MySQL :3307)]
    Kafka[(Kafka :9092)]
    Mailpit[Mailpit :8025]
    Notification[Notification Service :8083]

    Client --> Gateway
    Gateway --> Schedule
    Gateway --> Order
    Schedule --> Mongo
    Inventory --> InventoryDB
    Order --> Inventory
    Order --> OrderDB
    Order -->|order-placed event| Kafka
    Kafka --> Notification
    Notification -->|SMTP| Mailpit
```

![System design](Design.png)

## Services

| Service | Responsibility | Port | Database |
|---|---|---:|---|
| API Gateway | Routes requests and provides circuit breaker fallbacks | `9000` | - |
| Match Schedule Service | Creates and lists FIFA match schedules | `8080` | MongoDB |
| Inventory Service | Tracks match inventory and reserves tickets | `8082` | MySQL |
| Order Service | Validates, reserves, saves, and publishes orders | `9001` | MySQL |
| Notification Service | Consumes order events and sends confirmation email | `8083` | - |

## Technology Stack

- Java 21
- Spring Boot 4.1
- Spring Cloud Gateway MVC
- Spring Data JPA / Hibernate
- Spring Data MongoDB
- Apache Kafka
- Resilience4j
- Micrometer tracing with OTLP
- MySQL 8.3
- MongoDB 7.0
- Mailpit
- Maven Wrapper
- Docker Compose

## Prerequisites

- JDK 21
- Docker Desktop or Docker Engine
- Maven is optional because each service includes `mvnw.cmd`
- Ports `9000`, `9001`, `8080`, `8082`, `8083`, `27017`, `3316`, `3307`, `9092`, `8085`, `8086`, `1025`, and `8025` available

## Run Locally

### 1. Start infrastructure

Start the match schedule MongoDB:

```powershell
cd .\fifaWorldCup_MatchScheduleService
docker compose up -d
```

Start the inventory MySQL:

```powershell
cd ..\fifaWorldCup_InventoryService
docker compose up -d
```

Start the order MySQL and Kafka stack:

```powershell
cd ..\fifaWorldCup_OrderService
docker compose up -d
```

Start Mailpit:

```powershell
docker run --name ticket-mailpit -d -p 1025:1025 -p 8025:8025 axllent/mailpit
```

Open Mailpit at `http://localhost:8025` and Kafka UI at `http://localhost:8086`.

### 2. Configure the order database

The order Docker Compose configuration sets:

- Host: `localhost`
- Port: `3307`
- Database: `ticket_order_service_db`
- Username: `root`
- Password: `mysql`

Set `spring.datasource.password=mysql` in `fifaWorldCup_OrderService/src/main/resources/application.properties` to match the Docker Compose credentials, or update both values consistently if you use different credentials.

The inventory service is already configured for MySQL at `localhost:3316` with database `ticket_inventory_service_db`.

### 3. Start the Spring applications

Open one terminal for each service and run:

```powershell
cd .\fifaWorldCup_MatchScheduleService
.\mvnw.cmd spring-boot:run
```

```powershell
cd .\fifaWorldCup_InventoryService
.\mvnw.cmd spring-boot:run
```

```powershell
cd .\fifaWorldCup_OrderService
.\mvnw.cmd spring-boot:run
```

```powershell
cd .\fifaWorldCup_NotificationService
.\mvnw.cmd spring-boot:run
```

```powershell
cd .\fifaWorldCup_api_gateway
.\mvnw.cmd spring-boot:run
```

## API Endpoints

### Match Schedule Service

Direct context path: `http://localhost:8080/schedule`

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/schedule/fifa-world-cup/hello` | Health-style welcome message |
| `POST` | `/schedule/fifa-world-cup` | Create a match |
| `GET` | `/schedule/fifa-world-cup` | List all matches |

Example:

```json
POST /schedule/fifa-world-cup
{
  "name": "Group Stage",
  "firstTeam": "Spain",
  "secondTeam": "Saudi Arabia",
  "group": "A",
  "price": 1000
}
```

### Inventory Service

Context root: `http://localhost:8082`

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/inventory/welcome` | Welcome message |
| `GET` | `/inventory?skuCode={sku}&ticketsNeeded={quantity}` | Check stock |
| `POST` | `/inventory/reserve` | Reserve tickets |
| `POST` | `/inventory/create` | Create inventory for a match |
| `GET` | `/inventory/all` | List inventory |

Create inventory:

```json
POST /inventory/create
{
  "skuCode": "Spain vs Saudi Arabia",
  "totalTickets": 100
}
```

Reserve tickets:

```json
POST /inventory/reserve
{
  "skuCode": "Spain vs Saudi Arabia",
  "ticketsNeeded": 2
}
```

### Order Service

Direct context path: `http://localhost:9001/order`

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/order` | Welcome message |
| `POST` | `/order/new` | Place an order |

Example:

```json
POST /order/new
{
  "skuCode": "Spain vs Saudi Arabia",
  "price": 1000,
  "quantity": 2,
  "userDetails": {
    "email": "customer@example.com",
    "firstName": "Alex",
    "lastName": "Morgan"
  }
}
```

### API Gateway

Gateway base URL: `http://localhost:9000/buytickets`

| External path | Routed service |
|---|---|
| `/buytickets/schedule/**` | Match Schedule Service |
| `/buytickets/order/**` | Order Service |

The gateway includes Resilience4j circuit breaker fallbacks and routes unavailable dependencies to HTTP `503`.

## Order Flow

1. The Order Service receives a validated order request.
2. It calls the Inventory Service to reserve the requested tickets.
3. The order is persisted in MySQL.
4. An `OrderPlacedEvent` is published to the `order-placed` Kafka topic.
5. The Notification Service consumes the event.
6. Mailpit captures the confirmation email at `http://localhost:8025`.

The inventory reservation and order creation require coordination: once tickets are reserved, a MySQL order is saved and the Kafka event is published.

## Swagger UI

When enabled by the service dependencies, API documentation is available at:

| Service | Swagger UI |
|---|---|
| Match Schedule | `http://localhost:8080/schedule/swagger-ui.html` |
| Inventory | `http://localhost:8082/swagger-ui.html` |
| Order | `http://localhost:9001/order/swagger-ui.html` |

OpenAPI JSON is also exposed at each service's `/api-docs` path.

## Tests

Run the tests for all services from the repository root:

```powershell
Get-ChildItem -Directory -Filter "fifaWorldCup_*" | ForEach-Object {
  if (Test-Path (Join-Path $_.FullName "pom.xml")) {
    Push-Location $_.FullName
    .\mvnw.cmd test
    Pop-Location
  }
}
```

## Planned Improvements

- Concurrency-safe inventory reservation with optimistic or pessimistic locking
- Dead-letter topic handling for failed notifications
- Saga pattern for coordinated inventory and order operations
- Additional notification retry and failure handling
- Broader mapper and DTO adoption across services
