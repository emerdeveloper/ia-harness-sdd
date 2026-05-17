# Checklists and Prohibitions Reference

Use this reference before finishing a code change or when reviewing an implementation for architecture violations.

## Mandatory Rules

```text
Business rules must stay in domain/model or domain/usecase.
Domain defines gateways; infrastructure implements gateways.
Use cases depend on abstractions, not concrete adapters.
External DTOs and technical models must be mapped at boundaries.
Spring and technology details belong to application/infrastructure, not domain/usecase.
Dependencies are injected by constructor.
Reactive flows must remain non-blocking.
```

## Absolute Prohibitions

```text
[PROHIBITED] Import Spring/WebFlux/Jackson/Jakarta Validation/persistence/SDK APIs in domain/model.
[PROHIBITED] Import handlers/routes/controllers/adapters/repositories/WebClient/Mongo/AWS/Rabbit in domain/usecase.
[PROHIBITED] Pass ServerRequest, ServerResponse, Request<T>, Response<T>, or HTTP DTOs into a use case.
[PROHIBITED] Return provider DTOs, persistence DTOs, or ServerResponse from a use case.
[PROHIBITED] Instantiate concrete adapters inside domain/usecase.
[PROHIBITED] Put business rules in handlers, routes, adapters, repositories, or mappers.
[PROHIBITED] Add framework annotations to domain entities or gateways.
[PROHIBITED] Add @Configuration to new DTOs.
[PROHIBITED] Use field injection in new code.
[PROHIBITED] Use .block() in production reactive code.
[PROHIBITED] Call subscribe() inside use cases.
[PROHIBITED] Hardcode secrets, credentials, private keys, or tokens.
[PROHIBITED] Suppress Sonar rules broadly to hide architecture or quality issues.
```

## Placement Decision Table

| If the code answers... | Put it in... |
|---|---|
| What concept/rule exists in the business? | `domain/model` |
| What application flow is orchestrated? | `domain/usecase` |
| How does an HTTP/request/event enter? | `entry-point` |
| How is an external system called? | `driven-adapter` |
| How are dependencies assembled or app bootstrapped? | `application` |
| How are two layer models translated? | Mapper at the boundary between those layers |

## Naming Conventions

Use existing project naming first. Common conventions:

- Use cases: `*UseCase`.
- Gateways: `*Gateway` or project convention such as `I*`.
- Domain models: `*Entity` when used by the repository.
- Entry-points: `Route*`, `IRoute*`, `*Handler`, `*Service`, `*Request`, `*Response`, `*ResponseData`.
- Mappers/builders: `*Mapper`, `*Builder`.
- Driven-adapters: `*Adapter`.
- Technical DTOs: `*DTO`, `*Request`, `*Response` inside adapter packages only.

## Validation Checklist by Layer

### Domain/model

```text
[ ] Contains business concepts, gateway interfaces, domain errors, or domain constants.
[ ] No framework or SDK imports.
[ ] External capabilities are represented as domain gateways.
```

### Domain/usecase

```text
[ ] Orchestrates a business flow.
[ ] Depends only on domain models/gateways and allowed helper code.
[ ] Receives/returns domain models.
[ ] No HTTP, persistence, SDK, or Spring dependency.
```

### Entry-point

```text
[ ] Validates external contract before domain mapping.
[ ] Maps request DTOs to domain models.
[ ] Invokes use cases and maps domain result to response DTOs.
[ ] Does not call external systems directly unless explicitly part of entry infrastructure.
```

### Driven-adapter

```text
[ ] Implements a domain gateway.
[ ] Encapsulates provider/client/repository/SDK details.
[ ] Maps technical DTOs to/from domain.
[ ] Translates technical errors.
```

### Application

```text
[ ] Bootstraps app and wires dependencies.
[ ] Contains technical configuration only.
[ ] Does not implement business decisions.
```

## Reactive Review Checklist

```text
[ ] No .block() in production code.
[ ] No subscribe() in use cases.
[ ] flatMap is used for async Mono-returning operations.
[ ] map is used for pure transformations.
[ ] Mono.zip is used for independent inputs when appropriate.
[ ] switchIfEmpty translates business absence where needed.
[ ] Mono.error uses lazy exception creation where possible.
[ ] Blocking APIs are isolated or replaced in reactive pipelines.
```

## Common Anti-Patterns and Fixes

| Anti-pattern | Fix |
|---|---|
| Use case imports `WebClient` | Define a domain gateway and implement a REST adapter. |
| Domain entity has `@Document` or `@JsonProperty` | Move persistence/serialization annotations to technical DTOs and map. |
| Handler validates business eligibility | Move eligibility rule to usecase/domain and keep handler contract validation only. |
| Mapper calls a repository or client | Move external call to usecase via gateway or adapter implementation. |
| Adapter returns provider response DTO to usecase | Map provider DTO to domain entity inside adapter. |
| New dependency injected with `@Autowired` field | Use constructor injection and `private final`. |
| Sonar issue suppressed globally | Fix the code locally or document a narrow, justified exception with approval. |

## Final Acceptance Checklist

```text
[ ] The change preserves inward dependency direction.
[ ] The domain remains framework-free.
[ ] Use cases express business flow and depend on gateways.
[ ] Infrastructure remains replaceable.
[ ] DTOs and technical models are mapped at boundaries.
[ ] Validations are in the correct layer.
[ ] Dependencies use constructor injection.
[ ] Reactive code is non-blocking.
[ ] Existing naming/package conventions are followed.
[ ] Source-code changes were validated with targeted tests and SonarQube for IDE when available.
```

