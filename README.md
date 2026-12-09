# Order Processing System Template

A production-ready order processing system template for rapid project initialization. This template provides a solid foundation for building scalable, event-driven order management services with industry best practices.

## Features

- **Multi-language Support**: Templates for Go, Java, Python, Node.js, and Rust
- **Order Lifecycle**: Create, validate, process, fulfill, cancel, return, refund
- **Event-Driven**: Kafka, RabbitMQ, NATS, EventBridge integration
- **Patterns**: Saga, CQRS, Event Sourcing, Outbox pattern
- **Inventory**: Reservation, allocation, backorder, multi-warehouse
- **Payments**: Integration with payment gateway template
- **Notifications**: Integration with notification service template
- **Cloud-Native Ready**: Docker, Kubernetes, and Helm configurations
- **Observability Built-in**: Logging, metrics, tracing, audit logs
- **CI/CD Pipeline**: GitHub Actions with test, build, security scan, and deploy stages
- **Developer Experience**: Makefile, dev containers, and local tooling

## Quick Start

### Using as a Template

1. Click **"Use this template"** on GitHub
2. Choose your target stack:
   - `go-orders` - Go with event-driven architecture
   - `java-orders` - Java 21 with Spring Boot 3, Axon
   - `python-orders` - Python 3.11 with FastAPI, Faust
   - `node-orders` - Node.js 20 with Fastify, KafkaJS
   - `rust-orders` - Rust with Axum, RDkafka
3. Clone your new repository
4. Follow stack-specific README

### Local Development

```bash
# Clone the template
git clone https://github.com/RasimAghayev/order-processing-system.git my-order-service
cd my-order-service

# Choose your stack (example: Go)
cp -r templates/go-orders/* .

# Install dependencies
make deps

# Run locally with Docker Compose
docker-compose up -d

# Run tests
make test
```

## Project Structure

```
order-processing-system/
├── .github/
│   ├── workflows/          # CI/CD pipelines
│   ├── ISSUE_TEMPLATE/     # Issue templates
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── dependabot.yml      # Dependency updates
├── templates/
│   ├── go-orders/          # Go template
│   ├── java-orders/        # Java/Spring Boot template
│   ├── python-orders/      # Python/FastAPI template
│   ├── node-orders/        # Node.js/Fastify template
│   └── rust-orders/        # Rust/Axum template
├── kubernetes/             # K8s manifests (base + overlays)
├── docker/                 # Dockerfiles and compose
├── docs/
│   ├── architecture/       # ADRs and diagrams
│   ├── api/                # OpenAPI specs
│   └── runbooks/           # Operational procedures
├── Makefile                # Common development tasks
├── .devcontainer/          # VS Code dev container
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
├── SECURITY.md
├── SUPPORT.md
├── CHANGELOG.md
├── ACCESSIBILITY.md
└── CODEOWNERS
```

## Available Stacks

| Stack | Language | Framework | Messaging | Patterns | Status |
|-------|----------|-----------|-----------|----------|--------|
| Go | Go 1.22+ | Chi | Kafka, NATS | Saga, CQRS | ✅ Stable |
| Java | Java 21 | Spring Boot 3 | Kafka, RabbitMQ | Axon, Event Sourcing | ✅ Stable |
| Python | Python 3.11+ | FastAPI | Kafka, Redis Streams | Faust, Saga | ✅ Stable |
| Node.js | Node.js 20+ | Fastify | Kafka, RabbitMQ | CQRS, Outbox | ✅ Stable |
| Rust | Rust 1.75+ | Axum | Kafka, NATS | Event Sourcing | 🚧 Beta |

Each stack includes:
- Order CRUD with state machine
- Order validation and pricing
- Inventory reservation and allocation
- Payment integration (idempotent)
- Shipment tracking
- Return/refund processing
- Event publishing (Kafka/RabbitMQ/NATS)
- Saga orchestrator for distributed transactions
- Outbox pattern for reliability
- CQRS read models
- Comprehensive audit logging
- OpenAPI/Swagger documentation
- Complete test suite

## Order Features

### Order Lifecycle
- **Draft**: Cart to order conversion
- **Pending**: Awaiting payment/validation
- **Confirmed**: Payment received, inventory reserved
- **Processing**: Picking, packing
- **Shipped**: In transit with tracking
- **Delivered**: Completed
- **Cancelled**: Before fulfillment
- **Returned**: Customer return
- **Refunded**: Payment reversed

### Inventory Management
- **Reservation**: Soft hold with TTL
- **Allocation**: Hard commitment
- **Backorder**: Out-of-stock handling
- **Multi-warehouse**: Location-aware fulfillment
- **Replenishment**: Low stock alerts

### Event-Driven Architecture
- **Order Events**: Created, Updated, Cancelled, Shipped, Delivered
- **Payment Events**: Authorized, Captured, Refunded, Failed
- **Inventory Events**: Reserved, Allocated, Released, Backordered
- **Shipment Events**: Created, InTransit, Delivered, Exception
- **Idempotency**: Deduplication via event IDs

### Patterns
- **Saga**: Choreography or orchestration for distributed transactions
- **CQRS**: Separate read/write models for scalability
- **Event Sourcing**: Complete audit trail
- **Outbox**: Reliable event publishing

## Development Workflow

### Prerequisites

- Docker & Docker Compose
- Make
- Stack-specific tools (Go, Java, Python, Node.js, Rust)
- kubectl (for Kubernetes deployment)
- helm (for Helm charts)
- Message broker (Kafka, RabbitMQ, NATS)

### Common Commands

```bash
# Show all available commands
make help

# Install dependencies for all stacks
make deps-all

# Run tests for all stacks
make test-all

# Build Docker images for all stacks
make docker-build-all

# Lint all stacks
make lint-all

# Security scan
make security-scan

# Run database migrations
make migrate

# Generate documentation
make docs
```

## CI/CD Pipeline

The template includes a comprehensive GitHub Actions workflow:

1. **Validate** - Lint, format, security scan, secret detection
2. **Test** - Unit, integration, contract, chaos tests
3. **Build** - Multi-arch Docker images with SBOM
4. **Scan** - Vulnerability scanning (Trivy, Grype, Snyk)
5. **Deploy** - Staging and production deployments
6. **Release** - Automated semantic versioning

### Branch Strategy

- `main` - Protected, production-ready
- `develop` - Integration branch
- `feature/*` - Feature branches
- `release/*` - Release preparation
- `hotfix/*` - Emergency fixes

## Configuration

### Environment Variables

```bash
# Application
SERVICE_NAME=order-processing
ENVIRONMENT=development
LOG_LEVEL=debug

# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/orders_db
DATABASE_POOL_SIZE=20

# Redis (cache, sessions, idempotency)
REDIS_URL=redis://localhost:6379/0

# Message Broker (Kafka)
KAFKA_BROKERS=localhost:9092
KAFKA_CONSUMER_GROUP=orders-service
KAFKA_TOPICS=orders,payments,inventory,shipments

# Payment Service
PAYMENT_SERVICE_URL=http://payment-gateway:8080
PAYMENT_SERVICE_API_KEY=xxx

# Notification Service
NOTIFICATION_SERVICE_URL=http://notification-service:8080
NOTIFICATION_SERVICE_API_KEY=xxx

# Inventory Service
INVENTORY_SERVICE_URL=http://inventory:8080
INVENTORY_SERVICE_API_KEY=xxx

# Observability
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
PROMETHEUS_PORT=9090

# Features
ENABLE_SAGA=true
ENABLE_CQRS=true
ENABLE_OUTBOX=true
ENABLE_EVENT_SOURCING=false
```

## Deployment

### Docker Compose (Local)

```bash
docker-compose up -d
docker-compose logs -f order-service
docker-compose down
```

### Kubernetes

```bash
kubectl apply -k kubernetes/overlays/dev
kubectl apply -k kubernetes/overlays/prod
kubectl get pods -n orders
```

### Helm

```bash
helm install order-processing ./kubernetes/helm/order-processing \
  --namespace orders --create-namespace \
  --values ./kubernetes/helm/order-processing/values-dev.yaml
```

## Observability

### Metrics
- Order throughput (orders/min)
- State transition latency
- Error rates by type
- Saga completion/failure rates
- Inventory availability

### Logging
- Structured JSON logging
- Correlation IDs for distributed tracing
- Audit logging for all order mutations

### Tracing
- OpenTelemetry instrumentation
- Distributed tracing across services
- Custom spans for business operations

### Health Checks
- Liveness/Readiness/Startup probes
- Dependency health (DB, Redis, Kafka, external services)

## Security

- Non-root containers
- Read-only root filesystem
- Dropped capabilities
- Security scanning in CI
- Dependency scanning
- SBOM generation
- Secret detection
- PCI DSS considerations for order data

See [SECURITY.md](SECURITY.md) for vulnerability reporting.

## API Reference

### Order Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/orders` | Create order |
| GET | `/api/v1/orders/{id}` | Get order |
| GET | `/api/v1/orders` | List orders (paginated) |
| PATCH | `/api/v1/orders/{id}` | Update order |
| POST | `/api/v1/orders/{id}/cancel` | Cancel order |
| POST | `/api/v1/orders/{id}/return` | Initiate return |

### Webhook Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/webhooks/payment` | Payment status callbacks |
| POST | `/api/v1/webhooks/inventory` | Inventory status callbacks |
| POST | `/api/v1/webhooks/shipment` | Shipment status callbacks |

## Testing

```bash
make test-unit
make test-integration
make test-contract
make test-chaos
make test-load
make test-all
```

## Documentation

- **API**: OpenAPI 3.0 specs in `docs/api/`
- **Architecture**: ADRs in `docs/architecture/`
- **Operations**: Runbooks in `docs/runbooks/`
- **Developer Guide**: `docs/developer-guide.md`

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

MIT License - see [LICENSE](LICENSE).

## Support

See [SUPPORT.md](SUPPORT.md) for support options.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for release history.