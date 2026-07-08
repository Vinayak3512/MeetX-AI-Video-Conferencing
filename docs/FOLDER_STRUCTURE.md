# FOLDER_STRUCTURE.md

## Root

```
meetx/
├── client/
├── server/
├── docs/
├── .github/workflows/     # CI/CD pipelines
├── .env.example
├── README.md
└── package.json           # root scripts (concurrently run client+server, etc.)
```

## Client (React)

```
client/
├── public/
├── src/
│   ├── assets/              # images, icons, fonts
│   ├── components/
│   │   ├── atoms/            # Button, Input, Avatar, Badge
│   │   ├── molecules/         # FormField, MeetingCard, ChatBubble
│   │   ├── organisms/          # Sidebar, Navbar, WhiteboardCanvas
│   │   └── templates/           # DashboardLayout, AuthLayout
│   ├── pages/                    # LandingPage, LoginPage, DashboardPage, MeetingRoomPage
│   ├── features/                  # Redux Toolkit slices: authSlice, meetingSlice, chatSlice
│   ├── routes/                     # AppRoutes.jsx, ProtectedRoute.jsx
│   ├── hooks/                       # useAuth, useSocket, useWebRTC
│   ├── services/                     # api/auth.js, api/meetings.js (Axios)
│   ├── sockets/                       # socketClient.js, meetingSocketHandlers.js
│   ├── context/                        # ThemeContext (if not fully in Redux)
│   ├── utils/                           # formatters, validators, constants
│   ├── App.jsx
│   └── main.jsx
├── tailwind.config.js
├── vite.config.js (or webpack config)
└── package.json
```

## Server (Express)

```
server/
├── src/
│   ├── config/            # db.js, cloudinary.js, env.js, passport.js (Google OAuth)
│   ├── models/              # User.js, Meeting.js, ChatMessage.js, Whiteboard.js ...
│   ├── controllers/          # auth.controller.js, meeting.controller.js
│   ├── services/               # auth.service.js, ai.service.js, email.service.js
│   ├── routes/                   # auth.routes.js, meeting.routes.js, index.js
│   ├── middlewares/                # auth.middleware.js, rbac.middleware.js, errorHandler.js, rateLimiter.js
│   ├── sockets/                      # index.js, meeting.socket.js, chat.socket.js
│   ├── webrtc/                         # signaling.js, roomManager.js
│   ├── validators/                      # auth.validator.js, meeting.validator.js
│   ├── utils/                             # logger.js, tokenUtils.js, apiResponse.js
│   ├── jobs/                                # transcriptionJob.js, cleanupJob.js
│   ├── app.js
│   └── server.js
├── tests/
│   ├── unit/
│   └── integration/
├── .env.example
└── package.json
```

## Folder Naming Rules
- All folder names: **lowercase, kebab-case** if multi-word (e.g. `sticky-notes/` not `StickyNotes/`), except conventional single-word folders (`models`, `routes`, `utils`).
- Group by **domain/feature** at the top of `features/` (client) and by **layer** at the top of `src/` (server) — do not mix the two strategies within the same directory level.
- Test files live alongside a mirrored path under `tests/`, not interleaved with source files.
- No folder should mix concerns (e.g. don't put socket handlers inside `controllers/`).

See `NAMING_CONVENTIONS.md` for file- and variable-level naming rules.
