# DATABASE.md — MongoDB Collection Planning

This document defines the 12 core collections for MeetX and how they relate. **No field-level schemas are included here** — this is purpose and relationship planning only; schemas belong in the implementation phase (Module 2+).

## Collection List

| # | Collection | Purpose |
|---|---|---|
| 1 | `users` | Core identity: profile, credentials, auth providers, roles, preferences |
| 2 | `organizations` | Top-level workspace tenant for teams and admin controls |
| 3 | `teams` | Groupings of users within an organization |
| 4 | `channels` | Sub-groupings within a team (topic-based collaboration spaces) |
| 5 | `meetings` | Meeting instances: scheduling, password, host, status, settings |
| 6 | `meetingParticipants` | Join records: who attended, when, role in the meeting, attendance status |
| 7 | `chatMessages` | Meeting chat and private chat messages |
| 8 | `whiteboards` | Whiteboard session state (shapes, sticky notes, snapshots) |
| 9 | `collaborativeDocs` | Collaborative notes and Monaco code editor documents |
| 10 | `files` | Metadata for files shared/uploaded (Cloudinary references) |
| 11 | `aiArtifacts` | Transcripts, summaries, action items, chatbot conversation logs |
| 12 | `activityLogs` | Audit trail: admin actions, security events, system activity |

## Purpose Detail

**users** — Single source of truth for identity. Referenced by nearly every other collection as the actor performing an action.

**organizations** — Enterprise container. An organization owns teams, members, and admin-level settings/branding.

**teams** — Belongs to one organization; has many members (users) with team-scoped roles.

**channels** — Belongs to one team; scopes chat and collaboration to a topic or project.

**meetings** — Central entity for video conferencing. Has one host (user), optional link to a channel, and lifecycle status (scheduled/live/ended).

**meetingParticipants** — Join table between `users` and `meetings`, capturing per-meeting role (host/co-host/attendee), join/leave timestamps, and attendance duration — kept separate from `meetings` to avoid unbounded array growth.

**chatMessages** — Linked to either a `meeting` (in-call chat) or a `channel` (persistent team chat), and always to a sender (`user`).

**whiteboards** — One-to-one (or one-to-many for reused boards) with a `meeting` or `channel`; stores current board state and revision history.

**collaborativeDocs** — Notes and code editor documents; linked to a `meeting` or `channel`, with a list of contributing `users`.

**files** — Any uploaded asset (avatar, shared file, recording thumbnail); references the uploading `user` and optionally the `meeting`/`channel` context, plus the Cloudinary URL/public ID.

**aiArtifacts** — Derived AI output tied 1:1 (or 1:many for chatbot turns) to a `meeting`; stores transcript text, summary, extracted action items, and translation outputs.

**activityLogs** — Append-only log referencing the acting `user`, the `organization` (if applicable), an action type, and a target entity reference — used for admin audit views.

## Relationship Diagram

```
organizations 1───* teams 1───* channels 1───* chatMessages
     │                │              │
     │                │              ├──1───* whiteboards
     │                │              └──1───* collaborativeDocs
     │                │
     │                *───* users  (team membership)
     │
     *───* users  (org membership)

users 1───* meetings            (host)
users *───* meetings            (via meetingParticipants)
meetings 1───* meetingParticipants
meetings 1───* chatMessages
meetings 1───* whiteboards
meetings 1───* collaborativeDocs
meetings 1───1 aiArtifacts       (per-meeting AI output)
meetings 1───* files             (shared files/recording metadata)

users 1───* files                (uploader)
users 1───* activityLogs         (actor)
organizations 1───* activityLogs (scope)
```

**Legend:** `1───*` one-to-many, `*───*` many-to-many (via junction collection or array of ObjectIds), `1───1` one-to-one.

## Design Notes
- `meetingParticipants` is deliberately a separate collection (not an embedded array on `meetings`) because attendance data grows unbounded and needs its own indexes (by `userId`, by `meetingId`).
- `chatMessages`, `whiteboards`, and `collaborativeDocs` share a common "context reference" pattern — each document points to **either** a `meetingId` **or** a `channelId`, never both — enabling reuse of the same collections for in-call and persistent team collaboration.
- `aiArtifacts` is kept separate from `meetings` so large transcript text doesn't bloat the frequently-read meeting document.
- Indexing strategy (compound indexes on `meetingId`, `userId`, timestamps) is detailed in `SECURITY.md` / performance section of `ROADMAP.md` Phase 7.
