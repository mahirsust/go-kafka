# Go Kafka Project

This project demonstrates a simple Kafka producer and consumer setup using Go and Docker.

## Project Structure

- `producer/producer.go`: Go Kafka producer that sends messages to a Kafka topic.
- `worker/worker.go`: Go Kafka consumer that reads messages from a Kafka topic.
- `docker-compose.yml`: Docker Compose file to run Kafka and Zookeeper services.
- `go.mod`, `go.sum`: Go module files for dependency management.

## Prerequisites
- Docker & Docker Compose
- Go (>=1.18 recommended)

## Setup & Usage

### 1. Start Kafka and Zookeeper
```sh
# In the project root directory
docker-compose up -d
```

### 2. Run the Producer
```sh
go run producer/producer.go
```

### 3. Run the Consumer (Worker)
```sh
go run worker/worker.go
```

### 4. Send a Test Message (if you have an API server)
```sh
curl --location --request POST "http://localhost:3000/api/v1/comments" --header "Content-Type: application/json" --data-raw '{ "text":"message 1" }'
```

## Kafka Configuration
- Kafka is exposed on `localhost:29092`.
- Zookeeper is exposed on `localhost:22181`.
- The default topic used is `comments`.

## Troubleshooting
- If the consumer or producer cannot connect, ensure Kafka is running and accessible at `localhost:29092`.
- Check Docker logs for Kafka errors:
  ```sh
  docker-compose logs kafka
  ```
- Make sure ports are not blocked by firewall or used by other services.

## License
MIT
