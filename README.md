# Authentication Service (Java)

A robust authentication service built with Java 17 and Maven, providing secure user authentication and authorization capabilities.

## Features

- User registration and login
- JWT token-based authentication
- Password hashing with BCrypt
- Role-based access control (RBAC)
- Token refresh mechanism
- OAuth2 integration support

## Tech Stack

- **Language**: Java 17
- **Build Tool**: Maven
- **Framework**: Spring Boot (planned)
- **Security**: Spring Security, JWT, BCrypt
- **Database**: PostgreSQL (planned)
- **Testing**: JUnit 5, Mockito
- **CI/CD**: GitHub Actions

## Getting Started

### Prerequisites

- Java 17 or higher
- Maven 3.8+
- PostgreSQL 14+ (for production)

### Installation

```bash
# Clone the repository
git clone https://github.com/RasimAghayev/authentication-service-java.git
cd authentication-service-java

# Build the project
mvn clean install

# Run tests
mvn test
```

### Configuration

Create `src/main/resources/application.yml` with your configuration:

```yaml
server:
  port: 8080

spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/auth_db
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
  jpa:
    hibernate:
      ddl-auto: validate

jwt:
  secret: ${JWT_SECRET}
  expiration: 86400000
```

## Project Structure

```
src/
├── main/
│   ├── java/com/example/
│   │   ├── config/          # Configuration classes
│   │   ├── controller/      # REST controllers
│   │   ├── model/           # Entity models
│   │   ├── repository/      # Data repositories
│   │   ├── service/         # Business logic
│   │   └── util/            # Utility classes
│   └── resources/
│       └── application.yml  # Configuration
└── test/                    # Unit and integration tests
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | User login |
| POST | `/api/auth/refresh` | Refresh access token |
| POST | `/api/auth/logout` | User logout |
| GET | `/api/auth/me` | Get current user |

## Testing

```bash
# Run all tests
mvn test

# Run with coverage
mvn test jacoco:report

# Run specific test class
mvn test -Dtest=AuthServiceTest
```

## Building for Production

```bash
mvn clean package -DskipTests
```

The JAR will be available at `target/authentication-service-java-1.0.0.jar`.

## Docker Support

```bash
# Build image
docker build -t authentication-service-java .

# Run container
docker run -p 8080:8080 \
  -e DB_USERNAME=your_username \
  -e DB_PASSWORD=your_password \
  -e JWT_SECRET=your_secret \
  authentication-service-java
```

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Security

Please review [SECURITY.md](SECURITY.md) for our security policy and how to report vulnerabilities.

## Support

See [SUPPORT.md](SUPPORT.md) for support channels and resources.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a history of changes.