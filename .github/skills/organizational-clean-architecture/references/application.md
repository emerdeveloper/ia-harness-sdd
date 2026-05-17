# Application Layer Reference

Use this reference when creating or modifying application bootstrap, dependency assembly, Spring Boot configuration, or typed properties.

## Responsibility

The application layer is the outermost layer. It starts the process, assembles concrete dependencies, enables framework configuration, and wires driven-adapters into use cases.

Typical responsibilities:

- Main Spring Boot application class.
- Technical configuration classes.
- Bean assembly and component scanning.
- Registration of use cases when the project does not annotate them as Spring components.
- Configuration properties and framework integration.
- Runtime bootstrap concerns only.

## Rules

```text
The application layer may depend on domain, usecase, entry-point, and driven-adapter modules.
Business rules do not belong in application configuration.
Use cases should stay framework-free unless the project has an explicit convention that says otherwise.
Concrete adapters are wired here or by Spring component scanning in infrastructure.
```

## Dependency Injection

Prefer constructor injection and immutable dependencies:

```java
@Configuration
public class UseCaseConfig {
    @Bean
    public RegisterCustomerUseCase registerCustomerUseCase(
            CustomerGateway customerGateway,
            NotificationGateway notificationGateway
    ) {
        return new RegisterCustomerUseCase(customerGateway, notificationGateway);
    }
}
```

If the repository uses controlled scanning for use cases, preserve that convention:

```java
@Configuration
@ComponentScan(
        basePackages = "com.example.usecase",
        includeFilters = @ComponentScan.Filter(type = FilterType.REGEX, pattern = "^.+UseCase$"),
        useDefaultFilters = false
)
public class UseCasesConfig {
}
```

## Spring Boot Guidelines

Use Spring Boot for:

- `@SpringBootApplication`.
- `@Configuration` and `@Bean` definitions.
- `@ConfigurationProperties` and property registration.
- Technical framework setup such as WebClient, Mongo, event bus, AWS clients, OpenAPI, metrics, or error handling.

Do not use Spring Boot in the application layer to:

- Express business rules.
- Transform HTTP DTOs into domain models.
- Execute persistence or external API calls.
- Hide domain dependency violations.

## Properties

- Group technical configuration with typed `@ConfigurationProperties` classes.
- Keep secrets and credentials outside source code.
- Use gateways such as secret managers to access sensitive values from business flows.
- Do not pass raw framework `Environment` or property sources into use cases.

## Gotchas

- **Do not instantiate adapters inside use cases** — application/Spring assembly provides implementations through constructor injection.
- **Do not put route or handler logic in application config** — entry-points own external input and HTTP responses.
- **Do not add business branches to bean factories** — move business decisions to domain/usecase.

## Application Checklist

```text
[ ] The main class exists only in the application layer.
[ ] Configuration classes only assemble technical dependencies.
[ ] Use cases are framework-free or follow the repository’s explicit scanning convention.
[ ] Properties are typed and externalized.
[ ] No business rule was added to bootstrap/configuration code.
```

