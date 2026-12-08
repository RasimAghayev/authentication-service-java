# Accessibility Statement

## Commitment

We are committed to making the Authentication Service accessible to all users, including those with disabilities. We strive to conform to WCAG 2.1 Level AA standards.

## Standards Compliance

This project aims to meet:

- **WCAG 2.1 Level AA** - Web Content Accessibility Guidelines
- **Section 508** - US Federal Accessibility Standards
- **EN 301 549** - European Accessibility Standard

## API Accessibility

As a backend service, accessibility considerations focus on:

### API Design
- Consistent, predictable endpoint naming
- Clear, descriptive error messages with error codes
- Comprehensive OpenAPI/Swagger documentation
- Versioned APIs to prevent breaking changes

### Developer Experience
- Well-documented SDKs and client libraries
- Clear authentication and authorization flows
- Detailed integration guides
- Example implementations in multiple languages

## Documentation Accessibility

Our documentation follows:

- Semantic HTML structure
- Sufficient color contrast (4.5:1 minimum)
- Keyboard-navigable documentation site
- Alt text for all images and diagrams
- Captions for video content
- Responsive design for all screen sizes

## Testing

We validate accessibility through:

- Automated testing with axe-core
- Manual testing with screen readers (NVDA, JAWS, VoiceOver)
- Keyboard-only navigation testing
- Color contrast analysis
- Regular accessibility audits

## Known Limitations

- Admin dashboard (if applicable) may have advanced data tables requiring JavaScript
- Some third-party integrations may not meet our standards

## Feedback

We welcome accessibility feedback:

- **Email**: accessibility@rasimaghayev.com
- **GitHub**: [Create an issue](https://github.com/RasimAghayev/authentication-service-java/issues/new?template=docs.md)
- **Discussions**: [Accessibility category](https://github.com/RasimAghayev/authentication-service-java/discussions/categories/accessibility)

## Roadmap

- [ ] Complete WCAG 2.1 AA audit of documentation site
- [ ] Add accessibility testing to CI pipeline
- [ ] Provide accessible client library examples
- [ ] Regular third-party accessibility reviews

## Resources

- [WCAG 2.1 Guidelines](https://www.w3.org/WAI/standards-guidelines/wcag/)
- [WAI-ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/)
- [Section 508 Checklist](https://www.section508.gov/create/checklist/)