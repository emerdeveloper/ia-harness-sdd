# Base Project Implementing Clean Architecture

## Tech stack and build facts

- Java `25`
- Gradle wrapper uses Gradle `9.4.1`.
- Spring Boot `4.0.5`, Spring WebFlux/Reactor.
- Dependency versions are centralized mostly in root `build.gradle` and `main.gradle`;

## Project Structure

```bash
   📦NameProject
   ┣ 📂applications
   ┃ ┗ 📂app-service
   ┃ ┃ ┣ 📂src
   ┃ ┃ ┃ ┣ 📂main
   ┃ ┃ ┃ ┃ ┣ 📂java
   ┃ ┃ ┃ ┃ ┃ ┗ 📂[package]
   ┃ ┃ ┃ ┃ ┃ ┃ ┣ 📂config
   ┃ ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜[configs and beans]
   ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📜MainApplication.java
   ┃ ┃ ┃ ┃ ┗ 📂resources
   ┃ ┃ ┃ ┃ ┃ ┣ 📜[properties]
   ┃ ┃ ┃ ┗ 📂test
   ┃ ┃ ┃ ┃ ┗ 📂java
   ┃ ┃ ┃ ┃ ┃ ┗ 📂[package]
   ┃ ┃ ┗ 📜build.gradle
   ┣ 📂deployment
   ┃ ┣ 📜[Dockerfile, Pipelines as a code]
   ┣ 📂domain
   ┃ ┣ 📂model
   ┃ ┃ ┣ 📂src
   ┃ ┃ ┃ ┣ 📂main
   ┃ ┃ ┃ ┃ ┗ 📂java
   ┃ ┃ ┃ ┃ ┃ ┗ 📂[package]
   ┃ ┃ ┃ ┗ 📂test
   ┃ ┃ ┃ ┃ ┗ 📂java
   ┃ ┃ ┃ ┃ ┃ ┗ 📂[package]
   ┃ ┃ ┗ 📜build.gradle
   ┃ ┗ 📂usecase
   ┃ ┃ ┣ 📂src
   ┃ ┃ ┃ ┣ 📂main
   ┃ ┃ ┃ ┃ ┗ 📂java
   ┃ ┃ ┃ ┃ ┃ ┗ 📂[package]
   ┃ ┃ ┃ ┗ 📂test
   ┃ ┃ ┃ ┃ ┗ 📂java
   ┃ ┃ ┃ ┃ ┃ ┗ 📂[package]
   ┃ ┃ ┃ ┃ ┃ ┃ ┗ 📂usecase
   ┃ ┃ ┗ 📜build.gradle
   ┣ 📂infrastructure
   ┃ ┣ 📂driven-adapters
   ┃ ┣ 📂entry-points
   ┃ ┗ 📂helpers
   ┣ 📜.gitignore
   ┣ 📜build.gradle
   ┣ 📜gradle.properties
   ┣ 📜lombok.config
   ┣ 📜main.gradle
   ┣ 📜README.md
   ┗ 📜settings.gradle
   ```
- `applications/app-service`: Spring Boot entry point (`co.com.emegonza.MainApplication`), app assembly, use case scanning/configuration.
- `domain/model`: domain entities, common models, gateways/interfaces, events contracts, exceptions, error messages, domain constants/properties. Keep this free of Spring/WebFlux/Jackson/Jakarta Validation/persistence details.
- `domain/usecase`: business orchestration. Depends on `model` only; classes end with `UseCase` and are discovered by Spring from app configuration.
- `infrastructure/entry-points/reactive-web`: functional WebFlux routes, handlers, DTO requests/responses, validation, context builders, response builders, mappers, HTTP error handling.
- `infrastructure/driven-adapters/*`: technical implementations for REST, Mongo, event bus, JWT, RSA encryption, and secrets. Adapters implement domain gateways and map technical DTOs to domain entities.
- `infrastructure/helpers/log`: shared logging helpers.
- `deployment/` contains deployment/acceptance-test assets; do not include it in regular code analysis unless requested.