# Contributing to Authentication Service (Java)

Thank you for your interest in contributing! This document provides guidelines for contributing to this project.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Workflow](#development-workflow)
- [Coding Standards](#coding-standards)
- [Testing](#testing)
- [Pull Request Process](#pull-request-process)
- [Issue Reporting](#issue-reporting)
- [Security Issues](#security-issues)

## Code of Conduct

This project adheres to the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code. Please report unacceptable behavior to security@rasimaghayev.com.

## Getting Started

### Prerequisites

- Java 17+
- Maven 3.8+
- Git
- IDE (IntelliJ IDEA, Eclipse, or VS Code)

### Setting Up Development Environment

1. Fork the repository
2. Clone your fork:
   ```bash
   git clone https://github.com/YOUR_USERNAME/authentication-service-java.git
   cd authentication-service-java
   ```
3. Add upstream remote:
   ```bash
   git remote add upstream https://github.com/RasimAghayev/authentication-service-java.git
   ```
4. Build the project:
   ```bash
   mvn clean install
   ```
5. Run tests to verify setup:
   ```bash
   mvn test
   ```

## Development Workflow

### Branch Naming Convention

- Feature: `feature/description-of-feature`
- Bug fix: `fix/description-of-bug`
- Documentation: `docs/description-of-change`
- Refactor: `refactor/description-of-refactor`
- Security: `security/description-of-fix`

### Commit Message Format

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `security`

Examples:
```
feat(auth): add OAuth2 Google provider
fix(jwt): resolve token expiration race condition
docs(readme): update API endpoint documentation
test(service): add integration tests for user registration
```

### Making Changes

1. Create a new branch from `main`:
   ```bash
   git checkout main
   git pull upstream main
   git checkout -b feature/your-feature-name
   ```

2. Make your changes following coding standards

3. Write tests for new functionality

4. Run the full test suite:
   ```bash
   mvn clean test
   ```

5. Run static analysis:
   ```bash
   mvn checkstyle:check spotbugs:check
   ```

6. Commit your changes:
   ```bash
   git add .
   git commit -m "feat(scope): your descriptive message"
   ```

7. Push to your fork:
   ```bash
   git push origin feature/your-feature-name
   ```

8. Create a Pull Request

## Coding Standards

### Java Style Guide

- Follow [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html)
- Use 4 spaces for indentation (no tabs)
- Maximum line length: 100 characters
- Use meaningful variable and method names
- Add JavaDoc for public APIs

### Configuration

The project uses:
- **Checkstyle** for style enforcement
- **SpotBugs** for static analysis
- **JaCoCo** for code coverage

Configuration files:
- `checkstyle.xml` - Checkstyle rules
- `spotbugs-exclude.xml` - SpotBugs exclusions

### Architecture Principles

- Follow Clean Architecture / Layered Architecture
- Use Dependency Injection
- Keep controllers thin, services contain business logic
- Repository pattern for data access
- DTOs for API contracts

## Testing

### Test Requirements

- **Unit tests**: Required for all new service methods
- **Integration tests**: Required for controller endpoints
- **Coverage target**: Minimum 80% line coverage

### Running Tests

```bash
# All tests
mvn test

# Unit tests only
mvn test -Dtest=*UnitTest

# Integration tests only
mvn test -Dtest=*IntegrationTest

# With coverage report
mvn test jacoco:report
```

### Test Structure

```
src/test/
├── java/com/example/
│   ├── unit/           # Unit tests
│   ├── integration/    # Integration tests
│   └── util/           # Test utilities
```

### Writing Tests

- Use JUnit 5 and Mockito
- Follow AAA pattern (Arrange, Act, Assert)
- Use descriptive test names: `shouldReturnTokenWhenCredentialsValid`
- Test edge cases and error conditions

## Pull Request Process

### Before Submitting

- [ ] All tests pass
- [ ] Code coverage >= 80%
- [ ] No Checkstyle violations
- [ ] No SpotBugs warnings
- [ ] Documentation updated
- [ ] CHANGELOG.md updated (Unreleased section)
- [ ] Conventional commit messages

### PR Requirements

1. **Title**: Follow conventional commits format
2. **Description**: Clear description of changes and motivation
3. **Linked Issues**: Reference related issues with `Fixes #123`
4. **Screenshots**: For UI changes
5. **Breaking Changes**: Clearly marked in description

### Review Process

1. Automated checks must pass (CI)
2. At least 1 approval from maintainers
3. All conversations resolved
4. Branch up to date with `main`

### After Merge

- Delete your feature branch
- Pull latest `main` locally
- Consider backporting to release branches if needed

## Issue Reporting

### Bug Reports

Use the [Bug Report Template](.github/ISSUE_TEMPLATE/bug.md) and include:

- Clear title and description
- Steps to reproduce
- Expected vs actual behavior
- Environment details (Java version, OS, etc.)
- Stack traces if applicable
- Minimal reproduction case

### Feature Requests

Use the [Feature Request Template](.github/ISSUE_TEMPLATE/feature.md) and include:

- Clear problem statement
- Proposed solution
- Alternatives considered
- Implementation approach (if known)
- Breaking change assessment

### Documentation Issues

Use the [Documentation Template](.github/ISSUE_TEMPLATE/docs.md) for:
- Typos and clarifications
- Missing documentation
- Outdated information

## Security Issues

**Do not create public issues for security vulnerabilities.**

Report security issues privately to: **security@rasimaghayev.com**

Include:
- Description of the vulnerability
- Steps to reproduce
- Potential impact
- Suggested fix (if any)

See [SECURITY.md](SECURITY.md) for our full security policy.

## Recognition

Contributors will be recognized in:
- CONTRIBUTORS.md (auto-generated)
- Release notes
- Project README

## Questions?

- Open a [Discussion](https://github.com/RasimAghayev/authentication-service-java/discussions)
- Check existing [Issues](https://github.com/RasimAghayev/authentication-service-java/issues)
- Email: dev@rasimaghayev.com