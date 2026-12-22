# CI/CD and Security

## CI-Gated Deployment Pipeline (`.github/workflows/ci.yml`)

- **Branch Protection (`main`)**: Pull requests into `main` require all checks to pass:
  - `backend`: `20` `pytest` unit/schema tests.
  - `frontend`: TypeScript check (`tsc`) and Next.js production build (`next build`).
  - `CodeQL`: Static security analysis for Python and JavaScript/TypeScript.
- **No Auto-Deploy on Push**: `frontend/vercel.json` disables Vercel's automatic Git deployments on `main`, and Render auto-deploy is disabled.
- **Production Deploy Job**: Only after CI passes on `main`, the `deploy` job (in the `production` GitHub environment) triggers:
  - `VERCEL_DEPLOY_HOOK`
  - `RENDER_API_DEPLOY_HOOK`
  - `RENDER_WORKER_DEPLOY_HOOK`

## Automation Workflows

- `.github/workflows/release.yml`: Publishes GitHub Releases automatically when pushing `v*` tags.
- `.github/workflows/keepalive.yml`: Scheduled 3-day ping to keep the free-tier Supabase instance active.
- `.github/dependabot.yml`: Grouped dependency updates for backend, frontend, and GitHub Actions (ignoring Docker and major-version bumps).
- **Secret Scanning & Push Protection**: Enabled on the repository to block accidental credential commits.

## Runtime Access Control & Rate Limiting

- **Invite Access Codes (`ACCESS_CODES`)**: Protected requests validate `X-Access-Code` header or `?code=` query parameter.
- **Redis Sliding-Window Rate Limits**:
  - Chat: `30/min` per tenant and `15/min` per IP.
  - Uploads: `5/hr` per IP.
