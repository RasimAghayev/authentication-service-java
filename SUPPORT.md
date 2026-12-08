# Support

## Getting Help

### Documentation

- [README](README.md) - Project overview and quick start
- [API Documentation](https://rasimaghayev.github.io/authentication-service-java/) - Auto-generated from OpenAPI spec
- [CHANGELOG](CHANGELOG.md) - Release history

### Community Support

- **GitHub Discussions**: [Ask questions, share ideas](https://github.com/RasimAghayev/authentication-service-java/discussions)
- **GitHub Issues**: [Bug reports and feature requests](https://github.com/RasimAghayev/authentication-service-java/issues)
- **Stack Overflow**: Tag `authentication-service-java`

### Direct Support

- **Email**: support@rasimaghayev.com
- **Response Time**: 2-3 business days

## Commercial Support

For enterprise support, SLA guarantees, and custom development:

- **Email**: enterprise@rasimaghayev.com
- **Services**: Priority bug fixes, custom features, architecture review, onboarding assistance

## Contributing to Support

Help improve support by:

- Improving documentation
- Answering questions in Discussions
- Triaging issues
- Writing tutorials and guides

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## FAQ

### Common Questions

**Q: What Java versions are supported?**
A: Java 17+ (LTS versions recommended)

**Q: How do I configure the database?**
A: Set `spring.datasource.url`, `username`, `password` in `application.yml` or via environment variables.

**Q: How do I customize JWT settings?**
A: Configure `jwt.secret` and `jwt.expiration` in `application.yml`.

**Q: Is there a Docker image?**
A: Yes, see [Docker Support](README.md#docker-support) in README.

**Q: How do I report a bug?**
A: Use the [Bug Report Template](.github/ISSUE_TEMPLATE/bug.md) on GitHub Issues.

**Q: Can I use this in production?**
A: Yes, version 1.0+ is production-ready. Review [SECURITY.md](SECURITY.md) first.

### Troubleshooting

**Build fails with "Could not find artifact"**
- Run `mvn clean install -U` to force update snapshots
- Check Maven settings.xml for repository configuration

**Tests fail with database connection errors**
- Ensure PostgreSQL is running and accessible
- Verify test database configuration in `application-test.yml`

**JWT token validation fails**
- Check `jwt.secret` matches between services
- Verify token hasn't expired
- Ensure clock synchronization between servers

## Release Information

- **Release Cycle**: Approximately monthly
- **Versioning**: [Semantic Versioning](https://semver.org/)
- **Announcements**: GitHub Releases, Discussions

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE) for details.