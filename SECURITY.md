# Security Policy

## Supported Versions

We actively support the following versions with security updates:

| Version | Supported          |
| ------- | ------------------ |
| 1.0.x   | :white_check_mark: |
| < 1.0   | :x:                |

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues.**

Instead, please report them via email to: **security@rasimaghayev.com**

### What to Include

Please include the following information in your report:

- Type of issue (e.g., buffer overflow, SQL injection, XSS, authentication bypass)
- Full paths of source file(s) related to the manifestation of the issue
- The location of the affected source code (tag/branch/commit or direct URL)
- Any special configuration required to reproduce the issue
- Step-by-step instructions to reproduce the issue
- Proof-of-concept or exploit code (if possible)
- Impact of the issue, including how an attacker might exploit it

### Response Timeline

- **Initial response**: Within 48 hours
- **Status update**: Within 5 business days
- **Fix timeline**: Depends on severity, typically within 30 days for critical issues

### Disclosure Policy

- We follow responsible disclosure practices
- We will coordinate with you on public disclosure timing
- Credit will be given for responsible disclosure (unless you prefer anonymity)

## Security Best Practices

### For Users

- Always use the latest supported version
- Keep dependencies updated (Dependabot alerts enabled)
- Use strong, unique passwords
- Enable 2FA where available
- Monitor audit logs

### For Developers

- Never commit secrets, keys, or passwords
- Use environment variables for configuration
- Validate and sanitize all inputs
- Use parameterized queries
- Implement proper authentication and authorization
- Follow OWASP Top 10 guidelines
- Run security scans in CI/CD

## Security Features

This project implements:

- JWT-based stateless authentication
- BCrypt password hashing (cost factor 12)
- Role-based access control (RBAC)
- Token expiration and refresh rotation
- CORS configuration
- Security headers (Helmet equivalent)
- Rate limiting on auth endpoints
- Audit logging for security events

## Known Security Considerations

- Tokens are transmitted via Authorization header (Bearer)
- Refresh tokens stored hashed in database
- Password reset tokens expire in 1 hour
- Account lockout after 5 failed attempts
- All endpoints require HTTPS in production

## Third-Party Dependencies

We regularly scan dependencies for vulnerabilities using:

- GitHub Dependabot
- OWASP Dependency Check (Maven)
- Snyk (optional)

## Compliance

This project aims to align with:

- OWASP Application Security Verification Standard (ASVS) Level 2
- GDPR data protection principles
- SOC 2 Type II controls (for managed deployments)

## Contact

For security-related questions or concerns:
- Email: security@rasimaghayev.com
- PGP Key: Available on request