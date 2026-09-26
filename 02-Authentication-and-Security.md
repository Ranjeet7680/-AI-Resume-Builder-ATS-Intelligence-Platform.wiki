# 🔐 02. Authentication & Enterprise Security

This page covers the authentication flow, LinkedIn OIDC integration, and enterprise defense-in-depth architecture.

---

## 02. LinkedIn OpenID Connect (OIDC) & Security Flow
<div align="center">
<img src="./images/diagram-02-auth-oidc-flow.svg" alt="LinkedIn OIDC Flow" width="100%" />
</div>

### Protocol Details:
- **Scopes**: `openid`, `profile`, `email`
- **CSRF Defense**: Cryptographic state parameter verified before token exchange.
- **Server-to-Server**: Backend performs POST to LinkedIn's token endpoint with `client_secret` kept securely on server.
- **Session Cookie**: Issues an `HttpOnly`, `SameSite=Lax`, `Secure` JWT cookie upon authentication.

---

## 17. Enterprise Multi-Tenant Security & Defense-in-Depth
<div align="center">
<img src="./images/diagram-17-multi-tenant-security.svg" alt="Enterprise Security" width="100%" />
</div>

### Security Pillars:
1. **Edge Protection**: WAF rate limiting and DDoS mitigation.
2. **Security Headers**: Content Security Policy (CSP), CORS whitelisting, and clickjacking protection.
3. **RBAC**: Fine-grained role checks (Candidate, Recruiter, Admin).
4. **Data Isolation**: Row-Level Security (RLS) guaranteeing zero tenant data leakage.
5. **Encryption at Rest**: AES-256 encryption for stored credentials and OAuth tokens.
