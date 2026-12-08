# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Initial project structure with Maven and Java 17
- Basic CI workflow with GitHub Actions
- Community health files (CODE_OF_CONDUCT, CONTRIBUTING, SECURITY, SUPPORT)

### Changed
- Enhanced README with comprehensive documentation

### Security
- Added SECURITY.md with vulnerability reporting process

## [1.0.0] - 2024-01-15

### Added
- User registration and login endpoints
- JWT token generation and validation
- BCrypt password hashing
- Role-based access control (USER, ADMIN)
- Token refresh mechanism
- PostgreSQL integration with JPA/Hibernate
- Comprehensive unit and integration tests
- Docker support with multi-stage build
- GitHub Actions CI pipeline
- OpenAPI/Swagger documentation

### Security
- Implemented secure password handling
- Added rate limiting on auth endpoints
- Configured security headers
- Added audit logging

---

## Release Notes Template

### [Version] - YYYY-MM-DD

#### Added
- New features

#### Changed
- Changes in existing functionality

#### Deprecated
- Soon-to-be removed features

#### Removed
- Removed features

#### Fixed
- Bug fixes

#### Security
- Vulnerability fixes