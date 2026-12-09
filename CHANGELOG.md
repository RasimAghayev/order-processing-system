# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Initial template structure with multi-stack order processing support
- Community health files (CODE_OF_CONDUCT, CONTRIBUTING, SECURITY, SUPPORT)
- Generic CI workflow with validation
- Comprehensive README with order processing feature overview

### Security
- Added SECURITY.md with vulnerability reporting process

## [1.0.0] - 2024-01-15

### Added
- Go order template (Saga, CQRS, Event Sourcing, Outbox)
- Java order template (Spring Boot 3, Axon, Kafka)
- Python order template (FastAPI, Faust, Kafka)
- Node.js order template (Fastify, KafkaJS, CQRS)
- Rust order template (Axum, RDkafka) - Beta
- Kubernetes manifests with Kustomize overlays
- Helm charts for all stacks
- Docker multi-stage builds
- GitHub Actions CI/CD pipelines with security scanning
- Dependabot configuration for all stacks
- OpenTelemetry instrumentation
- Prometheus metrics and Grafana dashboards
- OpenAPI 3.0 specifications
- Architecture Decision Records (ADRs)
- Operational runbooks
- Developer guide
- Dev container configurations
- Makefile with cross-stack commands
- Template validation and testing
- Order lifecycle management
- Inventory reservation/allocation
- Payment integration
- Event-driven architecture (Kafka, RabbitMQ, NATS)
- Saga orchestrator
- Outbox pattern for reliability
- CQRS read models
- Comprehensive audit logging

### Security
- Non-root containers, read-only root filesystem, dropped capabilities
- Security scanning in CI
- SBOM generation
- OPA policy examples
- Secret detection

---

## Release Notes Template

### [Version] - YYYY-MM-DD

#### Added
- New features

#### Changed
- Changes in existing functionality

#### Deprecated
- Soon-to-be removed features

#### Removed
- Removed features

#### Fixed
- Bug fixes

#### Security
- Vulnerability fixes