# FUNCTIONAL_REQUIREMENTS.md

Each requirement is identified as `FR-<module>-<number>`, all currently `[Planned]`.

## Authentication (FR-AUTH)
- **FR-AUTH-1**: The system shall allow a user to register with email and password.
- **FR-AUTH-2**: The system shall issue a JWT access token and refresh token on successful login.
- **FR-AUTH-3**: The system shall allow refresh tokens to be exchanged for new access tokens without re-entering credentials.
- **FR-AUTH-4**: The system shall support password reset via a time-limited emailed link.
- **FR-AUTH-5**: The system shall support account verification via emailed link or OTP.
- **FR-AUTH-6**: The system shall support login/signup via Google OAuth.
- **FR-AUTH-7**: The system shall enforce role-based access control on protected routes.

## Meetings (FR-MEET)
- **FR-MEET-1**: The system shall allow a user to create an instant meeting.
- **FR-MEET-2**: The system shall allow a user to schedule a future meeting.
- **FR-MEET-3**: The system shall allow a host to set a meeting password.
- **FR-MEET-4**: The system shall support a waiting room where the host approves entry.
- **FR-MEET-5**: The system shall generate a shareable invite link and QR code per meeting.
- **FR-MEET-6**: The system shall record attendance (join/leave time) per participant.
- **FR-MEET-7**: The system shall allow the host to mute, remove, or lock out participants.
- **FR-MEET-8**: The system shall store recording metadata (not perform video processing itself).

## Real-Time Communication (FR-RTC)
- **FR-RTC-1**: The system shall establish WebRTC peer connections between meeting participants using Socket.io for signaling.
- **FR-RTC-2**: The system shall use STUN for NAT traversal and fall back to TURN when direct connection fails.
- **FR-RTC-3**: The system shall support enabling/disabling camera and microphone independently.
- **FR-RTC-4**: The system shall support screen sharing as an alternate/additional video track.
- **FR-RTC-5**: The system shall support pinning a participant and toggling speaker/grid view.
- **FR-RTC-6**: The system shall support a "raise hand" signal visible to all participants.
- **FR-RTC-7**: The system shall attempt automatic reconnection on transient network loss.

## Collaboration (FR-COLLAB)
- **FR-COLLAB-1**: The system shall provide real-time in-meeting group chat.
- **FR-COLLAB-2**: The system shall provide private 1:1 chat between users.
- **FR-COLLAB-3**: The system shall provide a shared whiteboard with shapes, sticky notes, and undo/redo.
- **FR-COLLAB-4**: The system shall support file sharing with uploads stored via Cloudinary.
- **FR-COLLAB-5**: The system shall provide collaborative notes synced in real time across participants.
- **FR-COLLAB-6**: The system shall provide a collaborative code editor (Monaco) synced in real time.

## AI Features (FR-AI)
- **FR-AI-1**: The system shall transcribe meeting audio to text.
- **FR-AI-2**: The system shall generate a summary of a completed meeting.
- **FR-AI-3**: The system shall extract action items from a meeting transcript.
- **FR-AI-4**: The system shall support natural-language search across a user's meeting history.
- **FR-AI-5**: The system shall provide an in-meeting AI chatbot assistant.
- **FR-AI-6**: The system shall support translating transcript/chat content between supported languages.

## Team Workspace & Admin (FR-ADMIN)
- **FR-ADMIN-1**: The system shall allow creation of organizations, teams, and channels.
- **FR-ADMIN-2**: The system shall allow assigning roles/permissions to members within an organization or team.
- **FR-ADMIN-3**: The system shall log administrative and security-relevant activity to an audit trail.
- **FR-ADMIN-4**: The system shall provide an analytics dashboard summarizing meeting and usage data.
- **FR-ADMIN-5**: The system shall allow collecting and reviewing user feedback.
