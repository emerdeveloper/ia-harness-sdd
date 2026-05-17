# Domain Model Layer Reference

Use this reference when creating or modifying entities, value objects, gateways, common domain models, domain constants, business errors, or domain exceptions.

## Responsibility

The domain model layer owns the language and concepts of the business. It must be independent from replaceable technology.

It may contain:

- Domain entities and value objects.
- Common business models and context objects.
- Gateway interfaces required by business flows.
- Domain events contracts.
- Business and technical exception types used by the domain boundary.
- Error enums/messages and domain constants.
- Domain helper methods that do not depend on frameworks.

## Absolute Prohibitions

Do not add these to domain model code:

```text
Spring annotations: @Component, @Service, @Configuration, @Repository
WebFlux types: ServerRequest, ServerResponse, RouterFunction
HTTP DTOs: Request, Response, controller/handler models
Persistence details: @Document, @Entity, ReactiveMongoTemplate, Query, Document
Serialization/contract annotations: Jackson or Jakarta Validation for external contracts
External SDKs: AWS, Rabbit, WebClient, JWT libraries, provider DTOs
Concrete adapters or repositories
```

## Gateways

Define gateways in domain using business language. Infrastructure implements them.

```java
public interface CustomerGateway {
    Mono<CustomerEntity> findById(CustomerId customerId);
}
```

Gateway methods may return `Mono<T>` or `Flux<T>` when the project is reactive end-to-end. Keep method names business-oriented; avoid names tied to HTTP verbs, collections, SDKs, or tables unless the business concept requires it.

## Entities and Value Objects

- Use names that express business concepts, often with `*Entity` when that is the project convention.
- Use Lombok consistently with existing models (`@Builder`, `@Data`, `@Getter`, `@Setter`) but do not let setters break important invariants.
- If a new rule belongs inherently to a concept, prefer behavior on the entity/value object instead of scattering it in adapters or handlers.
- If existing models are anemic, improve behavior only when it clarifies the change and does not break serialization/mapping conventions.

## Errors

- Use domain exceptions for business failures and technical exceptions for infrastructure failures exposed at the boundary.
- Centralize error codes/messages in existing enums/resolvers when available.
- In reactive code, create errors lazily from use cases or adapters:

```java
Mono.error(() -> new BusinessException(code, description))
```

## Constants

- Reuse existing constants for error codes, regex names, headers, and domain literals.
- Do not duplicate magic strings already defined in the domain or entry-point helper constants.
- Keep technical endpoint URLs, timeouts, secrets, collection names, and SDK configuration outside domain.

## Gotchas

- **A DTO that arrives from HTTP is not a domain model** — map it before invoking a use case.
- **A database document is not a domain entity** — map persistence DTOs inside driven-adapters.
- **A gateway is a domain port, not an adapter interface** — define what the business needs, not how a provider is called.

## Domain Model Checklist

```text
[ ] The package belongs to the domain/model module or equivalent inner layer.
[ ] No framework, HTTP, persistence, or SDK import was introduced.
[ ] External dependencies are represented as gateway interfaces.
[ ] Domain errors use existing exception/message conventions.
[ ] New behavior expresses a business concept rather than a technical operation.
```

