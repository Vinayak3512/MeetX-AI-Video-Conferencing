# FEATURES.md — Complete Feature List

All features below are tagged **`[Planned]`**. Update the tag to `[In Progress]` or `[Done]` as work proceeds.

## 1. Authentication & User Management
- [Planned] User registration (email + password)
- [Planned] Login with JWT (access + refresh token)
- [Planned] Refresh token rotation
- [Planned] Forgot password
- [Planned] Reset password
- [Planned] Email verification
- [Planned] OTP verification (login / signup)
- [Planned] Google OAuth login
- [Planned] Role-based authorization (RBAC)
- [Planned] User profile management (view/update)
- [Planned] Avatar upload (Multer + Cloudinary)
- [Planned] Account deactivation/deletion
- [Planned] Session management (active devices)

## 2. Meeting Management
- [Planned] Instant meeting creation
- [Planned] Scheduled meetings with calendar integration
- [Planned] Meeting password protection
- [Planned] Waiting room / lobby
- [Planned] Meeting invite links
- [Planned] QR code join
- [Planned] Meeting history log
- [Planned] Calendar view (upcoming/past)
- [Planned] Upcoming meetings widget
- [Planned] Recent meetings widget
- [Planned] Host controls (mute all, remove participant, end meeting)
- [Planned] Attendance tracking
- [Planned] Recording metadata storage (not raw video processing)

## 3. Real-Time Communication (WebRTC + Socket.io)
- [Planned] Socket.io room-based architecture
- [Planned] User presence indicators
- [Planned] Typing indicators
- [Planned] Real-time notifications
- [Planned] WebRTC signaling server
- [Planned] Peer-to-peer connections (mesh/SFU decision documented in ARCHITECTURE.md)
- [Planned] STUN server integration
- [Planned] TURN server fallback
- [Planned] ICE candidate exchange
- [Planned] Video calling
- [Planned] Audio calling
- [Planned] Camera switching (front/back, device select)
- [Planned] Microphone mute/unmute
- [Planned] Screen sharing
- [Planned] Pin participant view
- [Planned] Speaker view / Grid view toggle
- [Planned] Raise hand
- [Planned] Meeting lock (prevent new joins)
- [Planned] Recording hooks (start/stop signals, storage pointer)
- [Planned] Bandwidth optimization (simulcast/adaptive bitrate strategy)
- [Planned] Reconnect logic on network drop
- [Planned] Connection error handling & diagnostics

## 4. Collaboration Tools
- [Planned] In-meeting group chat
- [Planned] Private 1:1 chat
- [Planned] Emoji reactions
- [Planned] Typing indicator (chat)
- [Planned] Read receipts
- [Planned] Shared whiteboard
- [Planned] Whiteboard sticky notes
- [Planned] Whiteboard shapes/drawing tools
- [Planned] Whiteboard undo/redo
- [Planned] File sharing (Cloudinary-backed)
- [Planned] Collaborative notes (real-time text sync)
- [Planned] Collaborative code editor (Monaco)
- [Planned] Live socket-based synchronization for all collaboration surfaces

## 5. AI Features
- [Planned] Speech-to-text during meetings
- [Planned] Full meeting transcript generation
- [Planned] AI-generated meeting summary
- [Planned] Action item extraction from transcript
- [Planned] AI-powered search across meetings/transcripts
- [Planned] In-meeting AI chatbot assistant
- [Planned] Real-time/post-meeting translation
- [Planned] Gemini/OpenAI API integration layer
- [Planned] Prompt template management

## 6. Team Workspace & Admin
- [Planned] Organization creation & management
- [Planned] Teams within organizations
- [Planned] Channels within teams
- [Planned] Member role assignment
- [Planned] Granular permissions system
- [Planned] Activity logs
- [Planned] System notifications
- [Planned] Usage reports
- [Planned] Analytics dashboard (charts)
- [Planned] User feedback collection
- [Planned] Admin dashboard
- [Planned] User management (admin)
- [Planned] Meeting reports (admin)
- [Planned] Audit logs (admin)

## 7. Platform / Non-Functional
- [Planned] Rate limiting
- [Planned] Helmet security headers
- [Planned] CORS configuration
- [Planned] MongoDB indexing strategy
- [Planned] Lazy loading (frontend)
- [Planned] Image optimization
- [Planned] CI/CD pipeline (GitHub Actions)
- [Planned] Automated testing (unit/integration)
- [Planned] Production monitoring/logging
