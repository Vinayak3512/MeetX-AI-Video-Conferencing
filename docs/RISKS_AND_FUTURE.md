# RISKS_AND_FUTURE.md

## Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Mesh WebRTC topology doesn't scale past small groups | Call quality degrades in larger meetings | Document SFU (e.g. mediasoup) migration path; cap mesh meeting size initially |
| Socket.io state not shared across multiple server instances | Presence/rooms break under horizontal scaling | Plan Redis adapter integration before scaling beyond one instance |
| AI provider cost/rate limits | Transcription/summary features throttled or expensive at scale | Cache AI outputs, batch processing, monitor usage against provider quotas |
| TURN relay bandwidth cost | Calls behind restrictive NAT/firewalls increase server-side relay cost | Choose TURN provider with usage-based pricing; monitor relay vs. direct connection ratio |
| Real-time collaboration conflict resolution (whiteboard/code editor) | Data loss/inconsistency with concurrent edits | Evaluate CRDT/OT libraries (e.g. Yjs) rather than naive last-write-wins |
| Recording storage growth | Cloudinary/storage costs scale with usage | Store recordings with lifecycle/retention policy; consider cheaper cold storage for old recordings |
| Third-party auth/email outages | Users blocked from registering/resetting password | Add fallback SMTP provider; monitor provider status |
| Scope creep across many modules | Delays across the 8-phase roadmap | Enforce phase exit criteria in `ROADMAP.md`; features not tied to a phase get deferred to "Future Enhancements" |

## Future Enhancements
- Migrate real-time video topology from mesh to SFU (mediasoup/Janus) for larger meetings.
- Add Redis adapter for Socket.io to support multi-instance horizontal scaling.
- Introduce TypeScript across client/server for stronger type safety.
- CRDT-based (e.g. Yjs) conflict resolution for whiteboard, notes, and code editor.
- Native mobile clients (React Native) reusing Redux/service layer.
- End-to-end encryption option for sensitive meetings.
- Breakout rooms within a meeting.
- Calendar integrations (Google Calendar/Outlook sync) beyond in-app scheduling.
- Advanced analytics: engagement scoring, speaking-time breakdowns.
- Error tracking/observability stack (e.g. Sentry, Datadog) integration.
- Multi-region deployment for lower-latency global signaling.
- Offline-first support for collaborative notes.

## Out of Scope (Current Version)
- In-house media processing/transcoding (delegated to Cloudinary/browser APIs).
- Building AI models in-house (uses Gemini/OpenAI APIs instead).
- Native desktop applications.
