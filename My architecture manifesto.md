# My manifesto as a software architect
The maturing process of a software architect is the process of forming her **core belief** about software engineering and building the **framework** to guide her architecture thinking.

## Core Belief:
Fast and high quality software release can be achieved by modular design and adhere to modern engineering practice

## Thinking Framework:

### Architecture and design:
#### Goal:
- Modularity (manage complexity, set clear boundary, allow fast delivery)
- Handle changes well
  - type of change:
    - infrastructure changes( platform portability)
    - business needs
    - technology stack, framework, tools
#### Toolbox:
- Domain Driven Design
- Event Driven Architecture
- Modular Monolith
- Microservices
- Cloud Native application/12 factor app
- Hexagonal Architecture
- Transitional architecture

### Modern software engineering best practice:
#### Goal:
- Deliver value fast
#### Best Practice:
- Agile methodology
- Self-tested code(TDD, Hexagonal Architecture)
- CI/CD
- Small batch
- Fast feedback loop

### Infrastructure:
- IaC: infrastructure as software, version controlled, reproducible, immutable
- Industry is shifting from IaC to Platform Engineering (golden path)
- Cloud based operational model:
  - Take advantage of ready-to-use managed services
  - FinOps

### AI adoption
- RAG
- Agentic Engineer
- Agent

### Generic subsystem:
#### Security:
- Shift security left in SDLC (static and dynamic code analysis, dependency scanning, secret scanning)
- Identity and Access Management
- Encryption and Credential Management
- SSO
#### Reliability:
- Availability: resilience pattern
#### Observability:
- Structured logging
- Metrics: system metrics and business oriented metrics
- Distributed tracing: openTelemetry for interoperability
#### Messaging system
- Non-destructive read
- Consumer offsets
- Replayability
### Governance and Standard
- Standardize and govern what matters
- Governance by tools
- Inception 

### Data and Analytics

