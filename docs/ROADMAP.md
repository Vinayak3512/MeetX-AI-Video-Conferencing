# ROADMAP.md — Development Roadmap

Complexity scale: **Low → Medium → Medium-High → High → Very High**, based on technical difficulty, integration surface, and risk of rework.

## Phase 0 — Planning & Architecture
**Complexity: Low**
- SRS, functional/non-functional requirements
- User roles, feature list
- System/frontend/backend architecture
- MongoDB collection planning
- Folder structure, coding standards, naming conventions
- Environment variable list, API module list
- Security & deployment planning
- **Deliverable:** Full documentation set (this repo)
- **Exit criteria:** All docs reviewed and approved before any code is written

## Phase 1 — Backend Foundation & Authentication
**Complexity: Medium**
- Express project init, MVC structure
- MongoDB connection, logger, global error handler
- Validation middleware
- JWT auth: register, login, refresh token
- Forgot/reset password, email verification, OTP
- Google OAuth
- Role-based authorization
- User profile APIs, file upload (Multer/Cloudinary)
- API documentation (Swagger/Postman)
- **Depends on:** Phase 0
- **Exit criteria:** Auth flows fully testable via Postman; RBAC enforced on protected routes

## Phase 2 — Frontend Foundation & Dashboard
**Complexity: Medium**
- React + Tailwind + Router + Redux Toolkit setup
- Landing page, auth pages
- Dashboard, sidebar, navbar, protected routes
- Theme system, notification system
- Meeting cards, profile page, settings page
- Loading states, error pages
- Atomic design component library
- **Depends on:** Phase 1 (auth APIs)
- **Exit criteria:** User can register/login/navigate a themed, responsive dashboard shell

## Phase 3 — Meeting Management
**Complexity: Medium-High**
- Create/schedule meeting, meeting password, waiting room
- Meeting invite, QR code join
- Meeting history, calendar, upcoming/recent meetings
- Host controls, attendance, recording metadata
- MongoDB models & REST APIs for meetings
- **Depends on:** Phase 1, 2
- **Exit criteria:** Meetings can be created, scheduled, joined (without live video yet), and tracked

## Phase 4 — Real-Time Communication
**Complexity: Very High**
- Socket.io architecture, rooms, presence, typing
- WebRTC signaling, peer connections, STUN/TURN, ICE
- Video/audio calling, camera switching, mic control
- Screen share, pin user, speaker/grid view, raise hand
- Meeting lock, host controls, recording hooks
- Bandwidth optimization, reconnect logic, error handling
- **Depends on:** Phase 3
- **Exit criteria:** Two or more users can hold a stable video call with core controls; documented signaling flow

## Phase 5 — Collaboration Tools
**Complexity: High**
- Meeting chat, private chat, emoji, typing indicator, read receipts
- Whiteboard (sticky notes, shapes, undo/redo)
- File sharing via Cloudinary
- Collaborative notes
- Collaborative code editor (Monaco) with socket sync
- **Depends on:** Phase 4 (shares socket infrastructure)
- **Exit criteria:** All collaboration surfaces sync in real time across participants in a meeting

## Phase 6 — AI Features
**Complexity: High**
- Speech-to-text, transcript generation
- Meeting summary, action item extraction
- AI search, meeting chatbot, translation
- Gemini/OpenAI integration, prompt engineering, API layer
- **Depends on:** Phase 4 (audio stream), Phase 3 (meeting metadata)
- **Exit criteria:** A completed meeting produces a transcript, summary, and action items automatically

## Phase 7 — Team Workspace, Admin, Testing & Deployment
**Complexity: Medium-High**
- Organizations, teams, channels, roles, permissions
- Activity logs, notifications, reports, analytics, feedback
- Admin dashboard, user management, meeting reports, audit logs
- Security audit, rate limiting, Helmet, CORS
- Performance optimization, MongoDB indexing, lazy loading, image optimization
- Deployment: Render, MongoDB Atlas, Cloudinary, CI/CD (GitHub Actions)
- README, API docs, deployment guide, production checklist
- **Depends on:** All prior phases
- **Exit criteria:** Application deployed to production with CI/CD, monitoring, and full documentation

## Phase Dependency Chain

```
Phase 0 → Phase 1 → Phase 2 → Phase 3 → Phase 4 → Phase 5
                                             ↘        ↘
                                              Phase 6 → Phase 7
```
