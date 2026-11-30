# Student Management System – Spring Boot

## 📌 Project Overview

The **Student Management System** is a Java Spring Boot application developed as part of the laboratory experiments for learning Spring Boot, REST APIs, database integration, ORM, validation, exception handling, automated testing, and API security.

This project combines Lab 3 to Lab 9 into a single application. It provides RESTful APIs to manage students and courses, perform CRUD operations, store data in a MySQL database, validate user inputs, handle exceptions, and secure endpoints using Spring Security.

The project is developed using **Java, Spring Boot, Maven, MySQL, and IntelliJ IDEA**.

## 🛠️ Technologies Used

- **Language:** Java
- **Framework:** Spring Boot
- **Build Tool:** Maven
- **IDE:** IntelliJ IDEA
- **Database:** MySQL
- **ORM:** Hibernate / Spring Data JPA
- **API Testing:** cURL / Postman
- **Testing Framework:** JUnit 5, MockMvc
- **Security:** Spring Security
- **Version Control:** Git and GitHub

## 📚 Lab Experiments Implemented

### Lab 3: In-Memory REST API & CRUD Operations

- Created a Student POJO class with constructors, getters, and setters.
- Used `ArrayList<Student>` for temporary in-memory data storage.
- Implemented REST endpoints using:
    - `@GetMapping`
    - `@PostMapping`
    - `@PutMapping`
    - `@DeleteMapping`
- Handled JSON requests using `@RequestBody`.
- Used `@PathVariable` for URL parameters.
- Returned HTTP responses using `ResponseEntity`.

### Lab 4: Database Integration with MySQL & Spring Data JPA

- Integrated MySQL with Spring Boot.
- Added Spring Data JPA and MySQL dependencies.
- Converted the Student model into a JPA entity using `@Entity`, `@Table`, and `@Id`.
- Created a repository interface extending `JpaRepository`.
- Configured database connectivity in `application.properties`.
- Used Hibernate for automatic table creation and updates.

### Lab 5: Derived Queries, Pagination & Sorting

- Implemented Spring Data JPA derived query methods:
    - `findByName()`
    - `findByNameContaining()`
    - `findByEmail()`
- Implemented pagination using `Pageable` and `Page<Student>`.
- Implemented dynamic sorting using `Sort.by()`.

### Lab 6: Object-Relational Mapping (ORM) & Relationships

- Created Student and Course entities.
- Implemented One-to-Many and Many-to-One relationships.
- Used `@OneToMany` and `@ManyToOne` annotations.
- Configured cascading operations using `CascadeType.ALL`.
- Used `orphanRemoval = true`.
- Managed circular JSON references using `@JsonManagedReference` and `@JsonBackReference`.

### Lab 7: Data Validation & Centralized Exception Handling

- Integrated Spring Boot Validation.
- Applied validation annotations:
    - `@NotBlank`
    - `@Email`
    - `@Positive`
- Used `@Valid` to validate incoming request data.
- Created a centralized exception handler using `@RestControllerAdvice`.
- Handled `MethodArgumentNotValidException` using `@ExceptionHandler`.
- Returned structured validation errors with HTTP 400 Bad Request.

### Lab 8: REST API & Automated Unit/Integration Testing

- Implemented auto-generated primary keys using `@GeneratedValue(strategy = GenerationType.IDENTITY)`.
- Verified REST API endpoints using cURL.
- Tested HTTP status codes such as:
    - 200 OK
    - 201 Created
    - 400 Bad Request
    - 404 Not Found
- Implemented automated tests using JUnit 5 and Spring Boot Testing.
- Used `@SpringBootTest`, `@AutoConfigureMockMvc`, and MockMvc for API integration testing.

### Lab 9: API Security with Spring Security

- Integrated Spring Security into the application.
- Configured username and password authentication.
- Created a `SecurityConfig` class.
- Configured `SecurityFilterChain`.
- Allowed public access to the `/hello` endpoint using `permitAll()`.
- Protected `/students` and `/courses` endpoints using HTTP Basic Authentication.
- Disabled CSRF for the stateless API testing configuration.

## 📁 Project Structure

```text
student-management/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/ucs067/
│   │   │       ├── controller/
│   │   │       ├── model/
│   │   │       ├── repository/
│   │   │       ├── config/
│   │   │       ├── exception/
│   │   │       └── StudentManagementApplication.java
│   │   │
│   │   └── resources/
│   │       └── application.properties
│   │
│   └── test/
│       └── java/
│           └── com/example/ucs067/
│
├── pom.xml
├── mvnw
├── mvnw.cmd
└── README.md
```

## ⚙️ Prerequisites

Make sure the following software is installed:

1. Java JDK 21 (or the version configured in the project).
2. IntelliJ IDEA.
3. MySQL Server.
4. Maven.
5. Postman or cURL (for API testing).

## 🚀 Implementation & Setup Instructions

### Step 1: Clone the Repository

```bash
git clone https://github.com/dikshant-2400/student-management-system.git
```

### Step 2: Open the Project

- Open IntelliJ IDEA.
- Select **Open Project**.
- Choose the cloned `student-management` folder.
- Wait for Maven dependencies to download.

### Step 3: Configure MySQL Database

Start your MySQL server and create a database:

```sql
CREATE DATABASE studentdb;
```

### Step 4: Configure application.properties

Update the database credentials in:

`src/main/resources/application.properties`

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/studentdb
spring.datasource.username=YOUR_USERNAME
spring.datasource.password=YOUR_PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

Add your Spring Security credentials according to your implementation:

```properties
spring.security.user.name=admin
spring.security.user.password=admin@123
```

**Important:** Replace the sample credentials with your own. Never upload actual database or authentication passwords to a public GitHub repository.

### Step 5: Run the Application

Run `StudentManagementApplication.java` from IntelliJ IDEA.

Alternatively, use the terminal:

**Windows:**
```bash
mvnw.cmd spring-boot:run
```

**Linux / macOS:**
```bash
./mvnw spring-boot:run
```

The application will start at:

`http://localhost:8081`

*Note: Use the port configured in your application.properties file.*

## 🧪 API Testing

The following are examples of API requests. Actual endpoints and request formats should match the implementation.

| HTTP Method | Endpoint         | Description       |
|-------------|------------------|-------------------|
| GET         | `/hello`         | Welcome message   |
| GET         | `/students`      | Retrieve students |
| POST        | `/students`      | Add a student     |
| PUT         | `/students/{id}` | Update a student  |
| DELETE      | `/students/{id}` | Delete a student  |
| GET         | `/courses`       | Retrieve courses  |

### Example: GET Request

```bash
curl http://localhost:8081/hello
```

### Example: POST Request

```bash
curl -u admin:admin123 -X POST http://localhost:8081/students -H "Content-Type: application/json" -d "{\"name\":\"Rahul\",\"email\":\"rahul@gmail.com\"}"
```

### Example: GET Students with Authentication

```bash
curl -u admin:admin123 http://localhost:8081/students
```

**Note:** HTTP Basic Authentication is required for protected endpoints. Update the sample request data and credentials according to your actual implementation.

## 🎯 Learning Outcomes

Through these laboratory experiments, I gained practical knowledge of:

1. Developing RESTful web services using Spring Boot.
2. Performing CRUD operations using HTTP methods.
3. Understanding POJO classes and Java object management.
4. Connecting Spring Boot applications with MySQL.
5. Working with Spring Data JPA and Hibernate ORM.
6. Implementing entity relationships and foreign keys.
7. Using derived queries, pagination, and sorting.
8. Applying bean validation to incoming requests.
9. Handling exceptions globally in REST APIs.
10. Writing automated unit and integration tests.
11. Securing REST APIs using Spring Security and HTTP Basic Authentication.
12. Testing APIs using cURL and understanding HTTP response codes.

## 🔒 Security & Configuration Notes

- Do not commit database passwords or private credentials.
- Use your own local MySQL configuration.
- Keep sensitive configuration values out of public repositories.
- The configured HTTP Basic Authentication credentials are for laboratory demonstration purposes.

## 👨‍💻 Author

**DIKSHANT**

- Institution: Indian Institute of Information Technology (IIIT), Sonepat
- Course: B.Tech – Computer Science and Engineering
- Subject: Enterprise Java
- Project: Student Management System
- Repository: [GitHub Repository](https://github.com/dikshant-2400/student-management-system)

---

*This project was developed as part of the Spring Boot laboratory coursework (Lab 3–Lab 9) to gain practical experience in Java backend development and REST API implementation.*