# Aster Gateway Architecture

Aster Gateway is the entry point for telemetry entering the Aster platform.

Initial responsibilities:

1. Accept telemetry.
2. Validate requests.
3. Apply basic processing.
4. Forward telemetry to downstream systems.
5. Expose operational metrics.
6. Provide health and readiness endpoints.

The gateway is intentionally kept stateless.

Stateful processing will be introduced in downstream components.
```

                    ┌─────────────────────┐
                    │    Applications     │
                    │                     │
                    │  Go / Java / Python │
                    └──────────┬──────────┘
                               │
                               │ OTLP
                               ▼
                    ┌─────────────────────┐
                    │   Aster Gateway     │
                    │        Go           │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │   Aster Router      │
                    │                     │
                    │ sampling             │
                    │ filtering            │
                    │ enrichment           │
                    │ routing              │
                    └──────────┬──────────┘
                               │
                 ┌─────────────┼──────────────┐
                 ▼             ▼              ▼
              Kafka          Tempo           Loki
                 │
                 ▼
          Aster Workers
                 │
                 ▼
          Object Storage
```