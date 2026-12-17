# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## Project Overview

ConstructionSight-AI is a fullstack construction site management system with real-time camera monitoring, project lifecycle management, and team collaboration tools.

- **Backend**: FastAPI + SQLAlchemy ORM + PostgreSQL
- **Frontend**: React 18 + Vite + Bootstrap 5
- **Auth**: JWT (token-based) + Argon2 password hashing + httponly refresh cookies
- **No Alembic**: Database migrations are raw SQL in `backend/app/main.py:on_startup()`

---

## Quick Start

### Backend Setup

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate  # Windows
# or: source .venv/bin/activate  # Unix/Mac
python -m pip install --upgrade pip setuptools wheel
pip install -r requirements.txt

# Create admin account
python -m app.scripts.seed_admin

# Run server (from backend/ directory)
python -m uvicorn app.main:app --reload
```

Server runs at `http://localhost:8000`, API docs at `http://localhost:8000/docs`

### Frontend Setup

```bash
cd frontend
npm install
npm run dev  # dev server at http://localhost:5173
npm run build  # production build
npm run lint  # ESLint check
```

### Environment Files

- `backend/.env` — DB connection, JWT secret, email service, Cloudinary API
- `frontend/.env` — API_URL (set to `http://localhost:8000`)

---

## Architecture & Key Patterns

### Project Lifecycle (DRAFT → ACTIVE → ARCHIVED)

Projects flow through a 4-phase lifecycle, enforced at the database level:

1. **DRAFT** — Created by admin, can be edited/deleted, PM not yet in team
2. **SETUP_IN_PROGRESS** — PM accepted invitation, working through setup wizard
3. **ACTIVE** — Setup complete, project is live, all team writes allowed
4. **ARCHIVED** — Read-only, no mutations allowed (returns 400 on writes)

Key insight: The `projects.status` field gates all permission checks. See `backend/app/api/routes/projects.py` for enforcement.

### Wizard Pattern (Tab-Based Forms)

Project creation and camera configuration both use a **stateful multi-step wizard** component (`ProjectCreateContent.jsx`, `CameraEditContent.jsx`):

- **Admin shell mode** (`mode="admin_shell"`): 4 tabs (Type/Details/Assigned/Completed) for quick admin setup
- **PM setup mode** (`mode="pm_setup"`): 8 tabs with deeper configuration, PM-only fields
- **Tab navigation**: Previous/Next buttons + click to already-visited tabs (tracked via `maxReached` state)
- **Tab validation**: Each tab validates before allowing forward navigation
- **Optimistic updates**: Form state updates immediately; API call on final "Completed" tab

Key files: `frontend/src/components/projectsCreate/ProjectCreateContent.jsx`, `frontend/src/components/projectsCreate/TabCompleted.jsx`

### Event-Driven Real-Time Updates

Camera table and project table use **custom window events** for live updates without polling:

```javascript
// Dispatch from action handlers
window.dispatchEvent(new Event('cs:cameras-stats-refresh'))
window.dispatchEvent(new Event('cs:projects-stats-refresh'))

// Listen in table components
useEffect(() => {
  window.addEventListener('cs:cameras-stats-refresh', load)
  return () => window.removeEventListener('cs:cameras-stats-refresh', load)
}, [])
```

This provides instant visual feedback: user clicks "archive" → button optimistically disables → event fires → table reloads with updated status. See `frontend/src/components/adminProjects/CameraTable.jsx` and `ProjectsTable.jsx`.

### API Design

All routes follow RESTful patterns with these verb mappings:

- `POST /admin/projects` — Create project (returns ProjectCreateResponse with invitation token)
- `PATCH /admin/projects/{id}` — Edit project details (DRAFT status only)
- `DELETE /admin/projects/{id}` — Delete project (DRAFT status only, cascades to sites)
- `PATCH /admin/projects/{id}/status` — Archive project (ACTIVE → ARCHIVED)
- `POST /admin/projects/{id}/unarchive` — Restore project (ARCHIVED → ACTIVE)

Project invitations:
- `POST /invitations/accept/{token}` — PM accepts invite (creates ProjectMembership)
- `POST /admin/projects/{id}/invitations/{inv_id}/resend` — Resend invitation email

Camera endpoints:
- `POST /admin/cameras` — Register new camera
- `PATCH /admin/cameras/{id}` — Update camera identity (name, vendor, model, serial)
- `PATCH /admin/cameras/{id}/credentials` — Update connection details (RTSP, ONVIF, auth)
- `POST /admin/cameras/{id}/verify` — Trigger health check

All requests require JWT bearer token. Admin routes require `platform_role == "admin"`.

### Database & Models

**Key tables** (see `backend/app/models/`):

- `users` — Accounts with platform_role (admin/user), is_approved flag
- `refresh_tokens` — Family-based theft detection (token_version per user, invalidates family on new issue)
- `projects` — name, location, status, site_id, created_by
- `project_invitations` — email, project_id, token, expires_at, status (PENDING/ACCEPTED/EXPIRED)
- `project_memberships` — (user_id, project_id) unique pair, role, status (ACTIVE/REMOVED)
- `sites` — Construction site records; auto-created when project created; cascade-deleted when project deleted
- `cameras` — Camera metadata + ONVIF config; belongs_to site and project
- `auth_events` — Audit log for logins, project lifecycle events

**No cascade FKs defined in models** — all cascade logic handled explicitly in service code. This prevents surprise deletes and makes audit trails clear.

### Authentication

JWT tokens are issued on login and stored client-side. Token claims:

```
{
  "sub": "user_id",
  "platform_role": "admin" | "user",
  "exp": Unix timestamp,
  "iat": Unix timestamp,
  "iss": "ConstructionSight",
  "aud": "ConstructionSight-Client",
  "jti": "unique token id (for revocation tracking)",
  "ver": token_version
}
```

Refresh tokens are httponly cookies (unreadable by JS, immune to XSS theft). On logout, `token_version` in users table is incremented, invalidating all old refresh tokens (family revocation).

Key files:
- `backend/app/core/security.py` — Token creation/decode
- `backend/app/api/routes/auth.py` — Login/logout/refresh endpoints
- `backend/app/api/deps.py` — `get_current_user`, `require_admin` dependencies
- `frontend/src/utils/api.js` — `apiGet`/`apiPost` helpers that inject bearer token + handle 401 refresh

### Logging & Audit Trail

All mutations use `log_event(db, event_type, user_id, details)` helper from `backend/app/api/deps.py`. Events are stored in `auth_events` table with timestamps. Examples:

```python
log_event(db, "project_created", admin.id, {"project_name": body.name})
log_event(db, "pm_invited", admin.id, {"project_id": project.id, "pm_email": email})
log_event(db, "project_deleted", admin.id, {"project_id": project_id, "site_id": project.site_id})
```

### Email Service

Emails are sent **always after `db.commit()`**, never before. This ensures DB state is durable before email fails (email failures don't roll back DB changes). Email sending is non-blocking (async).

Current implementation: stub logger (prints to console). For production, configure email service in `.env`:

```
EMAIL_PROVIDER=sendgrid  # or mailgun, smtp, etc.
EMAIL_API_KEY=...
```

See `backend/app/services/` for email helpers.

---

## Frontend Structure

```
src/
  pages/
    admin/
      projects-create.jsx    — Admin shell to create projects
      projects-list.jsx      — All projects table with edit/archive/delete actions
      cameras-list.jsx       — All cameras table with verify/archive actions
      cameras-edit.jsx       — Camera edit wizard (4 tabs: Identity/Connection/ONVIF/Completed)
    user/
      user-projects.jsx      — PM's project list
  components/
    projectsCreate/
      ProjectCreateContent.jsx  — Multi-step project wizard (admin vs PM modes)
      TabCompleted.jsx          — Final tab with submit logic
      TabProjectDetails.jsx     — Project name, location, etc.
      TabProjectAssigned.jsx    — PM selection (existing user or invite by email)
    cameras/
      CameraEditContent.jsx     — Multi-step camera edit wizard
      CameraVerifyView.jsx      — Camera health check display
      CameraTable.jsx           — Registry with real-time status updates
    shared/
      PageHeader.jsx            — Top bar with nav buttons
      LayoutAuth.jsx            — Auth wrapper with sidebar
  route/
    router.jsx                — All routes, route guards
  utils/
    api.js                    — apiGet/apiPost/apiPatch/apiDelete helpers
    topTostError.js           — Toast error notifications
```

### Key Frontend Patterns

**useParams for URL-based data loading**:

```javascript
// cameras-edit.jsx
const { id } = useParams()
// Then pass to <CameraEditContent cameraId={id} />
// In CameraEditContent, useEffect fetches /admin/cameras/{id} on mount
```

This pattern ensures each page instance auto-loads its specific resource and re-fetches on URL change.

**Optimistic updates in action handlers**:

```javascript
const handleArchive = async () => {
  // 1. Update local state immediately (optimistic)
  setCamera(p => ({ ...p, archived: true }))

  // 2. Make API call
  await apiPost(`/admin/cameras/${id}/archive`, {})

  // 3. Dispatch event so table reloads
  window.dispatchEvent(new Event('cs:cameras-stats-refresh'))
}
```

If API fails, user sees a toast error; local state may be out of sync but next page refresh fixes it.

**Modal/dropdown disable styling**:

Instead of showing error toasts, use visual feedback (opacity, cursor, title tooltip):

```jsx
<button
  disabled={status !== 'ACTIVE'}
  className={status !== 'ACTIVE' ? 'opacity-50 pe-none' : ''}
  style={{ pointerEvents: status !== 'ACTIVE' ? 'none' : 'auto' }}
  title="Only active projects can be archived"
>
  Archive
</button>
```

---

## Backend Structure

```
app/
  main.py                    — FastAPI app + startup migrations
  core/
    db.py                    — SQLAlchemy Base + engine
    security.py              — JWT encode/decode
    config.py                — Settings from .env
  models/
    user.py, project.py, ...  — SQLAlchemy ORM models
  schemas/
    project.py, auth.py, ...  — Pydantic request/response shapes
  api/
    deps.py                  — Shared dependencies (get_current_user, log_event)
    routes/
      auth.py                — Login/logout/refresh
      admin_projects.py      — POST/PATCH/DELETE /admin/projects
      projects.py            — PATCH /projects/{id}/setup, POST /projects/{id}/activate
      invitations.py         — POST /invitations/accept/{token}
      admin_cameras.py       — Camera CRUD + verify/archive endpoints
  services/
    camera_scheduler.py      — Background health-check scheduler
    email_service.py         — Send emails (stub or real)
```

### Adding a New API Endpoint

1. Define Pydantic schema in `backend/app/schemas/myfeature.py`
2. Create route file `backend/app/api/routes/myfeature.py` with `router = APIRouter(prefix="/admin/myfeature")`
3. Import + register in `main.py`: `app.include_router(myfeature_router)`
4. Use `Depends(get_db)` and `Depends(require_admin)` for DB + auth

Example:

```python
# schemas/myfeature.py
from pydantic import BaseModel

class MyFeatureCreate(BaseModel):
    name: str

# routes/myfeature.py
from fastapi import APIRouter, Depends, HTTPException
from ..deps import get_db, require_admin, log_event

router = APIRouter(prefix="/admin/myfeature", tags=["admin-myfeature"])

@router.post("", status_code=201)
def create_feature(
    body: MyFeatureCreate,
    db: Session = Depends(get_db),
    admin: User = Depends(require_admin),
):
    feature = MyFeature(name=body.name, created_by=admin.id)
    db.add(feature)
    log_event(db, "feature_created", admin.id, {"name": body.name})
    db.commit()
    db.refresh(feature)
    return feature

# main.py
from .api.routes.myfeature import router as myfeature_router
app.include_router(myfeature_router)
```

### Database Migrations (No Alembic)

All schema changes go in `backend/app/main.py:on_startup()` as raw SQL:

```python
@app.on_event("startup")
def on_startup():
    Base.metadata.create_all(bind=engine)
    with engine.begin() as conn:
        # Existing table fix
        conn.execute(text("""
            ALTER TABLE users
            ADD COLUMN IF NOT EXISTS can_create_project BOOLEAN DEFAULT FALSE
        """))

        # New table
        conn.execute(text("""
            CREATE TABLE IF NOT EXISTS my_new_table (
                id INTEGER PRIMARY KEY,
                name VARCHAR(255) NOT NULL,
                created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
            )
        """))
```

**Important**: Always use `IF NOT EXISTS` or `IF EXISTS` to make migrations idempotent (safe to run on restart).

### Camera Scheduler

Background task that polls camera health every 5 minutes (configurable):

- Defined in `backend/app/services/camera_scheduler.py`
- Started in `main.py:on_startup()` as APScheduler job
- Reads config from `scheduler_config` DB table (singleton row id=1)
- Can be toggled on/off and interval updated via `PATCH /admin/cameras/scheduler/config` without restart

See the plan file for full implementation details.

---

## Testing

No test suite currently configured. For future additions:

- Backend: pytest with SQLAlchemy test fixtures
- Frontend: Jest + React Testing Library
- Run tests before committing: verify no regressions in core flows (auth, project CRUD, camera verify)

---

## Important Design Decisions

1. **Status Enum Enforcement**: Project status gates all mutations. Always check `project.status` before allowing writes.

2. **Invitation Token Pattern**: Tokens are 48-byte URL-safe random strings (via `secrets.token_urlsafe(48)`). Unique per project per email. Expires 7 days after issue.

3. **Site Cascade Delete**: When a project is deleted, its associated site is also deleted (via explicit SQL delete in endpoint, not FK cascade). This keeps sites clean and audit logs clear.

4. **No PENDING Membership Status**: Memberships only exist in ACTIVE or REMOVED state. Pending status is handled by `ProjectInvitation` table separately. Once invite accepted, membership is created as ACTIVE.

5. **JWT Refresh Token Family**: All refresh tokens for a user belong to a "family" tracked by `token_version`. When user logs in on new device, `token_version` increments, invalidating all old tokens from old family. This prevents stolen token attacks.

6. **Optimistic UI Updates**: Frontend updates state immediately before API call. If API fails, toast error is shown; full page refresh syncs state. This feels responsive even on slow networks.

7. **Event-Driven Table Refresh**: Instead of polling, components listen for custom window events dispatched after mutations. This reduces DB load and provides instant feedback.

---

## Common Tasks

### Add a New Project Field

1. Add column to `projects` table in `main.py:on_startup()`:
   ```python
   conn.execute(text("ALTER TABLE projects ADD COLUMN IF NOT EXISTS my_field VARCHAR(255)"))
   ```

2. Update Project model: add `my_field = Column(String(255), nullable=True)` to `backend/app/models/project.py`

3. Update ProjectCreate/ProjectEdit schemas: add `my_field: Optional[str] = None` to Pydantic classes in `backend/app/schemas/project.py`

4. Update endpoint handlers in `backend/app/api/routes/admin_projects.py` and `backend/app/api/routes/projects.py`

5. Update frontend form in `frontend/src/components/projectsCreate/TabProjectDetails.jsx`

### Debug API Calls

- Open browser DevTools → Network tab
- Check request/response payloads
- Look for 401 (auth expired) or 400 (validation error) responses
- Backend logs (console where uvicorn runs) show `log_event` calls with details

### Check User Permissions

Use `Depends(require_admin)` to restrict to admins only. For project-level perms:

```python
@router.patch("/{project_id}")
def edit_project(
    project_id: int,
    ...,
    user: User = Depends(get_current_user),
):
    project = db.query(Project).filter(Project.id == project_id).first()
    if not project:
        raise HTTPException(status_code=404, detail="Project not found")

    # Check user is PM or created project
    membership = db.query(ProjectMembership).filter(
        ProjectMembership.project_id == project_id,
        ProjectMembership.user_id == user.id
    ).first()
    if not membership and project.created_by != user.id:
        raise HTTPException(status_code=403, detail="Insufficient permissions")
```

### Add a New Toast Notification

Import helper and call:

```javascript
import topTostError from '@/utils/topTostError'

try {
  await apiPost('/some/endpoint', {})
  // Success! Optional success toast
  topTostError('Success!', 'success')  // Note: function name is misleading; pass 'success' for success
} catch (err) {
  topTostError(err.response?.data?.detail || 'Failed')
}
```

---

## Troubleshooting

**"Unexpected Application Error! 404 Not Found"** on page click:
- Check route exists in `frontend/src/route/router.jsx`
- Verify component path matches import

**API returns 401 Unauthorized:**
- JWT token expired or invalid
- Check frontend `utils/api.js` refresh token logic
- Verify `Authorization: Bearer {token}` header is sent

**Database migration fails on startup:**
- Check SQL syntax in `main.py:on_startup()`
- Verify `IF NOT EXISTS` clause present (idempotency)
- Look for FK constraint violations (delete orphaned rows first)

**Camera verify page shows stale data:**
- Check `useParams()` correctly extracts camera ID from URL
- Verify API call in `loadCamera()` uses correct endpoint `/admin/cameras/{id}`
- Polling should auto-refresh every 5 seconds; check browser console for errors

---

## User Preferences & Guarantees

This codebase values:

- **Clean enterprise architecture** with clear separation of concerns (models → schemas → routes → services)
- **Audit logging** on all mutations (via `log_event` helper)
- **No security shortcuts** — passwords hashed with Argon2, tokens secured with JWTs, refresh cookies httponly
- **Defensive UI patterns** — disabled buttons with visual feedback, toast errors, optimistic updates
- **Automatic data integrity** — cascade deletes, enum status enforcement, family-based token revocation

Always apply these principles when extending the codebase.
