# Library Management System

A REST API for managing a library: books, patrons, and borrowing records. Built with Spring Boot, Spring Data JPA, and MySQL.

## Features

- CRUD endpoints for books and patrons
- Borrow and return operations, wrapped in transactions
- Central exception handling with `@ControllerAdvice`
- HTTP Basic authentication with Spring Security
- Controller tests with MockMvc and Mockito

## Tech stack

- Java 17, Spring Boot 3.2
- Spring Web, Spring Data JPA, Spring Security
- MySQL
- JUnit 5, Mockito
- Maven

## API

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/api/books` | List all books |
| GET | `/api/books/{id}` | Get one book |
| POST | `/api/books` | Add a book |
| PUT | `/api/books/{id}` | Update a book |
| DELETE | `/api/books/{id}` | Delete a book |
| GET | `/api/patrons` | List all patrons |
| GET | `/api/patrons/{id}` | Get one patron |
| POST | `/api/patrons` | Add a patron |
| PUT | `/api/patrons/{id}` | Update a patron |
| DELETE | `/api/patrons/{id}` | Delete a patron |
| POST | `/api/borrow/{bookId}/patron/{patronId}` | Borrow a book |
| PUT | `/api/return/{bookId}/patron/{patronId}` | Return a book |

## Run it locally

1. Create the database:
   ```sql
   CREATE DATABASE library;
   ```
2. Set the credentials as environment variables:
   ```bash
   export DB_USERNAME=root
   export DB_PASSWORD=your_password
   export API_USERNAME=admin
   export API_PASSWORD=choose_a_password
   ```
3. Start the application:
   ```bash
   mvn spring-boot:run
   ```
4. Call the API on port 8888:
   ```bash
   curl -u admin:choose_a_password http://localhost:8888/api/books
   ```

### Example: add a book

```bash
curl -u admin:choose_a_password -X POST http://localhost:8888/api/books \
  -H "Content-Type: application/json" \
  -d '{"title":"Clean Code","author":"Robert C. Martin","publicationYear":2008,"isbn":"9780132350884"}'
```

## Run the controller tests

They need the environment variables above, but no database.

```bash
mvn test -Dtest="*ControllerTest"
```

## Project structure

```
src/main/java/com/global
├── Controller   # REST controllers, security, and exception handling
├── Model        # Book, Patron, BorrowingRecord
├── Repository   # Spring Data repositories
└── Service      # Business logic
```
