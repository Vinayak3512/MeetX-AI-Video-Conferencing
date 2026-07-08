# NON_FUNCTIONAL_REQUIREMENTS.md

All items `[Planned]`.

## Performance
- **NFR-PERF-1**: API responses for non-AI, non-media endpoints should return within 300ms under normal load.
- **NFR-PERF-2**: WebRTC signaling round-trip (offer→answer relay) should complete within 1 second on a stable connection.
- **NFR-PERF-3**: The frontend shall use lazy loading/code-splitting for non-critical routes to keep initial load fast.

## Scalability
- **NFR-SCALE-1**: The API layer shall be stateless so it can run behind a load balancer across multiple instances.
- **NFR-SCALE-2**: Socket.io shall be configured for a Redis adapter (or equivalent) when scaling beyond a single instance, to keep room/presence state consistent across nodes (documented as a near-term enhancement in `RISKS_AND_FUTURE.md`).
- **NFR-SCALE-3**: The default WebRTC topology (mesh) is acceptable for small meetings; an SFU migration path is documented for larger group sizes.

## Security
- Full detail in `SECURITY.md`. Summary: JWT-based auth with refresh rotation, RBAC, input validation, rate limiting, Helmet headers, CORS policy, encrypted secrets, and audit logging.

## Reliability & Availability
- **NFR-REL-1**: The system shall attempt automatic WebRTC/socket reconnection on transient disconnects without requiring the user to rejoin manually.
- **NFR-REL-2**: Critical write paths (meeting creation, auth) shall have server-side validation and consistent error responses even if a downstream service (e.g. Cloudinary, AI provider) is unavailable.

## Usability
- **NFR-USE-1**: The frontend shall be responsive across desktop, tablet, and mobile viewport widths.
- **NFR-USE-2**: The UI shall support a light/dark theme system.
- **NFR-USE-3**: Error states shall present clear, actionable messaging rather than raw error codes.

## Maintainability
- **NFR-MAINT-1**: Backend code shall follow the layered MVC + service pattern described in `ARCHITECTURE.md` to keep business logic testable independent of Express.
- **NFR-MAINT-2**: Coding standards and naming conventions (see `CODING_STANDARDS.md`, `NAMING_CONVENTIONS.md`) shall be enforced via linting where possible.

## Compatibility
- **NFR-COMPAT-1**: The application shall support the latest two major versions of Chrome, Firefox, Edge, and Safari with WebRTC support.

## Observability
- **NFR-OBS-1**: The backend shall use structured logging with request IDs traceable across REST and Socket.io events.
- **NFR-OBS-2**: Production deployment shall include basic uptime/error monitoring (detailed in `DEPLOYMENT.md`).
