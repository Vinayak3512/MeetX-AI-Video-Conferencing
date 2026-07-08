# MeetX — AI Video Conferencing App
## Master TODO Plan (Day-Wise, Phase-Wise) for Vibe Coders

> Based on your repo: `Vinayak3512/MeetX-AI-Video-Conferencing`
> Docs referenced: README.md, ROADMAP.md (8 phases), FEATURES.md, ARCHITECTURE.md, DATABASE.md, API.md, FOLDER_STRUCTURE.md, GIT_STRATEGY.md, CODING_STANDARDS.md, SECURITY.md, DEPLOYMENT.md
> Stack: React + Tailwind + Redux Toolkit (frontend) | Node + Express + MongoDB + Socket.io + WebRTC (backend) | Render + Atlas + Cloudinary (infra)

---

## 0. HOW TO USE THIS FILE

1. Work **one day at a time**. Don't skip ahead — Phase N depends on Phase N-1 (see dependency chain in ROADMAP.md).
2. Every day has: **Goal → Tasks → Docs to open → AI tool to use → Prompt to paste**.
3. Before each day, open the relevant `.md` file from your `/docs` folder in one tab, and your AI chat in another. Paste the doc content + the day's prompt together.
4. After finishing a day's tasks, commit to Git using the branch/commit convention in `GIT_STRATEGY.md` (e.g. `feat/auth-register`, `feat/webrtc-signaling`).
5. Check off the Exit Criteria for a phase (from ROADMAP.md) before moving to the next phase.
6. If a day's task is too big for your pace, it's fine to split it into 2 days — this plan is a floor, not a hard ceiling.

---

## 1. FREE AI TOOLS YOU'LL USE (Legend)

| Short name | Tool | Best for | Notes |
|---|---|---|---|
| **Claude** | claude.ai (free tier) | Architecture reasoning, complex logic (WebRTC/Socket.io), refactors, explaining docs | Best at following long, structured instructions — use for anything multi-file |
| **ChatGPT** | chatgpt.com (free, GPT-4o-mini/GPT-5-mini tier) | Debugging errors, quick boilerplate, second opinion | Good fallback when Claude free limit runs out |
| **Gemini** | gemini.google.com (free) + **Gemini API free tier** | Actual AI features in-app (transcription, summary, chatbot) — your project literally needs a Gemini/OpenAI key per ARCHITECTURE.md | Use the free Gemini API key for Phase 6 real integration, not just chat |
| **DeepSeek** | chat.deepseek.com (free) | Writing backend boilerplate (models, controllers, routes) fast | Very strong at Node/Express/Mongoose code |
| **Cursor** or **Windsurf** | Free tier code editor with AI | In-editor autocomplete + multi-file edits once code exists | Install by Day 2, use daily for typing speed, not architecture decisions |
| **v0.dev** or **bolt.new** | Free tier | Generating React + Tailwind UI screens fast | Great for Phase 2/5 UI screens, then wire logic yourself/with Claude |

**Rule of thumb:** Use **Claude/ChatGPT** to *think and plan* the code for the day, **DeepSeek/Cursor** to *write and autocomplete* it, and **v0/bolt** to *generate UI shells*.

---

## 2. MASTER PROMPT TEMPLATES (Reuse These Every Day)

### Master Prompt A — "Start of Day" (paste this + that day's specific prompt below it)
```
You are helping me build MeetX, a MERN + WebRTC + Socket.io + AI video conferencing app.
I am a vibe coder — explain briefly what each file does, then give me complete, copy-paste-ready code.

Project context:
- Stack: React, Tailwind, Redux Toolkit, Axios, Socket.io Client (frontend)
- Node.js, Express, MongoDB, Mongoose, Socket.io, WebRTC, JWT, Multer, Cloudinary, Nodemailer (backend)
- Folder structure: client/src/{components,pages,features,routes,hooks,services,sockets,utils}
  server/src/{config,models,controllers,routes,middlewares,services,sockets,webrtc,validators,utils,jobs}
- Coding standards: [paste relevant section from CODING_STANDARDS.md]
- Naming conventions: [paste relevant section from NAMING_CONVENTIONS.md]

Today's phase: [Phase name from ROADMAP.md]
Today's specific task: [paste the Day Prompt from below]

Give me:
1. Exact file paths to create/edit
2. Full code for each file
3. Any npm packages to install (with install command)
4. A short manual test I can run to confirm it works
```

### Master Prompt B — "Debug an Error"
```
I'm building MeetX (MERN + WebRTC + Socket.io). Here's the error I'm getting:

[paste full error/stack trace]

Here's the relevant file:
[paste code]

Explain what's wrong in plain language, then give me the corrected full file.
```

### Master Prompt C — "Continue From Where I Left Off"
```
I'm building MeetX phase by phase. I've already completed: [list completed days/features].
I'm now on: [Day X — task name].
Here is my current folder structure: [paste `tree` output or list files]
Here is the relevant existing code: [paste file(s)]

Continue the implementation for today's task only. Don't rewrite unrelated files.
```

### Master Prompt D — "Code Review Before Moving to Next Phase"
```
Review this code against MeetX's CODING_STANDARDS.md and SECURITY.md:
[paste code]

Check for: security issues (auth, input validation, secrets in code), naming convention violations,
missing error handling, and anything that would break in production. List issues, then give fixed code.
```

Use **Master Prompt A** to start every new day, **B** whenever you hit an error, **C** when resuming after a break, **D** at the end of every phase.

---

## 3. THE FULL DAY-WISE PLAN (54 Days)

---

## PHASE 0 — Planning & Architecture (Complexity: Low)
*Docs: SRS.md, FUNCTIONAL_REQUIREMENTS.md, NON_FUNCTIONAL_REQUIREMENTS.md, USER_ROLES.md, ARCHITECTURE.md, DATABASE.md, API.md, FOLDER_STRUCTURE.md*

### Day 1 — Understand the Docs & Set Up Your Environment
**Goal:** Fully understand what you're building before writing a single line of code.
**Tasks:**
- Read `README.md`, `SRS.md`, `FEATURES.md`, `ARCHITECTURE.md`, `DATABASE.md`, `FOLDER_STRUCTURE.md` in full.
- Install: Node.js (LTS), MongoDB Compass or use MongoDB Atlas free tier, Git, VS Code (or Cursor/Windsurf), Postman.
- Create free accounts: MongoDB Atlas, Cloudinary, Render, Google Cloud Console (for OAuth + Gemini API key).
- Create the base folder structure exactly as in `FOLDER_STRUCTURE.md` (empty folders are fine).
- Initialize Git repo locally, connect to your GitHub repo, set up `.gitignore` (node_modules, .env).
**AI Tool:** Claude (to explain any doc section you don't understand)
**Prompt:**
```
Here is my ARCHITECTURE.md and DATABASE.md content: [paste]
Explain this system in plain English like I'm a beginner: what are the main components,
how do they talk to each other, and what will I build first? Don't write code yet — just explain.
```
**Exit check:** You can explain the whole app in 3 sentences, all tools are installed and free accounts created.

---

## PHASE 1 — Backend Foundation & Authentication (Complexity: Medium)
*Docs: API.md, ENV_VARIABLES.md, SECURITY.md*
**Depends on:** Phase 0

### Day 2 — Express Project Init + MVC Structure
**Tasks:** `npm init` in `/server`, install express, dotenv, cors, mongoose, nodemon. Create `server.js`/`app.js`, wire up `config/`, `routes/`, `controllers/`, `models/` folders per FOLDER_STRUCTURE.md.
**AI Tool:** DeepSeek (fast boilerplate)
**Prompt:** `Using Master Prompt A. Task: Scaffold the Express server with MVC folders exactly matching my FOLDER_STRUCTURE.md, a basic app.js with cors/json middleware, and a health-check route GET /api/health.`

### Day 3 — MongoDB Connection, Logger, Global Error Handler
**Tasks:** `config/db.js` MongoDB Atlas connection, a logger (winston or morgan), centralized `errorHandler` middleware, `.env` setup per ENV_VARIABLES.md.
**AI Tool:** DeepSeek
**Prompt:** `Task: Add MongoDB Atlas connection in config/db.js, a morgan+winston logger, and a global error-handling middleware following Express best practices. Use my ENV_VARIABLES.md list for env var names.`

### Day 4 — Validation Middleware + User Model
**Tasks:** Install `express-validator` or `joi`. Build `validators/authValidators.js`. Build `models/User.js` per DATABASE.md schema (fields, hashed password, roles).
**AI Tool:** DeepSeek
**Prompt:** `Task: Create the User mongoose model exactly per my DATABASE.md User collection spec, plus express-validator rules for register/login (email format, password strength).`

### Day 5 — JWT Auth: Register & Login
**Tasks:** `controllers/authController.js` (register, login), bcrypt password hashing, JWT access token generation, `routes/authRoutes.js`. Test in Postman.
**AI Tool:** Claude (auth logic correctness matters)
**Prompt:** `Task: Implement register and login controllers with bcrypt hashing and JWT access tokens (short expiry), following API.md's auth endpoint spec. Include input validation and proper error responses.`

### Day 6 — Refresh Tokens, Logout, Forgot/Reset Password
**Tasks:** Refresh token model/cookie strategy, `/refresh` and `/logout` routes, Nodemailer setup, forgot-password token flow, reset-password endpoint.
**AI Tool:** Claude
**Prompt:** `Task: Add refresh token rotation (httpOnly cookie), logout (invalidate refresh token), and forgot/reset password flow using Nodemailer, matching API.md's auth module.`

### Day 7 — Email Verification, OTP, Google OAuth
**Tasks:** Email verification token + endpoint, OTP generation/verification (for signup or 2FA per USER_ROLES.md), Google OAuth via `passport-google-oauth20` or manual flow.
**AI Tool:** ChatGPT (good for OAuth step-by-step debugging) + Claude for logic
**Prompt:** `Task: Add email verification (send link, verify endpoint), OTP verification flow, and Google OAuth login that creates/links a User record, per API.md and SECURITY.md.`

### Day 8 — RBAC + Profile APIs + File Upload
**Tasks:** `middlewares/roleMiddleware.js` using roles from `USER_ROLES.md`, protected routes example, `GET/PUT /api/users/me`, Multer + Cloudinary avatar upload.
**AI Tool:** DeepSeek
**Prompt:** `Task: Add role-based authorization middleware using my USER_ROLES.md permission matrix, plus profile get/update endpoints and Multer+Cloudinary avatar upload.`

### Day 9 — API Docs + Full Auth Testing (Phase 1 Exit)
**Tasks:** Set up Swagger or a Postman collection documenting every endpoint built so far. Manually test every auth flow end-to-end. Run **Master Prompt D** code review on the whole `auth` module.
**AI Tool:** ChatGPT (Swagger boilerplate) + Claude (review)
**Exit check:** All Phase 1 endpoints testable via Postman; RBAC enforced (per ROADMAP.md exit criteria).

---

## PHASE 2 — Frontend Foundation & Dashboard (Complexity: Medium)
**Depends on:** Phase 1

### Day 10 — React + Tailwind + Router + Redux Toolkit Setup
**Tasks:** `npm create vite@latest client`, install Tailwind, React Router, Redux Toolkit, Axios, Socket.io-client. Build landing page skeleton.
**AI Tool:** v0.dev or bolt.new (UI generation) then Claude to wire structure
**Prompt (v0/bolt):** `Generate a clean, modern SaaS landing page for "MeetX - AI Powered Video Conferencing" with hero, features grid, CTA, using React + Tailwind.`
**Prompt (Claude):** `Task: Wire up React Router, Redux Toolkit store (features/ slices per FOLDER_STRUCTURE.md), and Axios base service client with interceptors for JWT.`

### Day 11 — Auth Pages Connected to Backend
**Tasks:** Login, Register, Forgot/Reset Password pages. `authSlice` in Redux Toolkit. `services/authService.js` calling your Day 5-7 APIs.
**AI Tool:** Claude
**Prompt:** `Task: Build Login/Register/ForgotPassword pages (Tailwind) wired to my backend auth API from Phase 1, with Redux Toolkit authSlice (loading/error/user state) and protected route redirect logic.`

### Day 12 — Dashboard Shell, Sidebar, Navbar, Protected Routes
**Tasks:** `DashboardLayout`, `Sidebar`, `Navbar`, `ProtectedRoute` wrapper component, route config in `routes/`.
**AI Tool:** v0/bolt for UI shell, Claude for logic
**Prompt:** `Task: Build a DashboardLayout with responsive Sidebar + Navbar, and a ProtectedRoute component that redirects unauthenticated users to /login, per FOLDER_STRUCTURE.md routing conventions.`

### Day 13 — Theme System + Notifications + Atomic Components
**Tasks:** Dark/light theme toggle (Tailwind + context or Redux), toast notification system, base atomic components (Button, Input, Modal, Card) in `components/atoms|molecules|organisms`.
**AI Tool:** Claude
**Prompt:** `Task: Build a theme system (light/dark, persisted) and a toast notification system, plus reusable atomic components (Button, Input, Modal, Card) following atomic design in my FOLDER_STRUCTURE.md.`

### Day 14 — Meeting Cards, Profile Page, Settings Page
**Tasks:** `MeetingCard` component (placeholder data for now), Profile page (wired to Day 8 API), Settings page skeleton.
**AI Tool:** v0/bolt for UI, Claude for wiring
**Prompt:** `Task: Build a MeetingCard component (title, time, participants, join button), a Profile page wired to GET/PUT /api/users/me, and a Settings page skeleton.`

### Day 15 — Loading States, Error Pages, Responsive Polish (Phase 2 Exit)
**Tasks:** Global loading spinner/skeletons, 404/500 error pages, mobile responsiveness pass across all built pages. Run Master Prompt D review.
**AI Tool:** Claude
**Exit check:** User can register/login/navigate a themed, responsive dashboard shell (per ROADMAP.md).

---

## PHASE 3 — Meeting Management (Complexity: Medium-High)
**Depends on:** Phase 1, 2

### Day 16 — Meeting Model + Create/Schedule API
**Tasks:** `models/Meeting.js` per DATABASE.md, `POST /api/meetings` (instant), `POST /api/meetings/schedule`.
**AI Tool:** DeepSeek
**Prompt:** `Task: Create the Meeting mongoose model per DATABASE.md, and controllers/routes for creating instant meetings and scheduling future meetings, following API.md's meetings module.`

### Day 17 — Meeting Password + Waiting Room
**Tasks:** Optional meeting password field + validation, waiting room state on Meeting model, `PATCH` to admit/reject participants.
**AI Tool:** Claude
**Prompt:** `Task: Add optional meeting password protection and a waiting-room flow: participants join a "waiting" list, host admits/rejects via an authorized endpoint.`

### Day 18 — Meeting Invite + QR Code Join
**Tasks:** Generate shareable invite link, `npm i qrcode` for QR generation, `GET /api/meetings/:id/join` validation route.
**AI Tool:** DeepSeek
**Prompt:** `Task: Add invite link generation for a meeting and a QR code (using the qrcode package) that encodes the join link, plus a join validation endpoint (checks password/waiting room/host status).`

### Day 19 — Meeting History, Calendar, Upcoming/Recent
**Tasks:** `GET /api/meetings/history`, `/upcoming`, `/recent` endpoints with pagination/filtering.
**AI Tool:** DeepSeek
**Prompt:** `Task: Add paginated endpoints for meeting history, upcoming meetings, and recent meetings for the logged-in user, with sorting by date.`

### Day 20 — Host Controls, Attendance, Recording Metadata
**Tasks:** Host-only endpoints (end meeting, remove participant), `Attendance` sub-schema or collection, recording metadata fields (not actual recording yet).
**AI Tool:** Claude
**Prompt:** `Task: Add host-only controls (end meeting, remove participant — enforced via RBAC), an attendance tracking schema/endpoint, and recording metadata fields on the Meeting model per DATABASE.md.`

### Day 21 — Frontend Integration for Meeting Management (Phase 3 Exit)
**Tasks:** Wire "Create/Schedule Meeting" modal, "My Meetings" dashboard section, join-by-code/QR flow, calendar view — all connected to Days 16-20 APIs. Test end-to-end.
**AI Tool:** v0/bolt for calendar UI, Claude for wiring
**Exit check:** Meetings can be created, scheduled, joined (no live video yet), and tracked (per ROADMAP.md).

---

## PHASE 4 — Real-Time Communication / WebRTC (Complexity: Very High)
**Depends on:** Phase 3
*This is the hardest phase — go slow, test with 2 browser tabs constantly.*

### Day 22 — Socket.io Server Setup + Rooms + Presence
**Tasks:** `sockets/index.js`, attach Socket.io to Express server, JWT auth on socket handshake, room join/leave per meeting ID, presence tracking (who's online).
**AI Tool:** Claude (this needs careful reasoning)
**Prompt:** `Task: Set up Socket.io server with JWT-authenticated handshake, room-based architecture (one room per meetingId), and presence events (user-joined/user-left) broadcast to the room.`

### Day 23 — Socket Client Setup + Typing Indicators + Reconnect
**Tasks:** `sockets/socketClient.js` on frontend, connect on meeting join, basic reconnect handling, typing indicator event as a first test of the pipe.
**AI Tool:** Claude
**Prompt:** `Task: Set up the frontend Socket.io client (connects with JWT, joins meeting room), and implement a simple typing-indicator event round trip to verify the socket pipeline end-to-end.`

### Day 24 — WebRTC Concepts + STUN/TURN Setup
**Tasks:** Get free STUN servers (Google's public STUN) + set up a free TURN option (metered.ca free tier or Open Relay Project). Read up on RTCPeerConnection, offer/answer/ICE candidates.
**AI Tool:** Claude
**Prompt:** `Explain RTCPeerConnection, offer/answer SDP, and ICE candidates in simple terms with a diagram in words. Then give me the STUN/TURN server config array I should use with a free TURN provider (Open Relay/metered.ca).`

### Day 25 — WebRTC Signaling via Socket.io
**Tasks:** `webrtc/signaling.js` — relay `offer`, `answer`, `ice-candidate` events between peers through Socket.io.
**AI Tool:** Claude
**Prompt:** `Task: Implement WebRTC signaling over my existing Socket.io rooms — relay offer/answer/ice-candidate events between the two peers in a meeting room, matching ARCHITECTURE.md's signaling flow.`

### Day 26 — 1:1 Video/Audio Call
**Tasks:** `hooks/useWebRTC.js`, getUserMedia, create RTCPeerConnection, exchange SDP via your signaling from Day 25, render remote video stream. **Test with 2 tabs.**
**AI Tool:** Claude
**Prompt:** `Task: Using Master Prompt C context, implement a working 1:1 video call: getUserMedia, RTCPeerConnection setup, SDP exchange via my Socket.io signaling, and render both local and remote video elements.`

### Day 27 — Group Calls + Camera/Mic Controls
**Tasks:** Extend to N participants (mesh topology for MVP — document the SFU tradeoff from ARCHITECTURE.md for future), mute/unmute mic, camera on/off, camera switch.
**AI Tool:** Claude
**Prompt:** `Task: Extend my 1:1 WebRTC call to support 3+ participants using mesh topology (peer connection per pair), and add mute/camera-toggle/camera-switch controls.`

### Day 28 — Screen Share
**Tasks:** `getDisplayMedia`, swap video track in existing peer connections, "stop sharing" handling.
**AI Tool:** Claude
**Prompt:** `Task: Add screen sharing — capture via getDisplayMedia and replace the outgoing video track on all active peer connections, with a UI toggle and auto-stop when the user ends screen share from the browser bar.`

### Day 29 — Pin User, Speaker/Grid View, Raise Hand
**Tasks:** Layout components for grid vs. speaker view, pin logic (local UI state), raise-hand socket event + UI indicator.
**AI Tool:** v0/bolt for layout UI, Claude for logic
**Prompt:** `Task: Build grid-view and speaker-view layout components for the call screen, pin-user local state logic, and a raise-hand feature broadcast via Socket.io with a visual indicator on the tile.`

### Day 30 — Meeting Lock, Host Controls, Recording Hooks
**Tasks:** Lock meeting (block new joins) socket + API, host force-mute/remove-participant during live call, recording start/stop hooks (metadata only, actual storage can be MediaRecorder → Cloudinary if time permits).
**AI Tool:** Claude
**Prompt:** `Task: Add live-call host controls: lock meeting (reject new join attempts), force-mute/remove a participant via socket events with server-side host verification, and recording start/stop hooks that save metadata to the Meeting model.`

### Day 31 — Bandwidth Optimization, Reconnect Logic, Error Handling (Phase 4 Exit)
**Tasks:** Simulcast/bitrate constraints if feasible, ICE restart on disconnect, graceful peer-connection cleanup on leave, error boundaries around the call screen. Heavy manual testing (3+ tabs/devices, throttled network in DevTools).
**AI Tool:** Claude
**Exit check:** Two or more users can hold a stable video call with core controls; signaling flow documented (per ROADMAP.md).

---

## PHASE 5 — Collaboration Tools (Complexity: High)
**Depends on:** Phase 4 (shares socket infrastructure)

### Day 32 — Meeting Group Chat
**Tasks:** `models/Message.js`, socket events for send/receive chat in a meeting room, chat UI panel.
**AI Tool:** DeepSeek (backend) + v0 (UI)
**Prompt:** `Task: Implement meeting group chat — Message model, socket send/receive events scoped to the meeting room, and a chat panel UI component with auto-scroll.`

### Day 33 — Private Chat, Emoji, Typing Indicator, Read Receipts
**Tasks:** 1:1 private chat within a meeting, emoji picker (`emoji-picker-react`), typing indicator, read receipt tracking.
**AI Tool:** Claude
**Prompt:** `Task: Extend chat to support private 1:1 messages between participants, add an emoji picker, typing indicator events, and read-receipt tracking on the Message model.`

### Day 34 — Whiteboard Basics (Canvas + Shapes)
**Tasks:** `<canvas>`-based or `fabric.js`/`konva` whiteboard component, draw freehand + basic shapes, local state first.
**AI Tool:** Claude (canvas logic is fiddly)
**Prompt:** `Task: Build a whiteboard component using [fabric.js/konva — pick one] supporting freehand drawing and basic shapes (rectangle, circle, line), local state only for now.`

### Day 35 — Whiteboard Sticky Notes, Undo/Redo, Socket Sync
**Tasks:** Sticky note tool, undo/redo stack, broadcast whiteboard actions via Socket.io so all participants see the same board live.
**AI Tool:** Claude
**Prompt:** `Task: Add sticky notes and undo/redo to my whiteboard, then sync all whiteboard actions (draw, move, add note, undo) in real time across participants via Socket.io events.`

### Day 36 — File Sharing via Cloudinary
**Tasks:** File upload endpoint (Multer + Cloudinary), shared-files list in meeting, socket notification on new file.
**AI Tool:** DeepSeek
**Prompt:** `Task: Add file sharing inside a meeting — upload via Multer/Cloudinary, store file metadata linked to the meeting, list shared files in a panel, and notify participants via socket on new upload.`

### Day 37 — Collaborative Notes
**Tasks:** `models/Note.js`, real-time synced rich-text or plain-text notes editor per meeting (simple contenteditable + socket diff broadcast, or a lightweight library).
**AI Tool:** Claude
**Prompt:** `Task: Build collaborative meeting notes — a Note model tied to meetingId, and a simple real-time synced text editor where all participants' edits broadcast via Socket.io.`

### Day 38 — Monaco Code Editor Integration
**Tasks:** `@monaco-editor/react` setup, language selector, basic local editing.
**AI Tool:** v0/bolt for UI shell, Claude for editor config
**Prompt:** `Task: Integrate Monaco Editor (@monaco-editor/react) as a collaborative code editor panel with a language dropdown, local editing working first.`

### Day 39 — Code Editor Socket Sync + Full Collaboration Testing (Phase 5 Exit)
**Tasks:** Sync Monaco content changes across participants via Socket.io (debounced), cursor position sharing if time permits. Full manual test pass across chat, whiteboard, files, notes, code editor with 2-3 tabs open simultaneously.
**AI Tool:** Claude
**Exit check:** All collaboration surfaces sync in real time across participants in a meeting (per ROADMAP.md).

---

## PHASE 6 — AI Features (Complexity: High)
**Depends on:** Phase 4 (audio stream), Phase 3 (meeting metadata)

### Day 40 — Speech-to-Text Integration
**Tasks:** Get free Gemini API key (or use Web Speech API for a free/no-key MVP). Capture meeting audio chunks, send to STT service.
**AI Tool:** Gemini (for the actual integration since it's your target model) + Claude for wiring code
**Prompt:** `Task: Integrate speech-to-text for MeetX — start with the browser's free Web Speech API for an MVP, and structure the code so it can be swapped for Gemini's audio transcription API later. Show both.`

### Day 41 — Transcript Generation & Storage
**Tasks:** `models/Transcript.js`, accumulate STT chunks into a full transcript per meeting, save on meeting end.
**AI Tool:** DeepSeek
**Prompt:** `Task: Create a Transcript model linked to meetingId, an endpoint to append/save transcript segments during a call, and finalize/store the full transcript when the meeting ends.`

### Day 42 — Meeting Summary Generation (Gemini API)
**Tasks:** `services/aiService.js` calling Gemini free-tier API with the transcript, prompt-engineer a summary output, store summary on Meeting/Transcript model.
**AI Tool:** Gemini + Claude
**Prompt:** `Task: Write a services/aiService.js that sends a meeting transcript to the Gemini API (free tier) with a prompt that returns a concise summary, and store the result. Include error handling for API failures/rate limits.`

### Day 43 — Action Item Extraction
**Tasks:** Extend the AI prompt/service to extract action items (task, owner if mentioned, due date if mentioned) as structured JSON from the transcript.
**AI Tool:** Gemini + Claude
**Prompt:** `Task: Extend aiService.js with a function that extracts action items as structured JSON (task, assignee, dueDate) from a transcript using the Gemini API, with a robust JSON-parsing fallback if the model returns malformed output.`

### Day 44 — AI Search
**Tasks:** Endpoint to semantically/keyword search across a user's past transcripts/summaries (simple text index in MongoDB is fine for MVP; vector search is a stretch goal).
**AI Tool:** DeepSeek + Claude
**Prompt:** `Task: Add an AI search endpoint that lets a user search across their past meeting transcripts and summaries — start with MongoDB text index search, and note how I'd upgrade to embeddings-based search later.`

### Day 45 — Meeting Chatbot
**Tasks:** Chat endpoint where user asks questions about a specific meeting, backend feeds transcript + question to Gemini, returns answer. Simple chat UI.
**AI Tool:** Gemini + Claude
**Prompt:** `Task: Build a "meeting chatbot" endpoint — user sends a question about a specific past meeting, backend sends the transcript + question to Gemini API and returns the answer, plus a simple chat UI to use it.`

### Day 46 — Translation Feature + AI Pipeline Testing (Phase 6 Exit)
**Tasks:** Translate transcript/summary into another language via Gemini, test the full AI pipeline (STT → transcript → summary → action items → search → chatbot → translation) on a real recorded test meeting.
**AI Tool:** Gemini + Claude
**Exit check:** A completed meeting produces a transcript, summary, and action items automatically (per ROADMAP.md).

---

## PHASE 7 — Team Workspace, Admin, Testing & Deployment (Complexity: Medium-High)
**Depends on:** All prior phases

### Day 47 — Organizations, Teams, Channels Models + APIs
**Tasks:** `models/Organization.js`, `Team.js`, `Channel.js` per DATABASE.md, CRUD endpoints.
**AI Tool:** DeepSeek
**Prompt:** `Task: Create Organization, Team, and Channel mongoose models per DATABASE.md and their CRUD API endpoints per API.md.`

### Day 48 — Roles & Permissions for Teams
**Tasks:** Extend RBAC middleware for org/team-scoped roles (not just global user role) per USER_ROLES.md.
**AI Tool:** Claude
**Prompt:** `Task: Extend my existing RBAC middleware to support org/team-scoped roles (e.g. org-admin, team-member) per USER_ROLES.md, without breaking the global role checks from Phase 1.`

### Day 49 — Activity Logs, Notifications, Reports, Analytics
**Tasks:** `models/ActivityLog.js`, notification model/socket push, basic analytics aggregation endpoints (meetings per week, active users, etc.).
**AI Tool:** DeepSeek
**Prompt:** `Task: Add an ActivityLog model that records key user actions, a notification system (in-app, via socket), and basic analytics aggregation endpoints (meetings/week, active users) using MongoDB aggregation pipelines.`

### Day 50 — Admin Dashboard, User Management, Audit Logs
**Tasks:** Admin-only frontend section: user list/ban/role-change, meeting reports view, audit log viewer.
**AI Tool:** v0/bolt for UI + Claude for wiring
**Prompt:** `Task: Build an admin dashboard section (admin-role-protected route) with user management (list, change role, deactivate), meeting reports, and an audit log viewer, wired to Day 49's APIs.`

### Day 51 — Security Audit
**Tasks:** Add `helmet`, tighten CORS, rate limiting (`express-rate-limit`), sanitize inputs (`express-mongo-sanitize`), review all secrets are in `.env`, review SECURITY.md checklist item by item.
**AI Tool:** Claude
**Prompt:** `Task: Do a full security pass on my Express app: add Helmet, strict CORS config, express-rate-limit on auth/AI endpoints, express-mongo-sanitize, and audit my code against this SECURITY.md checklist: [paste SECURITY.md]. List every gap you find.`

### Day 52 — Performance Optimization
**Tasks:** MongoDB indexes on frequently-queried fields, React lazy loading/code splitting, image optimization (Cloudinary transforms), basic caching where relevant.
**AI Tool:** Claude
**Prompt:** `Task: Review my Mongoose models and suggest indexes for common query patterns (meetings by user, by date; messages by meeting). Also set up React.lazy code splitting for my route-level pages and Cloudinary auto-format/quality transforms for images.`

### Day 53 — Deployment Setup
**Tasks:** Deploy backend to Render, frontend to Render (static site) or Vercel, connect MongoDB Atlas + Cloudinary production env vars, verify Socket.io works over the deployed domains (CORS + WSS).
**AI Tool:** ChatGPT (great for step-by-step platform-specific deployment debugging) + Claude
**Prompt:** `Task: Walk me step by step through deploying my Node/Express + Socket.io backend to Render and my React frontend to Render/Vercel, including env var setup, CORS config for the production domain, and making sure Socket.io works over WSS.`

### Day 54 — CI/CD, README, API Docs, Production Checklist (Phase 7 & Project Exit)
**Tasks:** GitHub Actions workflow (lint/test/build on push), finalize `README.md`, finalize API docs, walk through `DEPLOYMENT.md`'s production checklist end to end, update every feature/endpoint status from "Planned" to "Done" in your docs.
**AI Tool:** Claude
**Prompt:** `Task: Write a GitHub Actions workflow that runs lint + build (and tests if I have any) on every push to main, and give me a final production-readiness checklist based on my DEPLOYMENT.md and NON_FUNCTIONAL_REQUIREMENTS.md.`
**Exit check:** Application deployed to production with CI/CD, monitoring, and full documentation (per ROADMAP.md).

---

## 4. QUICK REFERENCE — PHASE → DAYS MAP

| Phase | Days | Complexity |
|---|---|---|
| 0 — Planning & Architecture | Day 1 | Low |
| 1 — Backend Foundation & Auth | Days 2–9 | Medium |
| 2 — Frontend Foundation & Dashboard | Days 10–15 | Medium |
| 3 — Meeting Management | Days 16–21 | Medium-High |
| 4 — Real-Time Communication (WebRTC) | Days 22–31 | Very High |
| 5 — Collaboration Tools | Days 32–39 | High |
| 6 — AI Features | Days 40–46 | High |
| 7 — Team Workspace, Admin, Testing & Deployment | Days 47–54 | Medium-High |

**Total: ~54 focused working days.** Go slower on Phase 4 and 6 — they're the highest-risk phases. It's completely fine if this stretches to 70-90 calendar days with breaks; the order matters more than the speed.

---

## 5. GENERAL VIBE-CODING TIPS FOR THIS PROJECT

- **One feature, one AI conversation.** Don't reuse a single chat thread across many days — context gets messy. Start fresh each day with Master Prompt A.
- **Always paste real code, not descriptions**, when asking AI to continue/fix something — "continue my auth controller" without the file gets you a rewrite that breaks things.
- **Test after every day**, not every phase. WebRTC and Socket.io bugs compound fast if left untested.
- **Commit daily** with clear messages per `GIT_STRATEGY.md` — this also gives you rollback points when an AI-generated change breaks something.
- **Keep secrets out of prompts** — never paste real `.env` values into any AI chat, use placeholders like `<YOUR_MONGO_URI>`.
- **When free AI limits run out**, rotate: Claude → ChatGPT → DeepSeek → Gemini. They're strong enough at different things that rotating doesn't hurt quality.
