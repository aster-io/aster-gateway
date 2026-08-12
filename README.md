# Aster Gateway

A cloud-native OpenTelemetry gateway written in Go.

Aster is an open-source telemetry infrastructure project focused on
routing, processing, and scaling observability data in distributed
environments.

## Status

🚧 Early development

Aster is currently under active development. APIs and architecture
may change.

## Vision

Aster aims to provide a programmable telemetry data plane for
cloud-native systems.

Applications send telemetry to Aster using OpenTelemetry protocols.
Aster can then process, route, buffer, and forward telemetry to
different backends.

## Goals

- High-throughput telemetry ingestion
- Configurable routing
- Sampling and filtering
- Kafka-based buffering
- Kubernetes-native deployment
- Horizontal scaling
- OpenTelemetry-native observability
- Prometheus metrics
- Multi-tenant telemetry processing

## Architecture
```
Applications
    ↓
OpenTelemetry
    ↓
Aster Gateway
    ↓
Aster Router
    ↓
Kafka / Telemetry Backends
```
## Technology

- Go
- OpenTelemetry
- Kafka
- Kubernetes
- Prometheus
- Grafana
- Docker

## Contributing

Contributions, ideas, documentation improvements, and bug reports
are welcome.

See CONTRIBUTING.md for development guidelines.

## License

Apache-2.0
