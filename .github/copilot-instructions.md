---
applyTo: '**/src/main/*.java'
---

# Copilot repository instructions

## Repository summary

This repository is a Java 25, Gradle multi-module, Spring Boot/WebFlux microservice. The public HTTP API is reactive and documented through Swagger/OpenAPI.

## Required practices for coding agents

- For any Java/Spring/architecture code change, first use the local skill `.github/skills/organizational-clean-architecture/SKILL.md`. Treat it as the authoritative architecture checklist.
- For Reactor/WebFlux changes, also use the local skill `.github/skills/webflux-reactive-patterns/SKILL.md`.
- Preserve Clean Architecture boundaries: domain defines gateways; driven-adapters implement them; entry-points map HTTP DTOs to domain models; usecases never depend on WebFlux, Spring components, repositories, adapters, or HTTP DTOs.
- Prefer constructor injection with `private final` fields and Lombok `@RequiredArgsConstructor`. Avoid field injection and avoid annotating new use cases as Spring components unless the existing configuration requires it.
- Keep reactive flows non-blocking: no `.block()` in production code; use `flatMap` for async operations, `map` for pure transforms, `Mono.zip` for independent inputs, and `switchIfEmpty`/lazy `Mono.error` for business absences.
- DTO validation belongs in `reactive-web` with Jakarta Validation and `CustomValidator`; business validation belongs in `domain/usecase` or domain model.
- Mappers translate between layers and must not contain business rules or external calls.
- Do not introduce secrets, hardcoded credentials, broad Sonar suppressions, or rule downgrades.

## Naming and local conventions

- Usecases: `*UseCase` under `co.com.emegonza.usecase.<feature>`.
- Gateways commonly start with `I` and live under `co.com.emegonza.model.gateway...`.
- Domain models usually use `*Entity` and Lombok builders/data annotations where consistent with existing models.
- Entry-point classes usually use `Route*`, `IRoute*`, `*Handler`, `*Service`, `*Mapper`, `*Builder`, `*Request`, `*Response`, `*ResponseData`.
- Driven adapters use `*Adapter`; technical DTOs stay inside the adapter module.

## Common commands

Run commands from repository root and prefer targeted tasks before full builds:

```bash
./gradlew projects
./gradlew :model:compileJava
./gradlew :usecase:test
./gradlew :reactive-web:test
./gradle clean jacocoMergedReport build --full-stacktrace
./gradlew :app-service:bootRun
```

## Existing guidance files

Use these files to reduce exploration time:

- `README.md`: Swagger links and local runtime prerequisites.
- `settings.gradle`: module map and physical paths.
- `build.gradle`, `main.gradle`: versions, plugins, Sonar/Jacoco/Pitest, common dependencies and Gradle tasks.
- `.github/skills/organizational-clean-architecture/SKILL.md`: detailed local coding skill to apply before code changes.
- `.github/skills/webflux-reactive-patterns/SKILL.md`: guideline to write reactive code.

## Validation expectations

- Documentation-only changes do not require Gradle build.
- For code changes, run the narrowest relevant Gradle test/compile task first; avoid full project builds unless necessary or requested.
- Do not fix unrelated legacy issues unless the user explicitly asks.