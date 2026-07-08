# USER_ROLES.md — Roles & Permissions

## Role List

| Role | Scope | Description |
|---|---|---|
| **Super Admin** | Platform-wide | Manages all organizations, system settings, and has full audit access. |
| **Org Admin** | Organization | Manages teams, channels, and members within their organization; views org-level analytics and audit logs. |
| **Team Owner/Manager** | Team | Manages team membership and channels within a team. |
| **Meeting Host** | Meeting | Creates the meeting; has elevated in-meeting controls. |
| **Co-Host** | Meeting | Delegated host privileges granted by the Host. |
| **Participant / Member** | Meeting / Team | Standard user with base access to join meetings, chat, and collaborate. |
| **Guest** | Meeting | Joins via invite link/QR without a full account (limited permissions, may require host approval via waiting room). |

## Permission Matrix

| Capability | Super Admin | Org Admin | Team Manager | Host | Co-Host | Participant | Guest |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Manage all organizations | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Manage own organization | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Manage teams/channels | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| View org analytics/audit logs | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Create/schedule meetings | ✅ | ✅ | ✅ | ✅ | — | ✅ | ❌ |
| Set meeting password / lock meeting | ✅ | — | — | ✅ | ✅ | ❌ | ❌ |
| Admit from waiting room | ✅ | — | — | ✅ | ✅ | ❌ | ❌ |
| Mute/remove participants | ✅ | — | — | ✅ | ✅ | ❌ | ❌ |
| Start/stop recording | ✅ | — | — | ✅ | ✅ | ❌ | ❌ |
| Join meeting | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (if allowed) |
| Use chat / whiteboard / notes / code editor | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (limited) |
| View AI transcript/summary | ✅ | ✅* | ✅* | ✅ | ✅ | ✅* | ❌ |
| Access admin dashboard | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |

`*` subject to organization-level sharing settings.

## Notes
- Roles are layered: platform role (Super Admin) → organization role (Org Admin) → team role (Manager/Member) → per-meeting role (Host/Co-Host/Participant/Guest). A user's effective permissions in any context are the union of these, evaluated by the RBAC middleware described in `ARCHITECTURE.md`.
- Guest access (no account) is optional per organization/meeting policy and always subject to waiting-room approval.
