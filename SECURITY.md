# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 1.0.x   | :white_check_mark: |
| < 1.0   | :x:                |

## Reporting a Vulnerability

We take security seriously. If you discover a security vulnerability, please follow these steps:

1. **Do NOT** create a public GitHub issue
2. Email us directly at [security@ragworks.dev] (replace with your email)
3. Include detailed information about the vulnerability
4. Allow us time to assess and address the issue

## Security Considerations

### API Keys and Secrets
- Never commit API keys to the repository
- Use environment variables for all secrets
- Rotate API keys regularly
- Use separate keys for development and production

### Data Privacy
- RAGWorks processes user-uploaded documents
- Ensure compliance with data protection regulations
- Consider data encryption at rest and in transit
- Implement proper access controls

### Network Security
- Use HTTPS in production
- Implement rate limiting
- Validate all user inputs
- Sanitize uploaded files

### Dependencies
- Regularly update dependencies
- Monitor for security advisories
- Use dependency scanning tools

## Best Practices

1. **Environment Isolation**: Use separate environments for development, staging, and production
2. **Access Control**: Implement proper authentication and authorization
3. **Monitoring**: Log security events and monitor for suspicious activity
4. **Backup**: Regularly backup data and test restore procedures
5. **Updates**: Keep the application and dependencies up to date

## Responsible Disclosure

We appreciate security researchers who responsibly disclose vulnerabilities. We commit to:

- Acknowledging receipt within 48 hours
- Providing regular updates on our progress
- Crediting researchers (if desired) after the issue is resolved
- Working with researchers to understand and reproduce issues

Thank you for helping keep RAGWorks secure! 🔒
