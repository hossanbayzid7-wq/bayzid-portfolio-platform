# Bayzid Portfolio and Digital Asset Platform

A production-oriented personal portfolio and private digital asset management platform for graphic designer **Bayzid Hossain**.

## Platform capabilities

- Apple-inspired public portfolio, case studies, services, resume, testimonials, skills, awards, FAQ, gallery, and contact experience
- Owner-only Supabase authentication and protected admin dashboard
- PostgreSQL and Prisma metadata catalog designed for more than 100,000 assets
- Cloudflare R2 originals, versions, optimized derivatives, private backups, and S3-compatible signed operations
- Standard and resumable multipart upload workflows
- SHA-256 and perceptual duplicate detection
- Automatic thumbnails, previews, WebP, and AVIF conversion through Sharp
- Bulk rename, metadata, lifecycle, ZIP download, and CSV import/export operations
- Metadata templates, asset versions, archive, Trash, restoration, analytics, and audit logs
- Durable PostgreSQL queue with retries, row locking, stale-worker recovery, and Vercel Cron processing
- Persistent rate limiting, file signature verification, CSRF-origin protection, security headers, structured logging, and monitoring webhook support
- Docker standalone runtime, GitHub Actions CI/CD, sitemap, robots, PWA manifest, and accessible light/dark/system themes

## Quick start

```bash
cp .env.example .env.local
npm install --registry=https://registry.npmjs.org
npx prisma format
npx prisma generate
npx prisma migrate deploy
npm run check
npm run dev
```

Open `http://localhost:3000`. The private dashboard is at `/admin`.

## Documentation

- [Complete installation and deployment](docs/FINAL-INSTALLATION-GUIDE.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Phase 4 enterprise operations](docs/PHASE4-ENTERPRISE-OPERATIONS.md)
- [Security audit](docs/SECURITY-AUDIT.md)
- [Testing instructions](docs/TESTING.md)
- [Production operations](docs/OPERATIONS.md)

## Required services

- Node.js 20+
- Supabase Authentication
- PostgreSQL through Supabase or another managed provider
- Cloudflare R2
- Vercel, or Docker-compatible infrastructure

## Quality gate

```bash
npm run lint
npm run typecheck
npm test
npm run build
```

`npm run check` executes the complete gate. GitHub Actions runs the same checks before deployment.

## License

Private commercial project. Add an explicit license before redistribution or resale.
