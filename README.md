# r2dbcpg [![Build Status](https://travis-ci.org/daggerok/r2dbcpg.svg?branch=master)](https://travis-ci.org/daggerok/r2dbcpg)
## Build and run

Requires JDK 8 (Kotlin 1.3, Spring Boot 2.x milestone era); the Maven wrapper is included, no local Maven needed. Build and tests need no database.

```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 1.8)   # macOS; on Linux point it to any JDK 8
./mvnw -B package                                   # build and test, no database needed
```

To run the app you need Postgres on localhost:5432 (Docker required), see "getting started" below.

CI: GitHub Actions, [ci.yml](.github/workflows/ci.yml), builds with JDK 8.

Spring Boot Webflux R2DBC Postgres Flyway Maven example.

## getting started

```bash
./mvnw docker:start

./mvnw process-resources flyway:migrate

./mvnw
java -jar target/*-SNAPSHOT.jar
http :8080/employees name=ololo salary=123
http :8080/employees

./mvnw docker:stop
```

NOTE: _This project has been based on [GitHub: daggerok/main-starter](https://github.com/daggerok/main-starter)_
