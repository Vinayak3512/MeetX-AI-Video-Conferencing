# MeetX – AI Powered Video Conferencing & Collaboration Platform

> Status: **Planning Phase** — no implementation code has been written yet. This repository currently contains architecture and planning documentation only.

## Overview

MeetX is a production-grade MERN stack application that combines real-time video conferencing, team collaboration tools, and AI-powered meeting intelligence into a single platform. It is designed as a Zoom/Google Meet–style product with added collaboration surfaces (whiteboard, code editor, notes) and AI features (transcription, summarization, chat assistant).

## Feature Summary

| Area | Highlights |
|---|---|
| Auth & Identity | JWT auth, refresh tokens, Google OAuth, email/OTP verification, RBAC |
| Meetings | Instant/scheduled meetings, waiting rooms, QR join, host controls, recording metadata |
| Real-Time Communication | WebRTC video/audio, screen share, Socket.io signaling, presence, reconnect logic |
| Collaboration | Chat, whiteboard, sticky notes, collaborative notes, Monaco code editor |
| AI Features | Speech-to-text, transcripts, summaries, action items, AI search, meeting chatbot, translation |
| Team Workspace & Admin | Organizations, teams, channels, roles, audit logs, analytics dashboard |
| Platform | Rate limiting, security hardening, CI/CD, MongoDB Atlas, Cloudinary, Render deployment |

See [`FEATURES.md`](./FEATURES.md) for the complete feature-by-module breakdown.

## Tech Stack

**Frontend:** React.js, Tailwind CSS, React Router, Redux Toolkit, Axios, Socket.io Client

**Backend:** Node.js, Express.js, MongoDB, Mongoose, Socket.io, WebRTC, JWT, Multer, Cloudinary, Nodemailer

**Infra/DevOps:** Render, MongoDB Atlas, Cloudinary, GitHub Actions (CI/CD)

Rationale for each choice is documented in [`ARCHITECTURE.md`](./ARCHITECTURE.md).

## Folder Structure (High Level)

```
meetx/
├── client/                 # React frontend
│   ├── src/
│   │   ├── components/     # Atomic design: atoms, molecules, organisms
│   │   ├── pages/
│   │   ├── features/        # Redux Toolkit slices
│   │   ├── routes/
│   │   ├── hooks/
│   │   ├── services/        # Axios API clients
│   │   ├── sockets/
│   │   └── utils/
│   └── public/
├── server/                  # Express backend
│   ├── src/
│   │   ├── config/
│   │   ├── models/
│   │   ├── controllers/
│   │   ├── routes/
│   │   ├── middlewares/
│   │   ├── services/
│   │   ├── sockets/
│   │   ├── webrtc/
│   │   ├── validators/
│   │   ├── utils/
│   │   └── jobs/
│   └── tests/
└── docs/                    # This documentation set
```

Full detail in [`FOLDER_STRUCTURE.md`](./FOLDER_STRUCTURE.md).

## Roadmap Snapshot

8 phases, from foundation to production launch. See [`ROADMAP.md`](./ROADMAP.md) for full phase breakdown, complexity ratings, and dependencies.

| Phase | Name | Complexity |
|---|---|---|
| 0 | Planning & Architecture | Low |
| 1 | Backend Foundation & Auth | Medium |
| 2 | Frontend Foundation & Dashboard | Medium |
| 3 | Meeting Management | Medium-High |
| 4 | Real-Time Communication (WebRTC) | Very High |
| 5 | Collaboration Tools | High |
| 6 | AI Features | High |
| 7 | Team Workspace, Admin, Testing & Deployment | Medium-High |

## Documentation Index

| File | Purpose |
|---|---|
| `README.md` | This file — overview and index |
| `SRS.md` | Software Requirement Specification |
| `FUNCTIONAL_REQUIREMENTS.md` | Functional requirements list |
| `NON_FUNCTIONAL_REQUIREMENTS.md` | Performance, scalability, security, etc. |
| `USER_ROLES.md` | Roles and permission matrix |
| `FEATURES.md` | Complete feature list by module, all "Planned" |
| `ARCHITECTURE.md` | System, frontend, backend architecture + diagrams |
| `DATABASE.md` | MongoDB collection planning + relationships |
| `API.md` | REST API module list, grouped by domain |
| `FOLDER_STRUCTURE.md` | Full frontend/backend folder structure & naming rules |
| `ROADMAP.md` | Development roadmap, 8 phases |
| `GIT_STRATEGY.md` | Branching strategy |
| `CODING_STANDARDS.md` | Coding standards |
| `NAMING_CONVENTIONS.md` | Naming conventions (files, vars, routes, DB) |
| `ENV_VARIABLES.md` | Environment variable reference |
| `SECURITY.md` | Security planning |
| `DEPLOYMENT.md` | Deployment planning (Render, Atlas, Cloudinary, CI/CD) |
| `RISKS_AND_FUTURE.md` | Risks and future enhancements |

## Status Convention

Every feature and API endpoint in this documentation set is tagged with a status:

- **Planned** — designed, not yet built
- **In Progress** — actively being implemented
- **Done** — implemented and tested

At this stage of the project, everything is tagged **Planned**.
