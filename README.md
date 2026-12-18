<img src="./assets/header.svg" width="820" alt="Khang Vỹ Huỳnh, backend engineer, 1+ years of experience" />

Backend engineer working at the intersection of distributed systems and cloud-native infrastructure. I care about how systems behave under failure, how services coordinate, and what it takes to make infrastructure reliable at scale.

[Email](mailto:vykhanghuynh@gmail.com) · [LinkedIn](https://linkedin.com/in/YOUR_HANDLE) · [Facebook](https://facebook.com/anh.n.huynh.1) · [Instagram](https://instagram.com/anh.1.v)

## go-velox

**[go-velox](https://github.com/Vyzz1/go-velox)** is a distributed rate limiter as a service, written in Go. Four services: gateway, limiter engine, config service, and a UDP gossip agent for peer discovery.

<img src="./assets/ratelimit-flow.svg" width="820" alt="go-velox request path: client, api-gateway, limiter-engine, Redis Cluster, with an allow or 429 decision returned to the client" />

- **Atomic decisions.** Each limit check runs as one Lua script against a 6-node Redis Cluster (3 masters, 3 replicas).
- **Hot-reloaded rules.** Tenant rules live in etcd and reach the engine without a restart.
- **Stack:** Go, gRPC, Redis Cluster, etcd, Helm.

## Stack

| | |
|---|---|
| Languages | Go, Java, TypeScript |
| Backend | Spring Boot, Gin, gRPC, Express |
| Data | PostgreSQL, Redis, etcd, MongoDB, Flyway |
| Async | RabbitMQ, Spring Batch, transactional outbox |
| Infra | Docker, Kubernetes, ArgoCD |
| Observability | OpenTelemetry, Prometheus, Grafana, Jaeger |
| Frontend | React, Next.js, Tailwind, shadcn/ui |
