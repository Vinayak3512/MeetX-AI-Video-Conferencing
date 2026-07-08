# API.md — API Module List

All endpoints below are `[Planned]`. Base path: `/api/v1`.

## Auth (`/auth`)
| Method | Endpoint | Purpose | Status |
|---|---|---|---|
| POST | `/auth/register` | Create new account | Planned |
| POST | `/auth/login` | Login, issue access + refresh token | Planned |
| POST | `/auth/refresh-token` | Rotate access token | Planned |
| POST | `/auth/logout` | Invalidate refresh token | Planned |
| POST | `/auth/forgot-password` | Send password reset link | Planned |
| POST | `/auth/reset-password` | Reset password via token | Planned |
| POST | `/auth/verify-email` | Confirm email via token | Planned |
| POST | `/auth/send-otp` | Send OTP for verification | Planned |
| POST | `/auth/verify-otp` | Verify submitted OTP | Planned |
| GET | `/auth/google` | Initiate Google OAuth | Planned |
| GET | `/auth/google/callback` | Google OAuth callback | Planned |
| GET | `/auth/me` | Get current authenticated user | Planned |

## Users (`/users`)
| Method | Endpoint | Purpose | Status |
|---|---|---|---|
| GET | `/users/:id` | Get user profile | Planned |
| PATCH | `/users/:id` | Update profile | Planned |
| POST | `/users/:id/avatar` | Upload avatar (Multer/Cloudinary) | Planned |
| DELETE | `/users/:id` | Deactivate/delete account | Planned |
| GET | `/users/:id/sessions` | List active sessions/devices | Planned |

## Meetings (`/meetings`)
| Method | Endpoint | Purpose | Status |
|---|---|---|---|
| POST | `/meetings` | Create instant/scheduled meeting | Planned |
| GET | `/meetings/:id` | Get meeting details | Planned |
| PATCH | `/meetings/:id` | Update meeting settings | Planned |
| DELETE | `/meetings/:id` | Cancel/delete meeting | Planned |
| POST | `/meetings/:id/join` | Join via password/link/QR | Planned |
| POST | `/meetings/:id/lock` | Lock/unlock meeting | Planned |
| GET | `/meetings/upcoming` | List upcoming meetings | Planned |
| GET | `/meetings/recent` | List recent meetings | Planned |
| GET | `/meetings/history` | Full meeting history | Planned |
| GET | `/meetings/:id/participants` | List/attendance for a meeting | Planned |
| POST | `/meetings/:id/host-controls` | Mute/remove/end (host only) | Planned |
| POST | `/meetings/:id/recording` | Start/stop recording metadata | Planned |

## Chat (`/chat`)
| Method | Endpoint | Purpose | Status |
|---|---|---|---|
| GET | `/chat/meeting/:meetingId` | Get in-meeting chat history | Planned |
| GET | `/chat/private/:userId` | Get private chat thread | Planned |
| POST | `/chat` | Send message (also emitted via socket) | Planned |
| PATCH | `/chat/:id/read` | Mark message read | Planned |

## Whiteboard (`/whiteboard`)
| Method | Endpoint | Purpose | Status |
|---|---|---|---|
| GET | `/whiteboard/:contextId` | Get whiteboard state | Planned |
| POST | `/whiteboard/:contextId` | Save whiteboard snapshot | Planned |
| POST | `/whiteboard/:contextId/undo` | Undo last action | Planned |
| POST | `/whiteboard/:contextId/redo` | Redo last undone action | Planned |
| GET | `/whiteboard/:contextId/notes` | Collaborative notes | Planned |
| GET | `/whiteboard/:contextId/code` | Collaborative code editor doc | Planned |

## Files (`/files`)
| Method | Endpoint | Purpose | Status |
|---|---|---|---|
| POST | `/files/upload` | Upload file to Cloudinary | Planned |
| GET | `/files/:id` | Get file metadata/URL | Planned |
| DELETE | `/files/:id` | Delete file | Planned |
| GET | `/files/meeting/:meetingId` | List files shared in a meeting | Planned |

## AI (`/ai`)
| Method | Endpoint | Purpose | Status |
|---|---|---|---|
| POST | `/ai/transcribe` | Trigger speech-to-text on a meeting recording | Planned |
| GET | `/ai/transcript/:meetingId` | Get full transcript | Planned |
| GET | `/ai/summary/:meetingId` | Get meeting summary | Planned |
| GET | `/ai/action-items/:meetingId` | Get extracted action items | Planned |
| POST | `/ai/search` | AI-powered search across meetings | Planned |
| POST | `/ai/chatbot` | Send message to meeting chatbot | Planned |
| POST | `/ai/translate` | Translate text/transcript | Planned |

## Admin (`/admin`)
| Method | Endpoint | Purpose | Status |
|---|---|---|---|
| POST | `/admin/organizations` | Create organization | Planned |
| GET | `/admin/organizations/:id` | Get organization details | Planned |
| POST | `/admin/teams` | Create team | Planned |
| POST | `/admin/channels` | Create channel | Planned |
| PATCH | `/admin/members/:id/role` | Assign/change member role | Planned |
| GET | `/admin/activity-logs` | Fetch audit/activity logs | Planned |
| GET | `/admin/reports/meetings` | Meeting usage reports | Planned |
| GET | `/admin/analytics` | Dashboard analytics data | Planned |
| GET | `/admin/users` | List/manage all users | Planned |
| POST | `/admin/feedback` | Submit/view feedback | Planned |

## Conventions
- All endpoints (except public auth routes) require `Authorization: Bearer <accessToken>`.
- All list endpoints support `?page=&limit=&sort=` query params.
- Full request/response contracts and error codes will be documented per-endpoint during implementation (Swagger/OpenAPI spec generated in Phase 1/7).
