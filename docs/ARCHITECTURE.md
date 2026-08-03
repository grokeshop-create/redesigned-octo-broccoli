# Architecture Overview

This file gives a high-level architecture diagram for the project using Mermaid. It shows the main components and their interactions (frontend, API, database, storage, CI/CD, monitoring, and background workers).

```mermaid
flowchart LR
  %% Users and clients
  Browser["Browser\n(Web / Mobile)"]
  Mobile["Mobile App\n(WebView / Native)"]

  %% Edge / delivery
  Browser -->|HTTPS| CDN["CDN\n(optional)"]
  Mobile -->|HTTPS| CDN

  %% Frontend
  CDN --> Frontend["Frontend\n(React / Static assets)"]

  %% API and services
  Frontend -->|REST / GraphQL| API["API Server\n(Node / Express / Fastify)"]
  API --> Auth["Auth Service\n(OAuth / JWT)"]
  API --> DB["Database\n(Postgres)"]
  API --> Storage["Object Storage\n(S3 / MinIO)"]
  API -->|enqueue| Queue["Queue\n(RabbitMQ / SQS)"]

  %% Background workers
  Queue --> Worker["Worker\n(Background jobs / CRON)"]
  Worker --> DB
  Worker --> Storage

  %% CI/CD and repo
  Repo["Repository\n(grokeshop-create/redesigned-octo-broccoli)"]
  CI["CI/CD\n(GitHub Actions)"]
  Repo --> CI
  CI -->|build / test / deploy| Frontend
  CI -->|build / test / deploy| API

  %% Observability
  API --> Monitoring["Monitoring\n(Prometheus / Grafana)"]
  Frontend --> Monitoring
  API --> Logging["Logging\n(ELK / Loki)"]
  Frontend --> Logging

  style Repo fill:#f9f,stroke:#333,stroke-width:1px
  style CI fill:#ffd,stroke:#333,stroke-width:1px
  style DB fill:#ffe,stroke:#333,stroke-width:1px
  style Storage fill:#efe,stroke:#333,stroke-width:1px
  style Monitoring fill:#eef,stroke:#333,stroke-width:1px
  style Logging fill:#fee,stroke:#333,stroke-width:1px
```

Notes
- Replace the example technologies with the ones actually used by the project.
- If you want the diagram added elsewhere (different filename or directory) or want extra detail (network, auth flows, secrets), tell me where and I'll update it.
