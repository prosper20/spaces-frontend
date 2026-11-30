<p align="center">
  <img src="docs/screenshots/welcome-desktop.jpg" alt="Spaces — your collaborative hub for study groups and projects" width="100%"/>
</p>

# Spaces — Frontend

**A collaboration hub for student project groups and their supervisors: groups, projects, tasks, sessions and group chat in one dashboard.**

🌐 **Live:** [spaces-frontend-omega.vercel.app](https://spaces-frontend-omega.vercel.app) · 🧩 **Backend API:** [prosper20/spaces-backend](https://github.com/prosper20/spaces-backend)

---

## The problem

University project groups coordinate across WhatsApp, email and shared drives. Supervisors can't see who is doing what, and students lose track of tasks, meetings and decisions. Spaces gives each group one workspace: a dashboard with tasks and progress, scheduled sessions, notes and a group conversation, with separate **Student** and **Supervisor** roles.

## Features

- **Auth and onboarding:** sign up with name, institutional email and role (Student / Supervisor), 4-digit email OTP verification, login with persistent sessions (access + refresh tokens)
- **Groups:** create or join a group, search groups, group info page, and a per-group dashboard
- **Dashboard widgets:** active groups, tasks progress (donut chart), weekly contributions, today's agenda, upcoming sessions, group notes, calendar
- **Projects and tasks:** create projects, assign tasks to students, update task status
- **Schedule:** group sessions, including an ongoing-session view
- **Chat:** group conversations with message history, shared files view and an emoji picker
- **Profile and settings:** profile info, avatar crop and upload, notification and account settings
- **Responsive:** dedicated mobile sidebar and layouts

## Tech stack

| Area | Tools |
|---|---|
| Framework | React 18, TypeScript, Vite |
| Styling | Tailwind CSS, Headless UI |
| Data | TanStack Query, Axios |
| Forms | React Hook Form + Zod |
| Auth | react-auth-kit (token storage and refresh) |
| Routing | React Router (nested dashboard routes) |
| Quality | ESLint, Prettier, Husky pre-commit |

## Architecture

```mermaid
flowchart LR
  subgraph Browser["Spaces frontend (React + Vite)"]
    R[React Router<br/>nested /dashboard routes]
    Q[TanStack Query cache]
    A[react-auth-kit<br/>access + refresh token]
  end
  API["spaces-backend<br/>Express + Prisma + PostgreSQL"]
  R --> Q -->|REST + JWT| API
  A -->|/auth/refresh| API
```

Routes: `/welcome`, `/signup`, `/verify`, `/login`, then `/dashboard` with `projects`, `groups` (`create`, `:groupId`, `:groupId/info`), `tasks`, `schedule`, `chat` (`:conversationId`, `files`), `files`, `profile` and `settings`.

## Screenshots

| Welcome | Sign up | Log in |
|---|---|---|
| ![Welcome](docs/screenshots/welcome-desktop.jpg) | ![Sign up](docs/screenshots/signup-desktop.jpg) | ![Log in](docs/screenshots/login-desktop.jpg) |

| Mobile: welcome | Mobile: sign up | Mobile: log in |
|---|---|---|
| <img src="docs/screenshots/welcome-mobile.jpg" width="240"/> | <img src="docs/screenshots/signup-mobile.jpg" width="240"/> | <img src="docs/screenshots/login-mobile.jpg" width="240"/> |

<!-- TODO: add dashboard, group dashboard, tasks and chat screenshots (logged-in views). -->

## Run locally

```bash
git clone https://github.com/prosper20/spaces-frontend.git
cd spaces-frontend
yarn install
```

Create `.env`:

```env
VITE_API_URL=http://localhost:5000     # spaces-backend URL
VITE_APP_DOMAIN=http://localhost:3000
```

```bash
yarn dev        # start Vite dev server
yarn build      # type-check + production build
yarn lint       # ESLint (zero warnings allowed)
```

The dashboard needs a running [spaces-backend](https://github.com/prosper20/spaces-backend).

## Project structure

```
src/
├── api/            # auth API calls
├── components/     # layout, chat, settings, profile, modals, UI primitives
├── context/        # app, session and socket providers
├── pages/          # auth pages, dashboard pages and widgets
├── types/          # shared TS types and Zod schemas
└── utils/          # hooks, URL helpers, utilities
```

## Team

Built by a two-person team:

- **[Bobson Prosper Paebi](https://github.com/prosper20)**: the [backend API](https://github.com/prosper20/spaces-backend) (38 of 40 commits) and frontend features (36 of 90 frontend commits)
- **Jason Dagana**: frontend
