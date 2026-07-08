# ARCHITECTURE.md — System Architecture

## 1. High-Level System Architecture

```
                         ┌───────────────────────────┐
                         │        Client (React)      │
                         │  Redux Toolkit + Axios +    │
                         │  Socket.io Client + WebRTC  │
                         └──────────────┬──────────────┘
                                        │ HTTPS (REST)          │ WSS (Socket.io)
                                        ▼                       ▼
                         ┌───────────────────────────────────────────┐
                         │            Node.js / Express API           │
                         │  Controllers → Services → Models (Mongoose)│
                         │  Socket.io Server (signaling, chat, presence)│
                         └──────┬───────────────┬───────────────┬─────┘
                                │               │               │
                     ┌──────────▼─────┐ ┌───────▼──────┐ ┌──────▼───────┐
                     │  MongoDB Atlas  │ │  Cloudinary   │ │  AI Provider  │
                     │  (Mongoose ODM) │ │ (media/files) │ │ (Gemini/OpenAI)│
                     └─────────────────┘ └───────────────┘ └───────────────┘

           WebRTC peer connections negotiated via signaling above,
           media flows directly peer-to-peer (or via TURN relay when needed):

     Client A  ⇄  STUN/TURN  ⇄  Client B
        (video/audio/screen-share media path, bypasses the app server)
```

## 2. Frontend Architecture

**Pattern:** Atomic Design (atoms → molecules → organisms → templates → pages), with Redux Toolkit slices per feature domain (auth, meetings, chat, whiteboard, ai, admin).

```
src/
├── components/       # atoms, molecules, organisms (Atomic Design)
├── pages/             # route-level views composed from organisms
├── features/          # Redux Toolkit slices + thunks per domain
├── routes/            # React Router config + ProtectedRoute wrapper
├── hooks/              # custom hooks (useSocket, useWebRTC, useAuth)
├── services/           # Axios instances + API modules per domain
├── sockets/             # Socket.io client setup and event handlers
└── utils/
```

**Data flow:** Component → dispatch thunk (Redux Toolkit) → `services/*.js` (Axios) → API → response normalized into slice state → component re-renders via `useSelector`. Real-time events flow separately: `sockets/*` listeners dispatch the same slices, so REST and socket data converge in one state tree.

## 3. Backend Architecture

**Pattern:** Layered MVC + service layer, to keep controllers thin and business logic testable independent of Express.

```
Request → Route → Middleware (auth, validation) → Controller → Service → Model (Mongoose) → MongoDB
                                                          │
                                                          └──→ External services (Cloudinary, Nodemailer, AI provider)
```

```
src/
├── config/          # db connection, env loader, third-party client init
├── models/           # Mongoose schemas
├── controllers/       # request/response handling only
├── services/           # business logic, reusable across controllers/sockets
├── routes/              # Express routers per domain
├── middlewares/          # auth, RBAC, validation, error handler, rate limiter
├── sockets/               # Socket.io namespaces/handlers
├── webrtc/                 # signaling helpers, room/peer management
├── validators/              # request schema validation (e.g. Joi/Zod)
├── utils/                    # logger, token helpers, response formatter
└── jobs/                      # background tasks (e.g. transcript processing)
```

## 4. Real-Time Communication Architecture

**Signaling flow (per meeting room):**

```
Client A                     Socket.io Server                    Client B
   │  join-room(meetingId)  ────────────▶                             │
   │                                    ─── notify existing peers ───▶│
   │                                                                   │
   │  ◀──────────── offer (SDP) relayed ─────────────────────────────  │
   │  ──────────── answer (SDP) relayed ─────────────────────────────▶│
   │  ⇄ ICE candidates relayed both directions via Socket.io ⇄        │
   │                                                                   │
   │  ══════════ Direct WebRTC media (STUN, or TURN if NAT blocks) ══▶│
```

Socket.io is used **only for signaling and app events** (chat, whiteboard sync, presence, notifications) — never for media. Media flows peer-to-peer via WebRTC, falling back to a TURN relay when direct connection isn't possible.

**Topology decision:** Mesh (direct peer-to-peer between all participants) for small meetings; documented as a candidate for upgrade to an SFU (e.g. mediasoup) if group sizes grow beyond mesh's practical limit (~4-6 participants). This is called out explicitly in `RISKS_AND_FUTURE.md` since it affects Phase 4 scope.

## 5. Rationale for Each Technology Choice

| Technology | Why chosen |
|---|---|
| **React.js** | Component reusability, huge ecosystem, strong fit for a highly interactive real-time UI. |
| **Tailwind CSS** | Utility-first styling speeds up building a consistent design system across many screens (dashboard, meeting UI, admin) without hand-rolled CSS sprawl. |
| **React Router** | Standard, well-supported client-side routing with nested/protected route support. |
| **Redux Toolkit** | Centralized state is necessary because meeting/chat/whiteboard state must be shared across many components and synchronized with both REST and socket events; RTK reduces boilerplate vs. plain Redux. |
| **Axios** | Interceptor support (attaching JWTs, refreshing tokens on 401) is cleaner than raw `fetch`. |
| **Socket.io Client/Server** | Provides room support, automatic reconnection, and fallback transports out of the box — needed for signaling, presence, and chat. |
| **Node.js/Express** | Non-blocking I/O suits a server that juggles many concurrent socket connections and REST calls; Express keeps routing/middleware simple and well understood. |
| **MongoDB/Mongoose** | Flexible document model fits varied, evolving data (chat messages, whiteboard state, AI artifacts) better than a rigid relational schema at this stage; Mongoose adds schema validation and middleware hooks. |
| **WebRTC** | Industry-standard for peer-to-peer audio/video/screen-share with the lowest latency, avoiding routing all media through the app server. |
| **JWT** | Stateless auth scales horizontally without server-side session storage; refresh-token rotation mitigates long-lived-token risk. |
| **Multer** | Standard middleware for handling multipart/form-data uploads before forwarding to Cloudinary. |
| **Cloudinary** | Offloads media storage, transformation, and CDN delivery instead of managing file storage/scaling ourselves. |
| **Nodemailer** | Simple, reliable SMTP-based email delivery for verification/reset emails without a heavyweight service dependency. |
| **Render** | Straightforward deployment for Node apps with git-based deploys, suitable for a project this size without managing raw infrastructure. |
| **MongoDB Atlas** | Managed MongoDB with built-in backups, monitoring, and scaling — avoids self-hosting a database. |
| **GitHub Actions** | Native CI/CD tied directly to the repo, sufficient for test/build/deploy pipelines without a separate CI vendor. |
| **Gemini/OpenAI** | Provides the LLM capability needed for summarization, transcription-adjacent NLP, and chatbot features without building models in-house. |

## 6. Cross-Cutting Concerns
- **Error handling:** centralized Express error-handling middleware + consistent error response shape.
- **Validation:** request-level validation middleware before controllers run.
- **Logging:** structured logger (e.g. Winston/Pino) with request IDs for tracing socket + REST activity together.
- **Security:** see `SECURITY.md`.
- **Scalability:** stateless API servers behind a load balancer; Socket.io configured with a Redis adapter (documented as a future enhancement) to support multi-instance scaling — see `RISKS_AND_FUTURE.md`.
