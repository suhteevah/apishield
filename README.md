# 🔒 APIShield — API Endpoint Security Auditor

> Scan your API route definitions for missing auth, rate limiting gaps, CORS misconfigurations, input validation holes, and 20+ more security issues. All local, all regex-based — no code leaves your machine.

[![License: Proprietary](https://img.shields.io/badge/license-proprietary-blue.svg)](https://apishield.pages.dev)

## What It Does

APIShield is an [OpenClaw](https://openclaw.dev) skill that scans your API route definitions for security vulnerabilities. It supports **Express, FastAPI, Flask, Django, Rails, and Next.js** and runs entirely offline using pattern matching.

### Security Checks (20+)

| Category | Checks |
|----------|--------|
| **Authentication** | Missing auth middleware, skipped auth decorators, no Depends() |
| **Rate Limiting** | Endpoints without rate limit middleware |
| **Input Validation** | Direct req.body/request.data/params usage without validation |
| **CORS** | Wildcard origins, open default config, credentials with wildcard |
| **SQL Injection** | Template literals, f-strings, string concat in queries |
| **Debug Endpoints** | /debug, /test, /admin, /internal exposed without auth |
| **CSRF** | csrf_exempt, skipped forgery protection |
| **Sensitive Data** | Passwords, tokens, API keys, SSN in responses |
| **Error Handling** | Stack traces leaked, debug mode enabled |
| **SSL/TLS** | Certificate verification disabled, insecure HTTP |

### Supported Frameworks

Express.js · FastAPI · Flask · Django · Rails · Next.js

## Quick Start

```bash
# Scan current directory (Free — up to 5 files)
apishield scan

# Scan specific directory
apishield scan src/routes/

# Scan a single file
apishield scan app/api/users/route.ts
```

## Commands

### Free Tier (no license required)

| Command | Description |
|---------|-------------|
| `apishield scan [target]` | Security audit (up to 5 route files) |
| `apishield status` | Show license and config info |
| `apishield help` | Show help |

### Pro Tier ($19/user/month)

| Command | Description |
|---------|-------------|
| `apishield scan [target]` | Unlimited route file scanning |
| `apishield hooks install` | Install pre-commit hooks |
| `apishield hooks uninstall` | Remove APIShield hooks |
| `apishield report [dir]` | Generate security audit report |

### Team Tier ($39/user/month)

| Command | Description |
|---------|-------------|
| `apishield inventory [dir]` | Generate API endpoint catalog |
| `apishield compliance [dir]` | Map findings to OWASP Top 10 |

## How It Compares

| Feature | APIShield | StackHawk | Snyk API | Bearer |
|---------|-----------|-----------|----------|--------|
| Price | $19/mo | $35/dev/mo | $25/dev/mo | $30/dev/mo |
| Local-first | ✅ | ❌ Cloud | ❌ Cloud | ❌ Cloud |
| No code upload | ✅ | ❌ | ❌ | ❌ |
| Route-level scanning | ✅ | ❌ Runtime | ❌ Runtime | ✅ |
| Git hooks | ✅ | ❌ | ✅ | ❌ |
| OWASP mapping | ✅ | ✅ | ✅ | ✅ |
| Zero config | ✅ | ❌ | ❌ | ❌ |
| Offline | ✅ | ❌ | ❌ | ❌ |

## Configuration

Add to `~/.openclaw/openclaw.json`:

```json
{
  "skills": {
    "entries": {
      "apishield": {
        "enabled": true,
        "apiKey": "YOUR_LICENSE_KEY",
        "config": {
          "severityThreshold": "high",
          "excludePatterns": ["**/node_modules/**", "**/dist/**"],
          "reportFormat": "markdown"
        }
      }
    }
  }
}
```

Or set the environment variable:

```bash
export APISHIELD_LICENSE_KEY="your-key-here"
```

## Exit Codes

- `0` — Secure (score ≥ 70, no critical issues)
- `1` — Issues found (score < 70 or critical issues present)

Perfect for CI/CD integration.

## License

Proprietary — see [apishield.pages.dev](https://apishield.pages.dev) for licensing.

Free tier available (5 route files, core checks).
