## Service topology

- **Developer Portal** (`portal`)
  - React + TypeScript frontend.
  - Provides API registration, proxy management, analytics dashboards, and developer self-service.
  - Communicates with the Control Plane API.

- **Control Plane** (`services/control-plane`)
  - Spring Boot service exposing `/api/v1`.
  - Handles OAS registration, proxy lifecycle, API key management, analytics ingestion, and configuration persistence.

- **Gateway** (`services/gateway`)
  - Spring Cloud Gateway.
  - Implements dynamic request routing, API key authentication, rate limiting, and proxy execution.
  - Uses Redis for policy state and sliding window rate limiting.

- **Mock Server** (`services/mock-server`)
  - Spring Boot service that generates mock responses using OAS definitions.
  - Can serve inline mock requests or proxy-based mock endpoints.