# 📋 Audit-Log — Centralized AOP & Security Audit Trail Engine

**Audit-Log** is a centralized activity and security auditing backend built with **Java 17** and **Spring Boot 4**, combining **Spring AOP** method interception with **Spring Security event listeners** to automatically capture both business operations and authentication events.

---

## ✨ Key Features

* **Declarative AOP Auditing:** Custom `@Auditable` annotation and `AuditAspect` intercept annotated service/controller calls and record actor, action, timestamp, and outcome into PostgreSQL.
* **Security Event Auditing:** `AuthenticationAuditListener` listens to Spring Security authentication events (successful logins and failed login attempts) and persists them automatically.
* **Audit Query API (`AuditController`):** Dedicated endpoints to inspect and review recorded audit logs.
* **Sample Audited Domain (`TaskController` / `TaskService`):** Demonstrates clean separation between business logic and cross-cutting audit concerns.
* **Versioned Schema:** Managed via **Flyway** (`V1__Create_audit_logs_table.sql`).
* **Interactive API Docs:** OpenAPI 3 / Swagger UI included.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Language & Framework** | Java 17, Spring Boot 4.1, Spring WebMVC, Spring Security, Spring AOP |
| **Database & Migrations** | PostgreSQL, Spring Data JPA, Flyway |
| **Docs & Infra** | Springdoc OpenAPI 3 (Swagger UI), Lombok, Docker Compose |

---

## 📂 Project Structure

```text
src/main/java/com/example/auditlog/
├── config/       # @Auditable, AuditAspect, AuthenticationAuditListener, SecurityConfig
├── controller/   # AuditController, TaskController
├── entity/       # AuditLog
├── repository/   # AuditLogRepository
└── service/      # AuditLogService, TaskService
src/main/resources/db/migration/
└── V1__Create_audit_logs_table.sql
```

---

## 🚀 Getting Started

### 1. Start PostgreSQL
```bash
docker compose up -d
```

### 2. Run the Application
```bash
./mvnw spring-boot:run
```

### 3. Open Swagger UI
```text
http://localhost:8080/swagger-ui/index.html
```
