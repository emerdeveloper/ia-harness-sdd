# Entry-Point Layer Reference

Use this reference when creating or modifying external inputs such as WebFlux routes, handlers, request/response DTOs, validators, context builders, response builders, and HTTP error mapping.

## Responsibility

Entry-points adapt external input into the domain. They own protocol concerns and must not own critical business rules.

Typical responsibilities:

- Define routes or controllers according to the project style.
- Read external requests and headers.
- Validate technical contracts.
- Build request context from transport metadata.
- Map DTOs to domain entities.
- Invoke use cases or thin entry-point services.
- Map domain results to response DTOs.
- Build protocol responses and delegate error handling.

## WebFlux Functional Pattern

Prefer the repository’s existing style. For functional WebFlux, the common flow is:

```text
Route -> Handler -> validate headers/body -> Mapper -> UseCase -> Mapper/Builder -> ServerResponse
```

Typical handler shape:

```java
public Mono<ServerResponse> doSomething(ServerRequest request) {
    return Mono.zip(
            contextBuilder.from(request).flatMap(customValidator::validate),
            request.bodyToMono(new ParameterizedTypeReference<Request<SomethingRequest>>() {})
                    .flatMap(customValidator::validate))
            .flatMap(tuple -> service.doSomething(tuple.getT1(), tuple.getT2()))
            .flatMap(responseBuilder::ok);
}
```

Adapt names and helpers to the repository. Do not copy helper names that do not exist.

## DTO Rules

HTTP DTOs belong in entry-point modules/packages only.

Common request pattern:

```text
Request<T>
└── data: List<T>
    └── T extends common request attributes when applicable
```

Rules:

- Put `Request`, request attributes, and specific `*Request`/`*Response` classes in entry-point model packages.
- Use Jakarta Validation annotations for external contract requirements.
- Use `@Valid` for nested objects/lists.
- Use validation groups when required fields differ by flow.
- Use Jackson/OpenAPI annotations only in entry-point DTOs.
- Do not place `@Configuration` on new DTOs even if legacy examples exist.
- Do not pass `Request<T>`, `ServerRequest`, `ServerResponse`, or specific HTTP DTOs to use cases.

## Validation Rules

Contract validation belongs in entry-points:

- Required headers.
- Required JSON fields.
- Regex/length/format checks for transport contract.
- Request body structure.
- Validation groups for authenticated/non-authenticated flows.

Business validation belongs in usecase/domain:

- Customer eligibility.
- User existence.
- Channel status.
- Transaction or credential rules.
- Business error selection.

## Mappers and Builders

- Entry-point mappers translate HTTP DTOs to domain models and domain models to response DTOs.
- Builders create protocol responses such as `ServerResponse` or envelope bodies.
- Mappers/builders must not call repositories, WebClient, secrets, SDKs, or event buses.
- Mappers must not decide business outcomes.

## Entry-Point Services

Some projects use a service between handler and use case. Keep it thin:

Allowed:

- Logging coordination.
- Building exchange/context metadata.
- Reading route-level properties.
- Calling mappers and one or more use cases.
- Triggering infrastructure-level events if the project convention allows it.

Not allowed:

- Critical business rules.
- Direct Mongo/REST/AWS/Rabbit calls.
- Provider DTO manipulation beyond mapping boundaries.

## Gotchas

- **Handlers are protocol adapters, not business services** — keep business intent in use cases.
- **Validation annotations do not belong in domain entities** — they describe an external contract.
- **Do not return persistence or provider DTOs to clients** — map to response DTOs.

## Entry-Point Checklist

```text
[ ] Route/controller uses the project’s existing entry-point style.
[ ] Headers/context and body are validated before domain mapping.
[ ] DTOs stay in entry-point packages.
[ ] Mappers convert DTOs to domain models before invoking use cases.
[ ] Handler/service does not access repositories or external clients directly.
[ ] ServerResponse/protocol output is built outside domain/usecase.
```

