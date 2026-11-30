# 🏥 HealthCare API

> REST API for clinic management, built with **Java 21, Spring Boot 3, Spring Security, JWT and PostgreSQL**.

![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.3.5-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white)
![Status](https://img.shields.io/badge/status-in_development-yellow)

**🔗 Live API:** https://healthcare-api-iv3z.onrender.com
**📘 Swagger UI:** https://healthcare-api-iv3z.onrender.com/swagger-ui.html

> ⚠️ Hosted on Render's free tier: the first request may take about 1 minute while the server wakes up.

---

## 📌 About

HealthCare API is the back-end of a medical clinic management system. It manages **patients, doctors, appointments, medical records, payments and users**, with **role-based access control** so that each profile (admin, doctor, receptionist, patient) can only do what it is allowed to.

The project follows a **layered architecture** (Controller → Service → Repository), uses **DTOs and mappers** to decouple the API from the database model, and versions the database schema with **Flyway** migrations.

## 📸 Screenshots

| Login | Dashboard |
|---|---|
| ![Login](docs/screenshots/tela-login.png) | ![Dashboard](docs/screenshots/dashboard.png) |

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot 3.3.5 (Web, Data JPA, Validation) |
| Security | Spring Security, JWT (jjwt 0.12.6), BCrypt |
| Database | PostgreSQL 16, Flyway migrations |
| Documentation | springdoc-openapi (Swagger UI) |
| DevOps | Docker (multi-stage build), Docker Compose, Render |
| Testing | JUnit 5, Mockito, Spring Security Test |
| Other | Lombok, Maven |

## 🏗️ Architecture

```
com.healthcare.api
├── controller   # REST endpoints
├── service      # Business rules
├── repository   # Spring Data JPA repositories
├── entity       # JPA entities
├── dto          # Request/Response DTOs
├── mapper       # Entity <-> DTO conversion
├── security     # JWT filter, token service, security config
├── exception    # Global exception handling
├── validation   # Custom validations
├── config       # App and OpenAPI configuration
└── util
```

## 👥 Access Roles

| Role | Description |
|---|---|
| `ADMIN` | Full access, including user management |
| `MEDICO` (Doctor) | Manages appointments and medical records |
| `RECEPCIONISTA` (Receptionist) | Manages patients, scheduling and payments |
| `PACIENTE` (Patient) | Accesses their own data and appointments |

## 🔌 Main Endpoints

All protected endpoints require the header:

```
Authorization: Bearer <your_jwt_token>
```

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/login` | Authenticate and receive a JWT |
| `GET` `POST` | `/usuarios` | List / create users |
| `GET` `PUT` `DELETE` | `/usuarios/{id}` | Get / update / delete a user |
| `GET` `POST` | `/pacientes` | List / create patients |
| `GET` `PUT` `DELETE` | `/pacientes/{id}` | Get / update / delete a patient |
| `GET` `POST` | `/medicos` | List / create doctors |
| `GET` `PUT` `DELETE` | `/medicos/{id}` | Get / update / delete a doctor |
| `GET` `POST` | `/consultas` | List / schedule appointments |
| `GET` | `/consultas/{id}` | Get an appointment |
| `PUT` | `/consultas/{id}/cancelar` | Cancel an appointment |
| `PUT` | `/consultas/{id}/remarcar` | Reschedule an appointment |
| `GET` `POST` | `/prontuarios` | List / create medical records |
| `GET` `PUT` | `/prontuarios/{id}` | Get / update a medical record |
| `GET` `POST` | `/pagamentos` | List / register payments |
| `GET` | `/pagamentos/{id}` | Get a payment |
| `GET` | `/pagamentos/relatorio?ano=2026&mes=11` | Monthly revenue report |

See the full, interactive documentation in **Swagger UI**.

## ▶️ Running Locally

**Prerequisites:** Docker and Docker Compose.

```bash
git clone https://github.com/annakkarolyne/healthcare-api.git
cd healthcare-api
docker-compose up --build
```

- API: http://localhost:8080
- Swagger UI: http://localhost:8080/swagger-ui.html
- PostgreSQL: `localhost:5433` (database `healthcare_db`)

## 🧪 Tests

**24 unit tests** with **JUnit 5 and Mockito** cover the business rules in the service layer (`ConsultaService`, `MedicoService`, `PacienteService`, `PagamentoService`). A **security test** (`ProntuarioControllerSecurityTest`) checks role-based access to the medical records endpoints.

```bash
# Unit tests only (no database needed)
mvn test -Dtest='*ServiceTest'

# All tests (the security test needs PostgreSQL running)
docker-compose up -d postgres
mvn test
```

## 🗺️ Roadmap

- [x] JWT authentication and role-based authorization
- [x] Patients, doctors, appointments and payments
- [x] Medical records module
- [x] Docker and cloud deploy
- [x] Swagger/OpenAPI documentation
- [x] Unit tests for the service layer (JUnit 5 + Mockito)
- [ ] Integration tests with Testcontainers
- [ ] CI pipeline with GitHub Actions

## 👩‍💻 Author

**Ana Caroline Bugatto**: Back-End Developer
[LinkedIn](https://www.linkedin.com/in/ana-caroline-bugatto-580336299/) · [GitHub](https://github.com/annakkarolyne)
