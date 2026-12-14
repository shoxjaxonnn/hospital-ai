# Hospital AI

Monorepo containing four front-end applications for an AI-assisted hospital management platform: a patient-facing app, a doctors' workspace, a hospital admin dashboard, and a superadmin console.

Each app is a standalone React 19 + TypeScript + Vite project. All of them live in this repository, one folder per app.

## Live Demos

| App | URL | Credentials |
| --- | --- | --- |
| Patients | https://patients.hospital-ai.uz/login | Code: `1234` |
| Doctors | https://doctors.hospital-ai.uz/login | `demo@hospital.ai` / `demo123` |
| Hospital Dashboard (Clinic) | https://clinic.hospital-ai.uz/login | Press **Login** (no credentials required) |
| Superadmin | https://superadmin.hospital-ai.uz/login | `super@hospital.ai` / `super123` |

## Cloning

```bash
git clone https://github.com/shoxjaxonnn/hospital-ai.git
```

## Applications

| App | Folder | Dev Port |
| --- | --- | --- |
| Patients | `hospital-ai-patients` | 3002 |
| Doctors | `hospital-ai-doctors` | 3001 |
| Hospital Dashboard | `hospital-dashboard` | default (5173) |
| Superadmin | `hospital-ai-superadmin` | 3003 |

### Patients (`hospital-ai-patients`)
Patient-facing PWA / Telegram Mini App. Includes appointment flow, AI chat (markdown + GFM), i18n, and Telegram SDK integration.
Key deps: `@telegram-apps/sdk`, `react-markdown`, `remark-gfm`, `i18next`, `@tanstack/react-query`, `zustand`.

### Doctors (`hospital-ai-doctors`)
Doctor workspace for managing patients, appointments, and AI-assisted notes. Multi-language UI.
Key deps: `react-router-dom`, `@tanstack/react-query`, `i18next`, `zustand`, `axios`.

### Hospital Dashboard (`hospital-dashboard`)
Per-hospital admin dashboard. Analytics, charts, staff/patient management. Uses Tailwind 3 + shadcn-style primitives.
Key deps: `recharts`, `class-variance-authority`, `tailwind-merge`, `sonner`, `clsx`.

### Superadmin (`hospital-ai-superadmin`)
Top-level admin console for managing hospitals, plans, and global settings. Uses the React Compiler (Babel plugin).
Key deps: `babel-plugin-react-compiler`, `@tanstack/react-query`, `zustand`, `axios`.

## Tech Stack (shared)

- React 19 + TypeScript
- Vite 8
- Tailwind CSS (v4 for the three AI apps, v3 for `hospital-dashboard`)
- TanStack Query for server state
- Zustand for client state
- Axios for HTTP
- React Router v7
- ESLint + typescript-eslint

## Getting Started

Requirements: Node.js 20+ and npm.

Run any app standalone:

```bash
cd hospital-ai-patients   # or any other app folder
npm install
npm run dev
```

Common scripts (all apps):

| Script | Purpose |
| --- | --- |
| `npm run dev` | Start Vite dev server |
| `npm run build` | Type-check + production build |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | Run ESLint |

Default dev ports: patients `3002`, doctors `3001`, superadmin `3003`, dashboard `5173`. Adjust in each app's `vite.config.ts` / `package.json` if a port is taken.

## Repository Layout

```
hospital-ai/
├── hospital-ai-patients/
├── hospital-ai-doctors/
├── hospital-ai-superadmin/
├── hospital-dashboard/
└── README.md
```

Each app has its own `README.md` and `frontend-*.md` design notes inside its folder.

## Deployment

All four apps ship a `vercel.json` and are deployed independently on Vercel.
