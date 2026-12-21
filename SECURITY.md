# Security Policy

## Supported Versions

Only the latest major release of this web project receives active security updates and patches. Please ensure you are running the most recent version in production.

| Version | Supported          |
| ------- | ------------------ |
| 1.x.x   | :white_check_mark: |
| < 1.0   | :x:                |

## Reporting a Vulnerability

If you discover a security vulnerability in this project (such as XSS, CSRF, authentication bypass, exposed API keys/environment variables, or insecure dependencies), **please do not report it via public GitHub Issues or Pull Requests**.

### How to Report
1. **GitHub Private Vulnerability Reporting (Preferred):** Go to the **Security** tab of this repository and click **"Report a vulnerability"**.
2. **Email:** Alternatively, send an encrypted or detailed report to `security@yourdomain.com`.

Please include the following details in your report:
- A clear description of the vulnerability and its potential impact.
- Steps to reproduce the issue (proof-of-concept URL, payload, or screenshots).
- The version or commit hash where the issue was observed.
- Any suggested fix or mitigation (optional).

### Response Timeline
- **Initial Acknowledgment:** Within **48 hours** of receiving your report.
- **Triage & Assessment:** Within **5 business days**, we will confirm whether the issue is valid and reproducible.
- **Resolution:** Once confirmed, we will work on a patch in a private branch, notify you before public disclosure, and credit you in the release notes (if desired).

## Scope

### In Scope
- Source code in this repository (frontend components, backend/API routes, middleware, and configuration files).
- Authentication, session management, and input validation logic.
- Build and deployment configuration files (e.g., `vercel.json`, `netlify.toml`, `next.config.*`).

### Out of Scope
- Vulnerabilities in third-party services or hosting providers (report those directly to the respective provider).
- Issues caused by outdated browsers or self-hosted misconfigurations (e.g., leaking your own `.env` file).
- Automated vulnerability scanner reports without a working proof of concept.
