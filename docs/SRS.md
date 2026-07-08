# SRS.md — Software Requirement Specification

## 1. Introduction

### 1.1 Purpose
This document specifies the requirements for **MeetX**, an AI-powered video conferencing and collaboration platform built on the MERN stack. It is intended for the project's engineering, design, and product stakeholders as the reference for scope during planning and implementation.

### 1.2 Scope
MeetX allows users to create organizations/teams, schedule and host video meetings with real-time collaboration tools (chat, whiteboard, notes, code editor), and receive AI-generated meeting intelligence (transcripts, summaries, action items). It includes an admin layer for organization-level management, analytics, and audit.

### 1.3 Intended Audience
Engineering team (frontend, backend, DevOps), product owner, and QA — for use as a planning and acceptance baseline throughout the modules described in `ROADMAP.md`.

### 1.4 Definitions
- **Host** — the user who created/owns a meeting and has elevated in-meeting controls.
- **Participant** — any user joined to a meeting.
- **Organization** — top-level tenant grouping teams and members for enterprise use.
- **Signaling** — the exchange of connection metadata (SDP/ICE) required to establish a WebRTC peer connection.

## 2. Overall Description

### 2.1 Product Perspective
MeetX is a new, standalone product (not an extension of an existing system), composed of a React SPA client and an Express/Socket.io API server, backed by MongoDB and third-party services (Cloudinary, an AI provider, Nodemailer/SMTP).

### 2.2 Product Functions (Summary)
See `FEATURES.md` for the exhaustive list. At a high level: authentication, meeting lifecycle management, real-time audio/video/screen-share, in-meeting collaboration, AI-derived meeting intelligence, and team/organization administration.

### 2.3 User Classes
See `USER_ROLES.md` for the full role and permission matrix.

### 2.4 Operating Environment
Modern evergreen browsers (Chrome, Edge, Firefox, Safari) with WebRTC support; Node.js LTS runtime on the server; MongoDB Atlas as the managed database; deployment target Render.

### 2.5 Design & Implementation Constraints
- Must use the MERN stack as specified (no framework substitutions).
- WebRTC media must not be routed through the application server (peer-to-peer or TURN relay only).
- Documentation-first process: each module is planned before code is written (per the master prompts driving this project).

### 2.6 Assumptions & Dependencies
- Users have a reasonably modern browser and stable internet connection.
- Third-party services (Cloudinary, AI provider, TURN provider) are available and within free/paid tier limits during development.
- Google OAuth credentials and an SMTP provider are available for auth flows.

## 3. Specific Requirements
Functional requirements are detailed in `FUNCTIONAL_REQUIREMENTS.md`; non-functional requirements in `NON_FUNCTIONAL_REQUIREMENTS.md`. API-level detail is in `API.md`; data-level detail is in `DATABASE.md`.

## 4. Acceptance Criteria (Project-Level)
- All planning documents in this set are completed and reviewed before Phase 1 begins (per `ROADMAP.md`).
- Each phase's exit criteria (defined in `ROADMAP.md`) are met before moving to the next.
- Core real-time video call (Phase 4) works reliably between at least two participants under normal network conditions before collaboration/AI layers are built on top.
