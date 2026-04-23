# Smart Campus API

A RESTful API for managing campus rooms, sensors, and sensor readings — built with **Jersey 2.x (JAX-RS)** and deployed on **Apache Tomcat 9** via **NetBeans 24**.

---

## Tech Stack

| Component | Version |
|-----------|---------|
| Java | 17 |
| Jersey (JAX-RS) | 2.41 (`javax.*` namespace) |
| Servlet API | `javax.servlet-api` 4.0.1 |
| Apache Tomcat | 9.0.x |
| IDE | NetBeans 24 |
| Build Tool | Maven |
| JSON | Jackson (via `jersey-media-json-jackson`) |

---

## Base URL

```
http://localhost:8080/api/v1
```

> NetBeans deploys the application at context path `/` (root), so no sub-path prefix is needed.  
> The JAX-RS application path `/api/v1` is configured in `web.xml`.

---

## API Endpoints

### Discovery
| Method | URL | Description |
|--------|-----|-------------|
| GET | `http://localhost:8080/api/v1/` | Returns API version and resource links |

### Rooms
| Method | URL | Description |
|--------|-----|-------------|
| GET | `http://localhost:8080/api/v1/rooms` | List all rooms |
| POST | `http://localhost:8080/api/v1/rooms` | Create a new room |
| GET | `http://localhost:8080/api/v1/rooms/{id}` | Get a room by ID |
| DELETE | `http://localhost:8080/api/v1/rooms/{id}` | Delete a room (fails if sensors exist) |

### Sensors
| Method | URL | Description |
|--------|-----|-------------|
| GET | `http://localhost:8080/api/v1/sensors` | List all sensors (optional `?type=` filter) |
| POST | `http://localhost:8080/api/v1/sensors` | Create a new sensor (linked room must exist) |

### Sensor Readings
| Method | URL | Description |
|--------|-----|-------------|
| POST | `http://localhost:8080/api/v1/sensors/{id}/readings` | Post a new reading |
| GET | `http://localhost:8080/api/v1/sensors/{id}/readings` | Get reading history |

---

## Project Structure

```
SmartCampusAPI/
├── pom.xml
├── README.md
└── src/
    └── main/
        ├── java/com/smartcampus/
        │   ├── config/         # AppConfig.java (ResourceConfig)
        │   ├── dto/            # ErrorResponse.java
        │   ├── exception/      # Custom runtime exceptions
        │   ├── filter/         # LoggingFilter.java
        │   ├── mapper/         # ExceptionMapper implementations
        │   ├── model/          # Room, Sensor, SensorReading
        │   ├── resource/       # JAX-RS resource classes
        │   └── store/          # In-memory DataStore (ConcurrentHashMap)
        └── webapp/
            ├── META-INF/context.xml
            ├── WEB-INF/web.xml
            └── index.html      # API documentation page
```

---

## Setup & Deployment (NetBeans 24 + Tomcat 9)

### Prerequisites
- JDK 17
- Apache Tomcat **9.0.x** registered in NetBeans
- NetBeans 24

### Build & Run

1. Open the project in **NetBeans 24**
2. Right-click project → **Clean and Build**
3. Right-click project → **Run** (auto-deploys to Tomcat 9)
4. Access the API docs page: `http://localhost:8080/index.html`
5. Access the discovery endpoint: `http://localhost:8080/api/v1/`

### Manual Maven Build

```bash
mvn clean package
```

Produces `target/SmartCampusAPI.war` — copy to `apache-tomcat-9.0.x/webapps/ROOT/` for root deployment.

---

## Tomcat 9 vs Tomcat 10 — Important Note

| Aspect | Tomcat 9 (this project) | Tomcat 10+ |
|--------|------------------------|------------|
| Servlet spec | 4.0 | 5.0 / 6.0 |
| JAX-RS namespace | `javax.*` | `jakarta.*` |
| Jersey version | **2.x** | 3.x |
| Servlet API artifact | `javax.servlet-api` | `jakarta.servlet-api` |

This project was migrated **from Jakarta EE (Tomcat 10+) to Java EE (Tomcat 9)**.

---

## Code Changes Made for Tomcat 9 Compatibility

### `pom.xml`
- Jersey version: `3.1.3` → **`2.41`**
- Servlet API: `jakarta.servlet-api:6.0.0` → **`javax.servlet-api:4.0.1`**

### All Java source files (10 files)
All `import jakarta.ws.rs.*` replaced with `import javax.ws.rs.*`:
- `AppConfig.java`, `RoomResource.java`, `SensorResource.java`
- `SensorReadingResource.java`, `DiscoveryResource.java`, `LoggingFilter.java`
- `GlobalExceptionMapper.java`, `LinkedResourceNotFoundExceptionMapper.java`
- `RoomNotEmptyMapper.java`, `SensorUnavailableExceptionMapper.java`

### `WEB-INF/web.xml`
- Schema: Jakarta EE 5.0 → **Java EE Servlet 4.0**
- Servlet: explicit `org.glassfish.jersey.servlet.ServletContainer` with `javax.ws.rs.Application` init-param

---

## Error Responses

All errors return JSON:
```json
{
  "status": 404,
  "message": "Room not found: R1"
}
```

| HTTP Code | Meaning |
|-----------|---------|
| 400 | Bad request — missing required fields |
| 403 | Forbidden — sensor is in MAINTENANCE |
| 404 | Resource not found |
| 409 | Conflict — deleting a room with active sensors |
| 422 | Unprocessable — linked resource does not exist |
| 500 | Internal server error |

---

## GitHub Setup

```bash
git init
git remote add origin https://github.com/sasindi200/campus_api_api.git
git branch -M main
git add pom.xml
git commit -m "chore: init project with Maven structure and Jersey 2.41 for Tomcat 9"
git add src/main/webapp/WEB-INF/web.xml
git commit -m "config: update web.xml to Servlet 4.0 schema and Jersey 2.x servlet config"
git add src/main/java/com/smartcampus/config/AppConfig.java
git commit -m "refactor: migrate AppConfig import from jakarta.ws.rs to javax.ws.rs"
git add src/main/java/com/smartcampus/resource/
git commit -m "refactor: migrate all resource classes from jakarta.ws.rs to javax.ws.rs"
git add src/main/java/com/smartcampus/mapper/
git commit -m "refactor: migrate all exception mappers from jakarta.ws.rs to javax.ws.rs"
git add src/main/java/com/smartcampus/filter/LoggingFilter.java
git commit -m "refactor: migrate LoggingFilter import from jakarta.ws.rs to javax.ws.rs"
git add src/main/webapp/index.html
git commit -m "fix: confirm base URL as http://localhost:8080/api/v1 for Tomcat 9 root deployment"
git add README.md
git commit -m "docs: update README with confirmed base URL and Tomcat 9 deployment notes"
git add .
git commit -m "chore: add remaining project files - models, dto, exceptions, store"
git push -u origin main
```

---

## License

University coursework project — Smart Campus API.
