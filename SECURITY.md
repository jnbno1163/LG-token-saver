# Security Policy

## Reporting a Vulnerability

If you discover a security issue, please report it privately via GitHub Security Advisories:
https://github.com/ccjie/token-saver/security/advisories/new

Do NOT open a public issue for security vulnerabilities.

## Scope

Token Saver is a Claude Code Skill (markdown configuration file). It does not:
- Execute arbitrary code
- Access network resources
- Store or transmit user data
- Interact with external APIs

The primary security consideration is that by reducing output verbosity, important warnings or errors could be truncated. Always review critical output manually.

## Supported Versions

| Version | Supported |
|---------|----------|
| 3.0.x   | ✅ Active |
| 2.x     | ❌ End of life |
| 1.x     | ❌ End of life |
