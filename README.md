# George Dallas Website

> **Offline since 20 December 2026** to save money. The code, the content and the images are kept. To bring the site back, follow [`docs/runbooks/bring-the-site-back.md`](docs/runbooks/bring-the-site-back.md).

Personal website and publishing hub for George Dallas.

This project is intended to be more than a static personal homepage. It is a public website backed by a private, enjoyable, database-powered CMS so that writing, updating, publishing, importing, and maintaining content feels easy enough to do regularly.

Public site principle:

> Fast, accessible, SEO-friendly, static-first, and polished.

Admin/CMS principle:

> Calm, structured, pleasant, and powerful enough that George can update the site without editing code.

---

## Source documents

Codex and human contributors should read these documents before making architectural decisions:

```text
docs/personal-website-hub-requirements.pdf
docs/personal-website-database-architecture-addendum.md
CODEX_RULESET.md
CODEX_IMPLEMENTATION_TICKETS.md
docs/adr/2026-06-11-default-architecture.md
```

If filenames differ, use the matching requirements document and database architecture addendum in `docs/`.

Current document inventory:

- `CODEX_RULESET.md` defines the project guardrails.
- `CODEX_IMPLEMENTATION_TICKETS.md` is the ordered implementation backlog.
- `docs/README.md` tracks required source documents and notes any missing inputs.
- `docs/adr/` contains architecture decision records.

---

## Target architecture

The target architecture is:

```text
Astro public website
Payload CMS admin/backend
PostgreSQL database
S3 media storage
Lambda container backend hosting (see docs/adr/2026-06-12-cms-lambda-hosting.md)
S3 + CloudFront frontend hosting
EventBridge / Lambda / SQS background jobs
Amazon SES for email
AWS Secrets Manager for secrets
CloudFront CDN
GitHub Actions CI/CD
AWS CDK or Terraform infrastructure
```

The public website should be static-first. The CMS/admin should be dynamic and database-backed.

---

## Repository structure

Expected structure:

```text
.
├── apps/
│   ├── site/        # Astro public website
│   └── cms/         # Payload CMS admin + API
├── packages/
│   └── shared/      # Shared types, schemas, validators, SEO helpers
├── scripts/         # Importers, maintenance jobs, developer scripts
├── infra/           # AWS CDK or Terraform infrastructure
├── docs/            # Requirements, architecture, runbooks, ADRs
├── .github/         # GitHub Actions workflows and PR templates
├── CODEX_RULESET.md
└── README.md
```

The repo is a pnpm workspace. The Astro public site (`apps/site`), the Payload CMS (`apps/cms`), the publishing worker (`apps/worker`), and the CDK infrastructure (`infra`) are all implemented; `packages/shared` holds the logic they share. `docs/playbook.md` is the architecture and operations playbook, and `AGENTS.md` is the condensed reference for AI agents.

---

## Local development commands

Install workspace metadata:

```bash
pnpm install
```

Start local PostgreSQL and MinIO:

```bash
pnpm local:up
```

Reset local services and volumes:

```bash
pnpm local:reset
```

Seed local placeholder data:

```bash
pnpm seed
```

Run the same quality gates as CI:

```bash
pnpm lint
pnpm typecheck
pnpm test
pnpm build
```

Run the CMS locally:

```bash
pnpm --filter @georgedallas/cms dev
```

The CMS runs on `http://localhost:3000` with the admin at `http://localhost:3000/admin` and a health check at `http://localhost:3000/api/health`. Public contact form submissions post to `http://localhost:3000/api/contact` and are reviewed in the admin inbox.

Run the public site:

```bash
pnpm --filter @georgedallas/site dev
```

The public site runs on `http://localhost:4321`. Building against a live CMS uses `CMS_API_URL` (unset, pages render their empty states).

---

## Environment variables

Copy `.env.example` to `.env.local` for local development. `.env.local` is ignored by Git.

Required local variables:

- `APP_ENV=local`
- `PUBLIC_SITE_URL`
- `CMS_PUBLIC_URL`
- `MEDIA_PUBLIC_URL`
- `DATABASE_URL`
- `S3_ENDPOINT`
- `S3_REGION`
- `S3_BUCKET`
- `S3_ACCESS_KEY_ID`
- `S3_SECRET_ACCESS_KEY`
- `PAYLOAD_SECRET`
- `SESSION_SECRET`

Environment validation lives in `packages/shared/src/config.ts`. Local and development configuration must not use production database URLs. The contact inbox and public form are documented in `docs/runbooks/contact-form.md`.

The public bookshelf and CMS book workflow are documented in `docs/runbooks/bookshelf.md`.
The public timeline and CMS timeline workflow are documented in `docs/runbooks/timeline.md`.

---

## Local service defaults

PostgreSQL:

```text
host: localhost
port: 5432
database: georgedallas_local
user: george
password: george-local-password
```

MinIO:

```text
S3 endpoint: http://localhost:9000
console: http://localhost:9001
bucket: georgedallas-local-media
access key: local-minio
secret key: local-minio-password
```

These are local-only placeholder values and must not be reused for development or production AWS resources.

---

## CI and repository governance

Pull requests into `develop` and `main` run `.github/workflows/ci.yml`.

CI runs:

```bash
pnpm install --frozen-lockfile
pnpm lint
pnpm typecheck
pnpm test
pnpm build
```

Branch protection settings are documented in `docs/runbooks/github-branch-protection.md`. Both `develop` and `main` should require George's manual approval, passing CI, resolved conversations, disabled force pushes, and disabled protected-branch deletion.

Repository security guidance is in `SECURITY.md`. Dependabot and dependency review are configured in `.github/`.

Post-launch maintenance — automated checks, review cadences, secret rotation, and incident basics — is documented in `docs/runbooks/maintenance.md`; the production cutover record is `docs/runbooks/launch-checklist.md`.

Infrastructure runbooks:

- `docs/runbooks/maintenance.md`
- `docs/runbooks/infrastructure.md`
- `docs/runbooks/infra-security.md`
- `docs/runbooks/database-infrastructure.md`
- `docs/runbooks/database-backup-restore.md`
- `docs/runbooks/media-storage.md`
- `docs/runbooks/cost-controls.md`

Database backup policy:

- production database backups retain 30 days
- development database backups retain 7 days
- production deletion protection is enabled
- production database deletion or replacement uses a snapshot policy
- destructive migrations require a recent backup/snapshot and rollback notes

Media storage policy:

- dev/prod media buckets are separate
- S3 buckets block public access
- public delivery goes through CloudFront
- production media bucket versioning is enabled
- CMS media writes are limited to documented media prefixes

---

## Environments

The project uses three environments.

### Local

Used for day-to-day development.

Local development should use:

- local Node.js runtime
- Docker Compose for PostgreSQL
- LocalStack or MinIO for S3-compatible media testing where practical
- local `.env.local` files
- safe seed data

Local development must not connect to the production database by default.

### Development

The development AWS environment is used to test changes before production.

Recommended URLs:

```text
dev.georgedallas.com
cms-dev.georgedallas.com
```

The development environment has its own database, media bucket, secrets, CMS service, and frontend deployment.

### Production

The production AWS environment is the live public website and live CMS.

Recommended URLs:

```text
georgedallas.com
www.georgedallas.com
cms.georgedallas.com
```

Production must have separate infrastructure, stricter permissions, protected deployment, and stronger backup settings.

---

## Development workflow

All work should happen through pull requests.

Do not commit directly to `main` or `develop`.

Branch naming:

```text
feature/<short-description>
fix/<short-description>
chore/<short-description>
infra/<short-description>
```

Standard flow:

```text
feature branch
  ↓
open PR into develop
  ↓
CI tests run
  ↓
George manually approves PR
  ↓
merge into develop
  ↓
automatic deployment to dev
  ↓
George tests dev
  ↓
open PR into main
  ↓
CI tests run
  ↓
George manually approves PR
  ↓
merge into main
  ↓
production deployment
```

A pull request cannot be merged unless required tests pass.

---

## Required PR checks

Every PR into `develop` or `main` must pass CI.

Minimum required checks:

```bash
pnpm install --frozen-lockfile
pnpm lint
pnpm typecheck
pnpm test
pnpm build
```

End-to-end Playwright smoke tests run as a separate `E2E Smoke` CI job and locally:

```bash
pnpm --filter @georgedallas/site e2e:install   # one-time: download Chromium
pnpm e2e                                        # build against a mock CMS + run smoke tests
```

They cover every public route, navigation, the discoverability endpoints, and end-to-end draft/private/future content exclusion, with opt-in CMS health/admin-login specs. See `docs/runbooks/e2e-testing.md`.

As the project matures, CI should also include:

- unit tests
- integration tests
- Playwright smoke tests
- accessibility checks
- database migration validation
- broken link checks where practical
- dependency/security review

Do not weaken tests or branch protections to merge a PR.

---

## Deployment process

Deployments are triggered by accepted PRs and branch merges, not by local manual deploys.

### Dev deploy

A merge into `develop` triggers deployment to the development AWS environment via `.github/workflows/deploy-dev.yml`.

Dev deployment currently:

1. assumes the dev deploy role through GitHub OIDC (no long-lived keys)
2. runs `cdk deploy dev-foundation dev-cms-cert dev-cms dev-site-cert dev-site`, which builds the CMS container image, pushes it to the CDK assets ECR repository, and updates the Lambda-based CMS (see `docs/runbooks/cms-hosting.md`)
3. runs committed database migrations automatically on CMS startup
4. smoke-tests `https://cms-dev.georgedallas.com/api/health`
5. builds the Astro site against the live dev CMS, syncs it to the site bucket, invalidates CloudFront, and smoke-tests `https://dev.georgedallas.com`

### Production deploy

A merge into `main` triggers deployment to production (workflow lands with GDW-015).

Production deployment should:

1. use GitHub Actions production environment protection
2. require George approval where configured
3. verify or create a recent database backup before risky migrations
4. run production migrations safely
5. deploy the CMS/API to the production CMS stack
6. build the Astro site using production CMS content
7. deploy the site to production frontend hosting
8. invalidate CloudFront cache if applicable
9. run smoke tests against production URLs

---

## Database and backup policy

The primary database is PostgreSQL.

Recommended AWS options:

- Aurora PostgreSQL Serverless v2 for the long-term AWS-native target
- RDS PostgreSQL if simpler or cheaper during early development

Production database requirements:

- automated backups enabled
- point-in-time recovery enabled where supported
- default target retention: 30 days
- deletion protection enabled
- final snapshot on deletion
- pre-migration backup/snapshot before risky migrations
- documented restore process
- periodic restore test

Development database requirements:

- separate from production
- automated backups where practical
- shorter retention acceptable
- not treated as the source of truth

Media bucket requirements:

- production S3 versioning enabled
- public access blocked by default
- least-privilege write access
- CloudFront or approved public delivery path for public media

No system can literally guarantee data can never be lost, but this project should be designed so accidental data loss is unlikely and recovery is tested.

---

## Local setup

Install dependencies:

```bash
pnpm install
```

Copy environment variables:

```bash
cp .env.example .env.local
```

Start local services:

```bash
docker compose up -d
```

Run the app locally:

```bash
pnpm dev
```

Run checks before opening a PR:

```bash
pnpm lint
pnpm typecheck
pnpm test
pnpm build
```

Exact commands may evolve as the repo is implemented. When commands change, update this README in the same PR.

---

## Content and publishing rules

The public site should only render content that is public and published.

Content should not appear on the production public site unless it satisfies the equivalent of:

```text
status = "published"
publishedAt <= now()
visibility = "public"
```

Drafts, private notes, import issues, contact messages, subscribers, analytics, and admin-only data must never be included in production public builds.

---

## WordPress import

Existing WordPress blog content should be imported through a repeatable import process.

Preferred source:

```text
WordPress REST API
```

Scraping should only be used as a fallback.

The import process should:

- preserve original WordPress IDs where possible
- preserve original URLs where possible
- download and relink media into S3
- create redirects for old URLs
- flag cleanup issues
- support review before publishing
- avoid automatically publishing imported content without George approving the workflow

A proof of concept lives in `apps/cms/scripts/wordpress-import/` (run with `pnpm --filter @georgedallas/cms import:wordpress`). It fetches posts from the WordPress REST API, imports a small subset into a local/dev CMS as private drafts preserving the original ID and URL, flags shortcodes/embeds it cannot convert, and is idempotent. The full media/redirect/review pipeline is a later ticket. See `docs/runbooks/wordpress-import.md`.

---

## Security rules

Do not commit secrets.

Use:

- `.env.example` for variable names only
- `.env.local` for local secrets
- AWS Secrets Manager for deployed secrets
- GitHub Environments or AWS OIDC for deployment permissions

Production rules:

- production database must not be publicly exposed
- production S3 bucket should be private by default
- CMS admin route must be protected
- least-privilege IAM should be used
- draft/private/admin data must not be exposed publicly

---

## Accessibility and quality

Target WCAG 2.2 AA where practical.

Preserve or improve:

- semantic HTML
- keyboard navigation
- visible focus states
- readable typography
- color contrast
- alt text support
- responsive layouts
- form labels and validation messages
- reduced-motion support where animations exist

Accessibility is part of the definition of done — every UI change preserves or improves it.

- Automated baseline checks run in CI via `pnpm test` (`apps/site/src/accessibility.test.mjs`): document language, skip link, `main` landmark, visible focus states, reduced-motion support, image `alt`, no positive `tabindex`, native interactivity, and `rel="noopener"` on new-tab links.
- The manual review checklist and the colour-contrast audit live in `docs/runbooks/accessibility.md`. Automation does not replace the manual pass.

---

## PR checklist

Before requesting review, confirm:

- [ ] The change follows `CODEX_RULESET.md`.
- [ ] The change supports the static-first public site and database-backed CMS architecture.
- [ ] Local checks pass.
- [ ] Tests were added or updated where appropriate.
- [ ] No secrets are committed.
- [ ] Dev and prod separation is preserved.
- [ ] Draft/private/admin data cannot leak into public builds.
- [ ] Database migrations are safe and documented.
- [ ] README/docs were updated if workflow, commands, env vars, infra, or deployment changed.
- [ ] Accessibility was preserved or improved.
- [ ] George manually approves before merge.

---

## Codex instructions

Codex should use `CODEX_RULESET.md` as its main working ruleset.

Codex must not:

- push directly to `main` or `develop`
- bypass PR review
- bypass tests
- weaken CI to make a PR pass
- commit secrets
- connect local/dev work to the production database by default
- expose drafts or admin-only data publicly
- make destructive data changes without backup and recovery notes

When in doubt, prefer a smaller PR with tests and documentation.
