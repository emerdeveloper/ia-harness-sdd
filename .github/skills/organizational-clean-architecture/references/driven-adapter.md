# Driven-Adapter Layer Reference

Use this reference when creating or modifying infrastructure implementations for REST clients, Mongo/repositories, event bus, secrets, JWT, encryption, external SDKs, file systems, or provider integrations.

## Responsibility

Driven-adapters implement domain gateways and encapsulate replaceable technology. They translate between technical models and domain models.

Typical responsibilities:

- Implement gateway interfaces from domain/model.
- Own external clients such as `WebClient`, SDKs, repositories, templates, publishers, or crypto libraries.
- Define provider-specific request/response DTOs.
- Map domain models to provider DTOs and provider DTOs back to domain models.
- Load technical properties such as URLs, timeouts, scopes, collection names, queues, and feature flags.
- Translate provider errors into domain/business/technical exceptions.

## General Adapter Rules

```text
Every driven-adapter must implement or support a domain gateway.
Technical DTOs stay inside the adapter module/package.
Provider classes and SDK types do not leak into domain/usecase.
Adapters may use Spring annotations because they are outer-layer components.
Dependencies are injected by constructor.
```

Typical shape:

```java
@Component
@RequiredArgsConstructor
public class CustomerRestAdapter implements CustomerGateway {
    private final WebClient webClient;
    private final CustomerRestMapper mapper;
    private final CustomerRestProperties properties;

    @Override
    public Mono<CustomerEntity> findCustomer(CustomerQueryEntity query) {
        return webClient.post()
                .uri(properties.getFindCustomerUri())
                .bodyValue(mapper.toRequest(query))
                .retrieve()
                .bodyToMono(CustomerResponseDto.class)
                .map(mapper::toDomain);
    }
}
```

## REST Adapters

- Use configured clients (`WebClient` or project client factory), not ad hoc clients inside use cases.
- Keep provider headers, URLs, scopes, auth details, and timeouts in adapter configuration/properties.
- Use `onStatus`, exception mappers, or centralized handlers to translate HTTP errors.
- Use `timeout` when the project has timeout properties for the integration.
- Never expose provider DTOs to usecases.

## Mongo/Persistence Adapters

- Implement repository gateways from domain.
- Keep persistence DTOs/documents separate from domain entities.
- Keep `ReactiveMongoTemplate`, repository interfaces, queries, updates, and collection names inside the adapter.
- Use mappers for persistence DTO <-> domain entity.
- Translate missing records according to business meaning; absence can be `Mono.empty()` or a domain error depending on the gateway contract.

## Event Adapters

- Implement domain event publisher gateways.
- Encapsulate event bus libraries and routing configuration.
- Keep technical event envelopes inside adapter/infrastructure packages.
- Do not let use cases publish with SDK/event-bus classes directly.

## Secret/JWT/Encryption Adapters

- Expose technical utilities through domain gateways when business flows need them.
- Keep secrets, keys, client ids, certificates, algorithms, and SDK configuration outside domain/usecase.
- Convert library exceptions into project technical/business exceptions.
- Never hardcode credentials or private keys.

## Mappers

- Adapter mappers translate domain <-> provider/persistence technical DTOs.
- Use `@UtilityClass` for stateless static helpers or `@Component` with constructor injection when dependencies are required.
- Do not make business decisions in adapter mappers.

## Gotchas

- **An adapter interface is not enough if it lives in infrastructure** — the abstraction used by use cases must live in domain/model.
- **Provider error formats are technical details** — translate them before returning to domain/usecase.
- **Do not put fallback mocks in business logic** — isolate mocks/fallback URLs according to project convention and configuration.

## Driven-Adapter Checklist

```text
[ ] Adapter implements a domain gateway.
[ ] Technical DTOs, SDKs, clients, and properties stay in infrastructure.
[ ] Domain models are mapped at the boundary.
[ ] External errors are translated consistently.
[ ] Secrets and credentials are not hardcoded.
[ ] Adapter uses constructor injection and typed properties.
```

