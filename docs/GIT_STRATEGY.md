# GIT_STRATEGY.md — Branching Strategy

## Model: Trunk-based with short-lived feature branches (Git Flow–lite)

## Branches

| Branch | Purpose |
|---|---|
| `main` | Always production-ready; deploys to production on merge. |
| `develop` | Integration branch; deploys to staging automatically. |
| `feature/<module>-<short-desc>` | One branch per feature/task (e.g. `feature/auth-jwt-login`). |
| `fix/<short-desc>` | Bug fixes off `develop`. |
| `hotfix/<short-desc>` | Urgent fixes off `main`, merged back into both `main` and `develop`. |
| `release/<version>` | Stabilization branch before a production release (optional, used for larger releases). |

## Workflow
1. Branch off `develop` for new work: `feature/meeting-waiting-room`.
2. Commit using Conventional Commits (see below).
3. Open a PR into `develop`; require at least one review and passing CI.
4. Squash-merge into `develop`.
5. Periodically cut a `release/x.y.z` branch from `develop` for final QA, or merge `develop` → `main` directly for continuous delivery projects.
6. Tag releases on `main` (`v1.0.0`, `v1.1.0`, ...).

## Commit Message Convention (Conventional Commits)
```
<type>(<scope>): <short summary>

[optional body]
[optional footer]
```
Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `perf`, `ci`.

Examples:
- `feat(auth): add refresh token rotation`
- `fix(webrtc): handle ICE candidate race condition`
- `docs(api): document AI transcript endpoints`

## Branch Naming Rules
- All lowercase, hyphen-separated.
- Prefix required: `feature/`, `fix/`, `hotfix/`, `release/`, `chore/`.
- Include the module name from `ROADMAP.md` where relevant (e.g. `feature/collab-whiteboard-undo-redo`).

## Pull Request Rules
- PR title follows Conventional Commit format.
- PR description links the relevant item in `FEATURES.md`/`ROADMAP.md` phase.
- CI (lint, test, build) must pass before merge.
- No direct commits to `main` or `develop`.
