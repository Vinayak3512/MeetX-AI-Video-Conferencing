// Vinayak's project 

# MeetX – Feature Specification

This document lists every planned feature for MeetX, grouped by module. Each feature is tagged with a status:

- 🟦 **Planned** – Designed, not yet started
- 🟨 **In Development** – Actively being built
- 🟩 **Completed** – Left empty intentionally (project has not started implementation)

---

## 1. Authentication & User Management

| Feature | Description | Status |
|---|---|---|
| User Registration | Email/password signup with validation | 🟦 Planned |
| Login (JWT) | Stateless login issuing access + refresh tokens | 🟦 Planned |
| Password Hashing | bcrypt-based secure password storage | 🟦 Planned |
| Role-Based Access Control | Roles: Admin, Host, Participant | 🟦 Planned |
| Profile Management | Update name, avatar (Cloudinary), bio | 🟦 Planned |
| OAuth Login (Google) | Third-party social login | 🟦 Planned |
| Forgot/Reset Password | Email-based password recovery | 🟦 Planned |
| Session/Token Refresh | Refresh token rotation | 🟦 Planned |

---

## 2. Meetings & Video Conferencing

| Feature | Description | Status |
|---|---|---|
| Create Meeting | Host creates instant or scheduled meeting | 🟦 Planned |
| Join Meeting via Link/Code | Unique meeting room ID | 🟦 Planned |
| WebRTC Peer Connection | Real-time audio/video streaming | 🟦 Planned |
| Screen Sharing | Share screen/application window | 🟦 Planned |
| Mute/Unmute, Camera Toggle | Basic media controls | 🟦 Planned |
| Waiting Room | Host approval before joining | 🟦 Planned |
| Meeting Recording | Record sessions, store via Cloudinary | 🟦 Planned |
| Participant List & Presence | Live list of joined users | 🟦 Planned |
| Grid/Speaker View | UI layout switching | 🟦 Planned |
| Meeting Scheduling & Calendar | Schedule future meetings | 🟦 Planned |
| Breakout Rooms | Split participants into sub-rooms | 🟦 Planned |
| SFU Scalability Layer | Media server for large meetings (future) | 🟦 Planned |

---

## 3. Real-Time Chat

| Feature | Description | Status |
|---|---|---|
| In-Meeting Chat | Real-time text chat during calls | 🟦 Planned |
| Persistent Chat History | Stored chat per meeting/room | 🟦 Planned |
| Private/Direct Messages | 1:1 messaging outside meetings | 🟦 Planned |
| Typing Indicators | Real-time typing status | 🟦 Planned |
| Emoji Reactions | Quick reactions in chat/meeting | 🟦 Planned |
| Message Read Receipts | Delivery/read status | 🟦 Planned |

---

## 4. Collaborative Whiteboard

| Feature | Description | Status |
|---|---|---|
| Real-Time Drawing Sync | Multi-user canvas via Socket.io | 🟦 Planned |
| Shape & Text Tools | Basic drawing primitives | 🟦 Planned |
| Undo/Redo | Whiteboard action history | 🟦 Planned |
| Whiteboard Export | Export as image/PDF | 🟦 Planned |
| Multi-Board Support | Multiple boards per meeting | 🟦 Planned |

---

## 5. File Sharing

| Feature | Description | Status |
|---|---|---|
| In-Meeting File Upload | Drag-and-drop file sharing | 🟦 Planned |
| Cloudinary Storage Integration | Media/document storage | 🟦 Planned |
| File Preview | Preview images/PDFs inline | 🟦 Planned |
| Download History | Track shared files per meeting | 🟦 Planned |
| File Size/Type Restrictions | Upload validation & limits | 🟦 Planned |

---

## 6. AI-Powered Features

| Feature | Description | Status |
|---|---|---|
| Live Transcription | Speech-to-text during meetings | 🟦 Planned |
| Meeting Summarization | AI-generated post-meeting summary | 🟦 Planned |
| Smart Notes / Action Items | Auto-extracted tasks from discussion | 🟦 Planned |
| AI Chatbot Assistant | In-app Q&A about meeting content | 🟦 Planned |
| Sentiment/Engagement Insights | Participation analytics (future) | 🟦 Planned |
| Noise Suppression (AI) | Background noise cancellation | 🟦 Planned |

---

## 7. Admin & Moderation

| Feature | Description | Status |
|---|---|---|
| Admin Dashboard | Platform-wide overview | 🟦 Planned |
| User Management | Suspend/ban/edit users | 🟦 Planned |
| Meeting Analytics | Usage stats, durations, participation | 🟦 Planned |
| Content Moderation | Report/flag inappropriate content | 🟦 Planned |
| System Health Monitoring | Server/socket health metrics | 🟦 Planned |
| Role & Permission Management | Configure access levels | 🟦 Planned |

---

## 8. Platform / Non-Functional Features

| Feature | Description | Status |
|---|---|---|
| Responsive UI (Tailwind) | Mobile-first responsive design | 🟦 Planned |
| Dark/Light Theme | Theme switching | 🟦 Planned |
| Notifications (in-app) | Real-time alerts via Socket.io | 🟦 Planned |
| Rate Limiting & Throttling | API abuse protection | 🟦 Planned |
| Logging & Monitoring | Centralized error/activity logs | 🟦 Planned |
| Horizontal Scalability | Multi-instance Socket.io (Redis adapter) | 🟦 Planned |
| CI/CD Pipeline | Automated build/test/deploy | 🟦 Planned |