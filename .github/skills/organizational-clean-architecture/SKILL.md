---
name: organizational-clean-architecture
description: 'Guidance for generating, modifying, and reviewing Java/Spring Boot Clean Architecture microservices. Use when adding use cases, domain models, gateways, entry-points, driven adapters, DTOs, validation, Spring Boot configuration, Lombok injection, WebFlux/Reactor flows, Mongo/REST/event integrations, or when deciding where code belongs across application, domain, usecase, entry-point, and infrastructure layers.'
license: MIT
---

# Organizational Clean Architecture Skill

Use this skill to keep Java/Spring Boot microservices aligned with organization-level Clean Architecture while preserving the concrete implementation style commonly used in reactive, multi-module services.

## When to Use This Skill

- Creating or modifying Java/Spring Boot code in a layered Clean Architecture service.
- Adding a REST/WebFlux endpoint, handler, request/response DTO, mapper, validator, use case, domain entity, gateway, adapter, or Spring configuration.
- Deciding whether logic belongs in `application`, `domain/model`, `domain/usecase`, `entry-point`, or `driven-adapter`.
- Reviewing whether DTOs, framework imports, SDK classes, repositories, or adapters are leaking into domain/usecase code.
- Working with reactive flows (`Mono`, `Flux`, `WebClient`, reactive Mongo, event publishers) where architecture and non-blocking behavior both matter.

## Relationship with Other Skills

- If the task involves Reactor/WebFlux (`Mono`, `Flux`, `WebClient`, `RouterFunction`, non-blocking error handling), also apply the global `webflux-reactive-patterns` skill when available.
- If source code is created or modified, also apply the local `sonarqube-static-analysis` skill after changes: analyze only files touched by the assistant by default and iterate on findings.
- This skill owns architecture placement and dependency rules. Reactive and Sonar skills complement it; they do not override Clean Architecture boundaries.

## Core Decision Flow

Before writing code, answer these questions internally:

```text
1. Is the change business policy, application orchestration, external input, external output, or application assembly?
2. Which layer owns that responsibility?
3. Does the domain need a new gateway or can an existing one be reused?
4. Are HTTP DTOs, persistence DTOs, SDK classes, or framework APIs crossing into domain/usecase?
5. Are dependencies injected by constructor rather than instantiated directly?
6. Are contract validations separated from business validations?
7. Is the reactive flow non-blocking, lazy, and composed without manual subscribe/block?
8. Can the external technology change without changing business rules?
```

Use existing package structure and naming conventions first. If local style conflicts with a prohibition in this skill, follow the prohibition and explain the deviation.

## Architecture Map

```text
application / app-service
  -> bootstraps Spring Boot and assembles dependencies

entry-point
  -> receives external input, validates contracts, maps DTOs, invokes use cases

domain/usecase
  -> orchestrates business flows using domain entities and gateways

domain/model
  -> owns business concepts, entities, gateway interfaces, domain errors

driven-adapter
  -> implements gateways and encapsulates external technology
```

Dependency direction must point inward:

```text
application -> entry-point / driven-adapter / usecase / model
entry-point -> usecase / model
driven-adapter -> model
usecase -> model
model -> no outer layer
```

## Layer References

Read only the reference files needed for the current change:

- [Application layer](./references/application.md) — Spring Boot bootstrap, use case registration, properties, and dependency assembly.
- [Domain model layer](./references/domain-model.md) — entities, value objects, gateways, errors, constants, and framework prohibitions.
- [Domain use case layer](./references/domain-usecase.md) — orchestration, gateway dependencies, business validation, and reactive use case rules.
- [Entry-point layer](./references/entry-point.md) — WebFlux routes, handlers, DTO wrappers, validation groups, mappers, and responses.
- [Driven-adapter layer](./references/driven-adapter.md) — REST, Mongo, events, secrets, JWT, RSA, technical DTOs, properties, and error translation.
- [Checklists and prohibitions](./references/checklists-and-prohibitions.md) — mandatory rules, anti-patterns, final review checklist, and troubleshooting.

## Required Coding Practices

- Keep business rules in `domain/model` or `domain/usecase`, never in controllers/handlers/adapters/mappers.
- Define external needs as gateway interfaces in `domain/model`; implement them in driven-adapters.
- Keep domain/usecase free of Spring, WebFlux, Jackson, Jakarta Validation, persistence annotations, SDKs, repositories, and HTTP DTOs.
- Use constructor injection with `private final` fields; prefer Lombok `@RequiredArgsConstructor` in Spring-managed outer-layer classes.
- Keep use cases framework-free and named `*UseCase`; register them through application configuration or the repository’s existing scanning convention.
- Keep DTO validation in entry-points with Jakarta Validation and project validators; keep business validation in domain/usecase.
- Keep mappers pure: translate shapes only, no business decisions and no external calls.
- Keep reactive production flows non-blocking: no `.block()`, no use-case `subscribe()`, and prefer lazy `Mono.error(() -> ...)`.

## Gotchas

- **Never pass external DTOs into use cases** — it couples business flows to HTTP/API contracts and makes contract changes break domain behavior.
- **Never implement an external integration directly in a use case** — define or reuse a domain gateway and implement the technology in a driven-adapter.
- **Never annotate domain models as Spring/persistence/web objects** — framework annotations make the domain depend on replaceable details.
- **Do not copy legacy deviations into new code** — if old code uses field injection, `@Configuration` on DTOs, or manual `subscribe()`, treat it as legacy unless explicitly required.
- **Do not fix Sonar findings by violating architecture** — find a solution that satisfies rule intent and layer boundaries, or report the conflict.

## Troubleshooting

| Issue | Solution |
|---|---|
| Unsure where a class belongs | Decide by responsibility: business concept -> domain/model; flow orchestration -> usecase; HTTP input/output -> entry-point; external system -> driven-adapter; bootstrap/wiring -> application. |
| A use case needs REST/Mongo/Rabbit/AWS/JWT/RSA | Add or reuse a domain gateway, inject it into the use case, and implement the concrete call in a driven-adapter. |
| DTO validation is needed | Put Jakarta Validation annotations in entry-point DTOs and invoke the project validator before mapping to domain. |
| Business absence/error is found in a reactive flow | Use `switchIfEmpty` or validation logic in domain/usecase returning lazy domain exceptions. |
| A mapper starts making decisions | Move business decisions to domain/usecase; keep mapper as field/shape translation only. |
| A reactive fix suggests `.block()` | Do not block; compose with `flatMap`, `map`, `zip`, `then`, or appropriate Reactor operators. |

## Final Review Checklist

Before finishing a code change:

```text
[ ] The new/changed class is in the correct layer.
[ ] Dependency direction still points inward.
[ ] Domain/usecase has no framework, HTTP DTO, persistence, SDK, or adapter imports.
[ ] Any external integration goes through a domain gateway and driven-adapter implementation.
[ ] DTOs and technical models stay outside domain/usecase.
[ ] Contract validation and business validation are in their correct layers.
[ ] Dependencies are constructor-injected; no new field injection.
[ ] Reactive code is non-blocking and avoids manual subscribe in usecases.
[ ] Mappers do not contain business rules or external calls.
[ ] Changed source files were analyzed with SonarQube for IDE when available.
```
