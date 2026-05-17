# Domain Use Case Layer Reference

Use this reference when creating or modifying business orchestration classes, application validations, or flows that coordinate domain entities and gateways.

## Responsibility

Use cases express the intent of an application flow. They coordinate domain models and gateway interfaces while remaining independent from external technologies.

A use case may:

- Orchestrate a business workflow.
- Call one or more domain gateways.
- Apply business/application validations.
- Compose reactive operations.
- Build or transform domain entities.
- Return domain models or domain results.

A use case must not:

- Receive HTTP request/response DTOs.
- Return `ServerResponse` or transport-specific DTOs.
- Import Spring, WebFlux server APIs, repositories, adapters, SDK clients, or persistence classes.
- Instantiate concrete adapters.
- Read technical properties directly from Spring `Environment`.

## Naming and Construction

- Name use case classes with the `*UseCase` suffix.
- Place them in the usecase module/package for the feature.
- Receive all dependencies through constructor injection.
- Prefer `private final` fields and Lombok `@RequiredArgsConstructor` where consistent with the project.
- Do not annotate new use cases with `@Service` or `@Component` unless the repository explicitly requires that pattern.

```java
@RequiredArgsConstructor
public class RegisterCustomerUseCase {
    private final CustomerGateway customerGateway;
    private final NotificationGateway notificationGateway;

    public Mono<CustomerEntity> execute(CustomerEntity customer) {
        return customerGateway.save(customer)
                .flatMap(saved -> notificationGateway.notifyRegistration(saved).thenReturn(saved));
    }
}
```

## Validation Placement

Business/application validation belongs here when it is independent from a specific HTTP contract.

Use cases should validate facts such as:

- User or account existence.
- Channel or feature status.
- Business eligibility.
- Domain preconditions.
- Cross-gateway consistency.

Contract validation does not belong here:

- Required JSON fields.
- Header format.
- Regex for HTTP request fields.
- OpenAPI documentation annotations.

## Reactive Rules

- Return `Mono<T>`/`Flux<T>` when collaborating with reactive gateways.
- Use `flatMap` for async operations returning `Mono`.
- Use `map` for pure synchronous transformations.
- Use `Mono.zip` when independent values can be obtained in parallel.
- Use `switchIfEmpty` to translate missing business data into domain errors.
- Use `then`, `thenReturn`, or `thenMany` for sequencing when previous result is not needed.
- Do not call `.block()`.
- Do not call `subscribe()` inside use cases.

```java
return repository.findUser(request.documentId())
        .switchIfEmpty(Mono.error(() -> new BusinessException("USER_NOT_FOUND", "User not found")))
        .flatMap(user -> validator.validate(user, request))
        .then(gateway.execute(request));
```

## Gateway Collaboration

- Depend on gateway interfaces from domain/model.
- If a needed external capability does not exist, add a new gateway in domain/model first.
- Keep provider-specific names, headers, endpoints, timeouts, and DTOs inside the driven-adapter.
- Let adapters translate technical errors; let use cases decide business interpretation.

## Gotchas

- **A service class in an entry-point is not a use case** — it may coordinate logs/mapping/properties, but business decisions must be here or in domain entities.
- **Do not pass technical properties through use cases unless they are modeled as domain input** — prefer typed configuration in adapters or application assembly.
- **Do not catch all errors and return empty results** — absence and failure should preserve business meaning.

## Use Case Checklist

```text
[ ] Class name ends with UseCase.
[ ] Dependencies are constructor-injected gateway abstractions.
[ ] Inputs and outputs are domain models, not HTTP/adapters DTOs.
[ ] No Spring/WebFlux/persistence/SDK imports were introduced.
[ ] Business rules are explicit and testable.
[ ] Reactive flow is non-blocking and has lazy error creation.
```

