# spring-boot-app

Minimal Spring Boot project for the GitHub Actions + Docker CI/CD tutorial.

## Requirements
- Java 21
- Maven (or use the included Maven wrapper if you add one)

## Run
```bash
mvn spring-boot:run
```
Open: http://localhost:8081/api/welcome

## Test and package
```bash
mvn test
mvn package
```
The executable JAR is created under `target/`.
