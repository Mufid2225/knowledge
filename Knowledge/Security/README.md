# 🔒 Security

> *Catatan tentang best practices keamanan, authentication, authorization, dan encryption.*

## Topics

### Authentication
- [ ] JWT (Access Token + Refresh Token)
- [ ] OAuth2 / OpenID Connect
- [ ] Session-based Auth
- [ ] Multi-Factor Authentication (MFA)

### Authorization
- [ ] RBAC (Role-Based Access Control)
- [ ] ABAC (Attribute-Based Access Control)
- [ ] Permission Hierarchies

### Web Security
- [ ] OWASP Top 10
- [ ] SQL Injection Prevention
- [ ] XSS & CSRF Protection
- [ ] Rate Limiting & DDoS Prevention
- [ ] CORS Configuration
- [ ] HTTPS / SSL/TLS

### Data Security
- [ ] Encryption at Rest & in Transit
- [ ] Password Hashing (bcrypt, argon2)
- [ ] Environment Variables & Secrets
- [ ] Data Sanitization

### DevSecOps
- [ ] Dependency Vulnerability Scanning
- [ ] SAST / DAST Tools
- [ ] Secrets Management
- [ ] Security Headers

## Notes

| Catatan | Isi |
|---------|-----|
| [🔒 RBAC & Auth](RBAC%20&%20Auth.md) | RBAC multi-peran, auth JWT, bcrypt, Electron security |
| [🔐 Secrets & Credential Leak Prevention](../../Standards/Secrets%20&%20Credential%20Leak%20Prevention.md) | Aturan pencegahan secret leak sebelum commit/push, deteksi, dan respons insiden |

## Related

| Link | Untuk |
|------|-------|
| [API](../../Agents/Backend/API.md) | API authentication patterns |
| [Review PR](../../Workflows/Review%20PR.md) | Security code review |
| [Coding Standard](../../Standards/Coding%20Standard.md) | Security coding conventions |

---

*Gunakan template di bawah untuk menambah catatan baru:*

```markdown
# [Topic Name]

> *Deskripsi singkat*

## Threat Model

## Implementation

## Checklist

## References
```
