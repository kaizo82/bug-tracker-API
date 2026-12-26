# Bug Tracker API

A RESTful bug management system built with Java and Spring Boot. It allows teams to create bug reports, track their status and priority, and assign issues to users.

## Features

- Create, retrieve, update and delete bug reports
- Create and retrieve users
- Assign bugs to users
- Automatically set new bugs to OPEN status
- Validate incoming requests
- Restrict bug updates to the assigned user's ID
- Persist data using Spring Data JPA and Hibernate

## Tech Stack

| Technology | Purpose |
|---|---|
| Java | Application development |
| Spring Boot | REST API framework |
| Spring Data JPA & Hibernate | Database access and ORM |
| H2 | Local in-memory database |
| Maven | Build and dependency management |
| Postman | API testing |

## Architecture

```text
Client (Postman)
      ↓
REST Controller
      ↓
Service Layer
      ↓
Spring Data JPA Repository
      ↓
Database
```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/users | Retrieve all users |
| POST | /api/users | Create a user |
| GET | /api/bugs | Retrieve all bugs |
| GET | /api/bugs/{id} | Retrieve a specific bug |
| POST | /api/bugs | Create a bug |
| PUT | /api/bugs/{id}?currentUserId={userId} | Update an assigned bug |
| PUT | /api/bugs/{bugId}/assign/{userId} | Assign a bug to a user |
| DELETE | /api/bugs/delete/{id} | Delete a bug |

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/kaizo82/bug-tracker-API.git
   cd bug-tracker-API
   ```

2. Open the project in IntelliJ IDEA with a JDK compatible with the project's pom.xml.
3. Run BugTrackerApplication, or use the Maven wrapper on Windows:

   ```powershell
   .\mvnw.cmd spring-boot:run
   ```

4. The API runs at http://localhost:8080.

The local demo uses an in-memory H2 database, so records are reset after restarting the application.

## API Demo

### 1. Retrieve users

![Retrieve users](<Screenshot 2026-12-26 203529.png>)

### 2. Create a sample user

![Create user](<Screenshot 2026-12-26 203942.png>)

### 3. Retrieve a bug with its assigned user

![Bug with assigned user](<Screenshot 2026-12-26 204235.png>)

## Future Improvements

- Add authentication and role-based authorization
- Add automated unit and integration tests
- Add API documentation using OpenAPI/Swagger
- Configure a persistent production database
- Deploy the API to the cloud

## Author

**Kovid Gaur**  
Java backend development | Spring Boot | REST APIs
