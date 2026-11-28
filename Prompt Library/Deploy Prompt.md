# 🌐 Deploy Prompt

> **Fokus:** Setup deployment, CI/CD, dan infrastructure untuk project.

## Template

```
Tolong setup deployment untuk project berikut.

## Project Info
- **Stack:** [Node.js/Python/Go + framework]
- **Database:** [PostgreSQL/MongoDB/dll]
- **Hosting:** [VPS/Docker/Cloud Run/EC2/Vercel]
- **Domain:** [jika ada]
- **Current State:** [lokal / staging / production]

## Requirements
1. Production-ready deployment
2. Environment variables management
3. Database migration strategy
4. SSL/HTTPS setup
5. CI/CD pipeline
6. Monitoring & logging
7. Backup strategy

## Constraints
- Zero-downtime deployment preferred
- Environment-specific configs (.env)
- Secrets management (jangan hardcode)
- Health check endpoint
- Rollback strategy
```

## Contoh

```
Tolong setup deploy Node.js + PostgreSQL app ke VPS:
- Stack: Express + Prisma + PostgreSQL
- Hosting: Ubuntu VPS (DigitalOcean)
- Domain: api.example.com

Requirements:
- Docker Compose setup
- GitHub Actions CI/CD
- Let's Encrypt SSL via Caddy
- Database backup (daily)
- Health check endpoint
- Rollback via git tag
```

---

*Related: [Deploy](../Workflows/Deploy.md), [Setup Project](../Workflows/Setup%20Project.md), [Documentation](../Skills/Documentation.md)*
