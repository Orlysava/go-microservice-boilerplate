# Go Microservice Boilerplate

Production-ready microservice starter in Go.

## Features
- gRPC + REST endpoints
- Structured logging (slog)
- Health check & readiness probes
- Graceful shutdown
- Docker multi-stage build

## Run
```bash
go run cmd/server/main.go
docker build -t myservice .
```
