# Architecture

## Overview

This application is a PWA that communicates with backend services through an API Gateway.

```
┌─────────────────┐
│     PWA         │
│  (Next.js)      │
└────────┬────────┘
         │
┌────────▼────────┐
│  API Gateway    │  ← Port 8080
└────────┬────────┘
         │
    ┌────┴────┐
    ▼         ▼
Backend   Security API
```

## Layers

| Layer | Location | Purpose |
|-------|----------|--------|
| Pages | `app/`, `features/` | Routes & UI |
| Components | `components/` | Reusable UI |
| State | `lib/store.ts` | Zustand store |
| API | `lib/api.ts` | Backend calls |

## Key Patterns

- **Route/Feature separation** - Routes are thin, logic in `features/`
- **Centralized state** - All state in Zustand store
- **API abstraction** - All calls through `lib/api.ts`

---

← [[Project Structure]] | [[Pages and Features]] →
