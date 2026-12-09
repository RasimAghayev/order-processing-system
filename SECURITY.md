# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 1.x.x   | :white_check_mark: |
| < 1.0   | :x:                |

## Reporting a Vulnerability

Report security vulnerabilities privately to: **security@rasimaghayev.com**

Include: Type of issue, affected stack(s), file paths, reproduction steps, impact, suggested fix.

### Response Timeline

- Initial response: Within 48 hours
- Status update: Within 5 business days
- Fix timeline: Typically within 30 days for critical issues

## Template Security Features

- Non-root containers, read-only root filesystem, dropped capabilities
- Security scanning in CI (Trivy, Grype, Syft)
- Dependency scanning (Dependabot, OWASP Dependency Check)
- SBOM generation (Syft)
- Secret detection (GitGuardian, TruffleHog)
- Audit logging for all order mutations
- PCI DSS considerations for order/payment data