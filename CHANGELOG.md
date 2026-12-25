# Changelog

All notable changes to the MeowBox documentation and service are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

### Changed
- Permanent links removed: every upload now expires (2 hours / 24 hours / 2 days / 7 days, 7 days by default); `ttl` values outside the allowed set fall back to 7 days
- Storage cleaned: all existing files and links were deleted (storage reset)
- API writings removed from website and docs (API guide page, API mentions and reference docs deleted); the endpoint itself is unchanged and remains the website's own upload/dashboard system
- Storage is now KV-only with transparent gzip compression: new uploads are compressed before KV storage when smaller and decompressed on download (original bytes served); Telegram is no longer used for new file storage (legacy files serve until expiry)
- KV near-capacity eviction: when KV approaches its 950 MB soft cap, soonest-expiring files (2h/24h/2d) are evicted first, then barely-opened (0–2 views) 7-day files, before uploads are rejected with 503
- Security hardening: per-user daily limit of 30 links/day (by userhash), per-browser daily limit of 30 links/day (browser fingerprint: canvas/WebGL/screen signals, stored locally), Cloudflare Turnstile verification on anonymous uploads, and IP-fallback daily limit for unattributed uploads
- Turnstile reliability: fresh challenge is fetched when the upload popup opens and at upload time; expired/reused tokens automatically retry once with a new challenge instead of failing; JS asset cache reduced to 5 minutes
- Landing polish: Simple feature text left-aligned in its column, Secure illustration label grouped under the shield, permanent text labels under every wheel disc, larger step-card copy with tighter padding, feature highlights shown as plain captions instead of pill buttons, and an explicit "or browse files" button in the drop zone

## [1.0.0] - 2026-10-30

### Service Launch
- Core file upload & direct links (`/f/xxxxxx`)
- Anonymous uploads (no signup required)
- Expiring links: 2 h / 24 h / 2 d / 7 d + permanent default
- Hash-based malware checks (AlienVault OTX by default; optional MalwareBazaar/VirusTotal)
- Free accounts: dashboard, albums, delete control
- REST API (`/user/api.php`) with 8 `reqtype` actions
- Rate limits: upload, view, login, signup
- Storage tiers: Cloudflare KV + Telegram-backed private channel
- Cron purge (every 15 min) for expired files & sessions
- HTTPS everywhere, HSTS 1y, strict CSP, security headers

### SEO & Discovery
- Sitemap.xml covering all public pages, `lastmod` on deploy
- IndexNow automatic submission on deploy
- JSON-LD: Organization, WebSite, WebApplication, SoftwareApplication, HowTo, FAQPage, BreadcrumbList
- Redirects: `*.workers.dev` & `www` → canonical (301 + `X-Robots-Tag: noindex, nofollow`)
- `robots.txt`, `browserconfig.xml`, `.well-known/security.txt`
- Canonical URLs, Open Graph, Twitter Cards, msapplication tiles

### Documentation (This Repo)
- Professional README with badges, quick start, links
- `docs/how-it-works.md` — architecture, request lifecycle, storage, malware checks, limits
- `docs/api.md` — full API reference with curl examples
- `docs/limits.md` — complete limits table with rationale
- `docs/faq.md` — 20+ questions answered
- `docs/architecture.md` — tech stack, data model, storage tiers, malware checks, cron, security boundaries
- `docs/privacy.md` — data collected, retention, rights, contact
- `docs/seo.md` — sitemap, IndexNow, JSON-LD, meta tags, monitoring checklist
- `docs/roadmap.md` — planned features through 2027+
- `docs/deployment.md` — how to deploy your own instance
- `docs/support.md` — help channels, bug/feature templates, abuse/security reporting
- `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md`, `LICENSE`, `CHANGELOG.md`
- GitHub issue templates (bug, feature), PR template, dependabot config

---

## [Unreleased]

### Planned (see Roadmap)
- WebP auto-conversion
- Folder upload (zip → folder index)
- WebDAV endpoint
- Client SDKs (Python, Go, Node, Rust)
- R2 migration (replace the Telegram tier)
- Admin dashboard
- OpenAPI 3.0 spec + Swagger UI
- Email verification / password reset / 2FA
- API keys (scoped, revocable)

---

## Versioning Notes

- **Service version** ≠ **Docs repo version** — the service is continuously deployed; docs versions mark documentation milestones.
- Breaking API changes: 90-day notice via `CHANGELOG.md`, GitHub releases, and `X-API-Deprecation` header.
- Link format `/f/<short>` is permanent — never changed.