# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Airbnb Host Dashboard** — Internal management dashboard for a 4-person Airbnb host team managing 4 properties (A, B, C, D). Provides a unified view of:
- Booking calendar and status across all properties
- Task scheduling (cleaning, supplies, pest control) per property
- Team member access control and iCal synchronization

**Current State**: Single `index.html` file project. Migration to React + Vite is planned (see IMPROVEMENT_PLAN.md).

## Tech Stack

- **Frontend** (planned): React + Vite (currently plain HTML/JS/CSS)
- **Backend**: Firebase (Auth, Firestore, Hosting)
- **Deployment**: `firebase deploy` to Firebase Hosting
- **Authentication**: Google OAuth via Firebase
- **Environment**: Vite-style `.env` variables (VITE_ prefix required)

## Firebase Configuration

- **Project ID**: `airbnb-host-dashboard`
- **Service File**: `.firebaserc`, `firebase.json`
- **Config Source**: Environment variables in `.env` (never hardcode in source)
  - `VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_AUTH_DOMAIN`, etc.
  - `VITE_ADMIN_EMAIL` (manager account for admin-only features)

## Firestore Data Structure

```
bookings/{bookingId}
  - id: string
  - guest: string
  - prop: 'A' | 'B' | 'C' | 'D'
  - checkin: YYYY-MM-DD
  - checkout: YYYY-MM-DD
  - pickup: boolean
  - dropoff: boolean
  - isNew: boolean
  - tasks:
    - clean: { date: string, note: string }
    - supply: { date: string, note: string }
    - pest: { date: string, note: string }

settings/allowedEmails
  - emails: string[] (team members who can access the dashboard)

settings/ical
  - A, B, C, D: iCal calendar URLs for each property
```

## Security

- **Admin**: Email in `VITE_ADMIN_EMAIL` (can manage team members, Firestore rules)
- **Team Members**: Managed via `settings/allowedEmails` (no code deploy needed)
- **Firestore Rules**: Currently open; Phase 2 of IMPROVEMENT_PLAN covers securing these

## Development Notes

### Before Starting Work
1. **IMPROVEMENT_PLAN.md** — The current state of the React + Vite migration plan. Phase 1 (project structure) is the foundation for all other work.
2. **CLAUDE_CODE_SETUP.md** — Contains initial environment setup steps and CLAUDE.md guidance.
3. **Key Constraint**: If converting to React + Vite, preserve the existing Firestore schema—no migrations needed.

### Common Commands (Will Apply After React + Vite Setup)
```bash
# Development
npm run dev          # Start Vite dev server (localhost:5173)
npm run build        # Build for production
npm run preview      # Preview production build locally

# Deployment
firebase deploy      # Deploy to Firebase Hosting (requires .env configured)

# Firebase CLI (setup)
firebase init        # Initialize Firebase project (already done)
firebase login       # Authenticate with Firebase
```

### Component Architecture (Post-Vite)
```
src/
├── main.jsx
├── App.jsx
├── firebase.js         # Firebase initialization (use env variables)
├── components/
│   ├── Calendar.jsx
│   ├── BookingCard.jsx
│   ├── DetailPanel.jsx
│   ├── AlertBanner.jsx
│   └── modals/
│       ├── EditTaskModal.jsx
│       ├── IcalModal.jsx
│       └── AdminModal.jsx
├── hooks/
│   ├── useAuth.js      # Login state + team member validation
│   └── useBookings.js  # Real-time Firestore subscription
└── pages/
    ├── LoginPage.jsx
    └── DashboardPage.jsx
```

### Important File Locations

- **index.html** — Current single-file implementation; reference during conversion
- **.env** — Firebase config + admin email (DO NOT commit; in .gitignore)
- **env** — Environment template with placeholder values
- **.firebaserc** — Firebase project mapping (safe to commit)
- **firebase.json** — Hosting config (safe to commit)

## Key Decisions & Patterns

1. **Styling** — Not yet decided (CSS Modules vs. Tailwind); maintain consistency once chosen
2. **Language** — Korean for UI text, English for code/comments
3. **Component Style** — Functional components + React hooks
4. **Auth Flow**:
   - User logs in with Google
   - Check if email == `VITE_ADMIN_EMAIL` (admin)
   - If not admin, validate against `settings/allowedEmails`
   - Reject if not in either list
5. **iCal Sync** — Currently manual button; auto-sync via Cloud Functions is Phase 3

## Workflow for Future Sessions

1. **Migrating to React + Vite**: Start by reading IMPROVEMENT_PLAN.md Phase 1. Project structure is the foundation.
2. **Adding Features**: Preserve Firestore schema; add UI components in `src/components/`.
3. **Security Work**: Phase 2 of IMPROVEMENT_PLAN covers Firestore rules, env variable separation, and admin UI.
4. **Deployments**: Always run `firebase deploy` (make sure .env is configured locally).

---

**Related Documentation**:
- `IMPROVEMENT_PLAN.md` — Detailed roadmap (Phases 1–3)
- `CLAUDE_CODE_SETUP.md` — Initial setup reference
- `.env` file — Keep locally; never commit
