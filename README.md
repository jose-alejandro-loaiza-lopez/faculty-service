# Faculty Service

[**English**](README.md) | [Español](README.es.md)

> Spring Boot microservice for managing university faculties.

[![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-6DB33F?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)

## Overview

A Spring Boot microservice for managing university faculties. It exposes a REST API with CRUD operations, pagination, validation and PostgreSQL persistence. The project was built as a backend learning exercise and is structured with controllers, services, repositories and entities.

## Features

- Create, read, update and delete faculties.
- Paginated listing of faculties.
- Validation for the faculty name and dean identifier.
- Spring Data JPA persistence with PostgreSQL.
- Docker Compose support for local execution.
- Sample data loaded from `import.sql`.

## Tech Stack

- Java 21
- Spring Boot
- Spring Data JPA
- PostgreSQL
- Docker

## API

Base URL: `/api/v1/facultad-service`

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/facultads` | List all faculties |
| GET | `/facultad/page/{page}` | Paginated list |
| GET | `/facultads/{id}` | Get a faculty by ID |
| POST | `/facultads` | Create a faculty |
| PUT | `/facultads` | Update a faculty |
| DELETE | `/facultads` | Delete a faculty |

## Getting Started

### Requirements

- Java 21
- Maven
- PostgreSQL or Docker

### Run locally

```bash
./mvnw spring-boot:run
```

### Run with Docker Compose

```bash
docker compose up --build
```

### Tests

```bash
./mvnw test
```

## Author

**José Alejandro Loaiza López**

- GitHub: [@jose-alejandro-loaiza-lopez](https://github.com/jose-alejandro-loaiza-lopez)
- University: Universidad Central del Valle del Cauca (UCEVA)

## License

This project is shared for academic and portfolio purposes. No license file is currently included.
