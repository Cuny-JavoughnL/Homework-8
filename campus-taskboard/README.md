Campus Taskboard

Campus Taskboard is a lightweight Spring Boot application that demonstrates building a RESTful task management API and simple web UI for course projects. It includes a clear package layout, validation, a service layer, and an in-memory H2 database for development—making it ideal for learning Spring Boot fundamentals and rapid prototyping.

Key features

- RESTful CRUD API for tasks with input validation
- Service layer that separates business logic from controllers
- In-memory H2 database for quick local development
- Maven wrapper for reproducible builds and Java version control

Tech stack

- Java 21 (configured in `pom.xml`)
- Spring Boot 4.x
- Maven (wrapper included)
- Lombok for model boilerplate reduction

Quick start

- Ensure you have a JDK installed. This project is configured to use Java 21 in `pom.xml`.
- Build and run using the included Maven wrapper:

```powershell
.\\mvnw clean spring-boot:run
```

Tests
-----

Run the test suite with:

```powershell
.\\mvnw test
```

Project layout
--------------

- `src/main/java` — application sources
- `src/main/resources` — application configuration and templates
- `src/test/java` — unit and integration tests

- The repository includes a Maven wrapper at `.mvn/wrapper` and `mvnw`/`mvnw.cmd` for consistent builds.
If you want to upgrade the project's Java runtime, edit the `java.version` property in `pom.xml` and rebuild.

