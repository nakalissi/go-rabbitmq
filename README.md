# Go + RabbitMQ Microservice – Order Processing System

This project is a microservice-based backend application written in **Go**, integrating with **RabbitMQ** for message-based communication and using **SQLite** as the database. It demonstrates a simplified order flow through asynchronous processing.

## Technologies Used

- **Go (Golang)** – Backend language
- **RabbitMQ** – Message broker for decoupled communication
- **SQLite** – Lightweight SQL database
- **Docker & Docker Compose** – Containerized development and deployment
- **Gin or net/http** – (depending on implementation, update if Gin is used)

## Project Structure

```
go-rabbitmq/
├── Dockerfile                  # Builds the Go app into a container
├── docker-compose.yaml         # Sets up RabbitMQ and the Go services
├── db.sqlite3                  # SQLite database file
├── db.sql                      # SQL script for DB initialization
├── go.mod / go.sum             # Go module dependencies
├── cmd/
│   ├── api/
│   │   ├── main.go             # REST API service – receives orders
│   │   └── api                 # Handler or controller
│   └── order/
│       └── main.go             # Order processor – consumes RabbitMQ queue

````

## Architecture

This project includes two microservices:

- `api` service:
  - Exposes HTTP endpoints to receive order requests.
  - Publishes messages to a RabbitMQ queue.

- `order` service:
  - Subscribes to the RabbitMQ queue.
  - Processes the orders (e.g., stores in SQLite).

## Getting Started

### 1. Prerequisites

- Docker + Docker Compose
- Go 1.19+ (optional, for local development)

### 2. Running with Docker

```bash
docker-compose up --build
````

RabbitMQ will be available at: [http://localhost:15672](http://localhost:15672)
(Default user: `guest`, password: `guest`)

API will run at: [http://localhost:8080](http://localhost:8080)

### 3. Example Request

```bash
curl -X POST http://localhost:8080/order \
     -H "Content-Type: application/json" \
     -d '{"product": "burger", "quantity": 2}'
```

## Testing the Flow

1. Make a POST request to `/order`
2. The API service publishes a message to the queue
3. The order service (consumer) picks it up and processes it
4. The result is stored in `db.sqlite3`

## Environment Configuration

All services are configured inside `docker-compose.yaml`. You can adjust environment variables, ports, and RabbitMQ setup if needed.

## Improvements

* Add JWT authentication
* Replace SQLite with PostgreSQL or MySQL
* Add retry and dead-letter logic for failed messages
* Implement logging with structured logs
* Add metrics with Prometheus and Grafana

## License

MIT License. See `LICENSE` for details.

## Author

Developed by [Daniel Calissi Nakatate](https://github.com/nakalissi)

> This project serves as a learning and demonstration tool for microservice communication using RabbitMQ in Go.

```
