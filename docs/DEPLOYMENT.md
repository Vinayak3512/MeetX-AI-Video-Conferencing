# DEPLOYMENT.md — Deployment Planning

## Target Infrastructure

| Component | Service |
|---|---|
| Backend API + Socket.io server | Render (Web Service) |
| Frontend (React build) | Render (Static Site) or a CDN-backed static host |
| Database | MongoDB Atlas (managed cluster) |
| Media/file storage | Cloudinary |
| TURN server | Managed TURN provider (or self-hosted coturn) — decision documented in `RISKS_AND_FUTURE.md` |
| CI/CD | GitHub Actions |

## Environments
- **Development** — local machines, `.env` with local/sandbox credentials.
- **Staging** — deployed from `develop` branch (per `GIT_STRATEGY.md`), mirrors production config with sandbox third-party keys.
- **Production** — deployed from `main` branch, real credentials, monitoring enabled.

## Deployment Flow

```
git push → GitHub Actions CI
              ├─ lint
              ├─ test (unit + integration)
              ├─ build (client + server)
              └─ on success:
                    develop → auto-deploy to Staging (Render)
                    main    → auto-deploy to Production (Render)
```

## CI/CD Pipeline (GitHub Actions) — Stages
1. **Install** — cache and install dependencies for `client/` and `server/`.
2. **Lint** — ESLint + Prettier check.
3. **Test** — run unit and integration test suites.
4. **Build** — build React production bundle; verify server boots.
5. **Security scan** — `npm audit` (or equivalent) gate.
6. **Deploy** — trigger Render deploy hook for the target environment.

## MongoDB Atlas Setup
- Dedicated cluster per environment (or separate databases within a shared cluster for dev/staging).
- IP allowlist restricted to Render's egress IPs / VPC peering in production.
- Automated daily backups enabled.
- Indexes applied per `DATABASE.md` relationship/query patterns before go-live.

## Cloudinary Setup
- Separate folders/presets per environment (`meetx-dev/`, `meetx-staging/`, `meetx-prod/`) to avoid asset collisions.
- Upload presets restrict allowed file types/sizes matching `SECURITY.md`.

## Render Configuration
- Backend: Node web service, auto-deploy on push to configured branch, health check route (e.g. `GET /health`).
- Frontend: static site build (`npm run build`), served with SPA fallback routing for React Router.
- Environment variables configured directly in Render's dashboard per environment (never committed) — matching `ENV_VARIABLES.md`.

## Monitoring & Logging
- Structured server logs (see `CODING_STANDARDS.md`) shipped to Render's log stream at minimum; external log aggregation (e.g. Logtail/Datadog) considered as a future enhancement.
- Uptime checks on the API health endpoint and frontend root.
- Error tracking (e.g. Sentry) considered as a future enhancement — see `RISKS_AND_FUTURE.md`.

## Production Checklist
- [ ] All environment variables set for production (see `ENV_VARIABLES.md`)
- [ ] MongoDB Atlas backups + indexes verified
- [ ] Cloudinary production preset restricted appropriately
- [ ] TURN server credentials configured and tested from an external network
- [ ] CI pipeline green on `main`
- [ ] Security checklist in `SECURITY.md` completed
- [ ] Health check endpoint responding
- [ ] Rollback plan documented (Render deploy history / previous build)

## Rollback Strategy
Render retains previous deploy builds; rollback is a redeploy of the last known-good build/tag. Database migrations (if any are introduced later) should be additive/backward-compatible to keep rollback safe.
