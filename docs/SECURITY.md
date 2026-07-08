# SECURITY.md — Security Planning

All items `[Planned]`.

## Authentication & Session Security
- Passwords hashed with bcrypt (or argon2) — never stored in plaintext.
- JWT access tokens short-lived (~15m); refresh tokens longer-lived (~7d), rotated on use, and stored as httpOnly, secure, sameSite cookies (or securely in memory on the client, not localStorage, to reduce XSS exposure).
- Refresh tokens tracked server-side (per device/session) so they can be revoked on logout or suspicious activity.
- OTP/email verification tokens are single-use and time-limited.
- Google OAuth uses standard authorization code flow; no client secrets exposed to the frontend.

## Authorization
- Role-based access control (RBAC) middleware enforced on every protected route, checking platform/org/team/meeting-scoped roles as defined in `USER_ROLES.md`.
- Meeting host-only actions (lock, mute-all, remove participant, start recording) re-validated server-side, not trusted from client state.

## Input Validation & Injection Protection
- All request bodies/params/query validated against schemas (Joi/Zod) before reaching business logic.
- Mongoose parameterized queries only — no raw string concatenation into queries.
- File uploads restricted by MIME type and size limit at the Multer layer before forwarding to Cloudinary.

## Transport & Headers
- HTTPS enforced in all non-local environments.
- Helmet middleware for standard security headers (CSP, X-Frame-Options, HSTS, etc.).
- CORS restricted to known client origins (`CLIENT_URL`), not wildcard, for any route that accepts credentials.

## Rate Limiting & Abuse Prevention
- Global rate limiter on the API (configurable via `RATE_LIMIT_WINDOW_MS` / `RATE_LIMIT_MAX`).
- Stricter limits on sensitive endpoints: login, OTP request, password reset request.
- Socket connection/event rate limiting to prevent chat/whiteboard event flooding.

## Data Protection
- Secrets managed via environment variables only, never committed (`ENV_VARIABLES.md`).
- Cloudinary URLs for private/sensitive files signed/expiring rather than public where appropriate.
- Sensitive fields (password hashes, tokens) excluded from API responses via explicit serialization (Mongoose `toJSON` transforms).

## WebRTC-Specific Security
- TURN credentials short-lived/rotated rather than static, to prevent relay abuse.
- Meeting join requires a valid meeting ID + (password or invite token); waiting room adds a host-approval gate.
- Signaling messages validated to ensure the sender is an authenticated participant of that meeting room before relaying.

## Auditing & Monitoring
- `activityLogs` collection (see `DATABASE.md`) records admin actions, auth events (login, password reset, role changes), and meeting host actions.
- Production logging excludes PII/secrets from log output.

## Dependency & Infrastructure Security
- Dependency vulnerability scanning as part of CI (`npm audit` or equivalent) — see `DEPLOYMENT.md`.
- MongoDB Atlas network access restricted (IP allowlist or VPC peering) rather than open to `0.0.0.0/0` in production.

## Security Checklist (Pre-Launch)
- [ ] All secrets rotated from development defaults
- [ ] Rate limiting enabled on auth + AI endpoints
- [ ] Helmet + CORS verified in production config
- [ ] RBAC tested for every role in `USER_ROLES.md`
- [ ] Dependency audit clean or exceptions documented
- [ ] TURN credentials short-lived and verified
- [ ] Audit logging verified end-to-end
