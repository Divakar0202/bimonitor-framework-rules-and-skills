# BiMonitor Framework — Cursor Rules & Skills

Cursor IDE rules (`.mdc`) and development skills (`SKILL.md`) for the **BiMonitor Framework** shared library (`com.navis.framework`).

## Usage

Clone this repo alongside your bimonitor-framework workspace, or add it as a Cursor rules source:

```
.cursor/
├── rules/
│   └── framework-rules.mdc   # Coding conventions, contracts, initialization order
└── skills/
    └── SKILL.md              # Step-by-step recipes for common tasks
```

## What's Included

**Rules** — Project identity, package structure (40 packages, 124 classes), critical contracts (DO NOT BREAK), initialization order, REST endpoints, multi-tenancy, entity base classes, exception types, Kafka infrastructure, publishing/versioning, code standards.

**Skills** — Add abstract base classes, add exception types, add Kafka message processors, add BeanInitializationService, add MultiTenantInitializationService, modify REST controller, add enums, publish new framework version, add multi-tenant file initialization, extend consumer factory.

## Target Repository

- **Repo:** BiMonitor Framework (shared library JAR consumed by all BI consumers)
- **Stack:** Java 17, Spring Boot 3.3.3 (BOM only), Gradle, published to Nexus
- **Consumers:** bimonitor, bi-consumer, analytics
- **Note:** Changes here impact ALL downstream consumers. `bootJar` is disabled — publishes as plain library JAR.
