# ENV_VARIABLES.md

> All secrets go in `.env` (gitignored). `.env.example` mirrors this list with placeholder values.

## Server

| Variable | Purpose |
|---|---|
| `NODE_ENV` | `development` \| `staging` \| `production` |
| `PORT` | API server port |
| `MONGODB_URI` | MongoDB Atlas connection string |
| `JWT_ACCESS_SECRET` | Signing secret for access tokens |
| `JWT_REFRESH_SECRET` | Signing secret for refresh tokens |
| `JWT_ACCESS_EXPIRES_IN` | Access token TTL (e.g. `15m`) |
| `JWT_REFRESH_EXPIRES_IN` | Refresh token TTL (e.g. `7d`) |
| `GOOGLE_CLIENT_ID` | Google OAuth client ID |
| `GOOGLE_CLIENT_SECRET` | Google OAuth client secret |
| `GOOGLE_CALLBACK_URL` | OAuth redirect URI |
| `SMTP_HOST` | Nodemailer SMTP host |
| `SMTP_PORT` | Nodemailer SMTP port |
| `SMTP_USER` | SMTP auth user |
| `SMTP_PASSWORD` | SMTP auth password |
| `EMAIL_FROM` | Default "from" address for outgoing mail |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary account identifier |
| `CLOUDINARY_API_KEY` | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret |
| `AI_PROVIDER_API_KEY` | Gemini/OpenAI API key |
| `AI_PROVIDER_MODEL` | Model identifier used for AI features |
| `STUN_SERVER_URL` | STUN server for WebRTC |
| `TURN_SERVER_URL` | TURN server for WebRTC fallback |
| `TURN_USERNAME` | TURN credential |
| `TURN_PASSWORD` | TURN credential |
| `CLIENT_URL` | Frontend origin, used for CORS + email links |
| `RATE_LIMIT_WINDOW_MS` | Rate limiter window |
| `RATE_LIMIT_MAX` | Max requests per window |
| `REDIS_URL` | (Future) Redis adapter for Socket.io scaling |

## Client

| Variable | Purpose |
|---|---|
| `VITE_API_BASE_URL` | Base URL for REST API |
| `VITE_SOCKET_URL` | Base URL for Socket.io connection |
| `VITE_GOOGLE_CLIENT_ID` | Google OAuth client ID (public) |
| `VITE_STUN_SERVER_URL` | STUN server URL for client-side WebRTC config |
| `VITE_APP_ENV` | `development` \| `staging` \| `production` |

## Rules
- Never commit real values — only `.env.example` with placeholders is checked into git.
- Any new variable added during implementation must be added to both the relevant `.env.example` and this document.
