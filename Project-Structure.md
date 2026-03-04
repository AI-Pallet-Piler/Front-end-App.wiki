# Project Structure

This page explains the directory layout and file organization of the WarePick application.

## Directory Overview

```
Front-end-App/
├── app/                    # Next.js App Router (routes)
├── features/               # Page-level business logic
├── components/             # Reusable UI components
├── lib/                    # Utilities & services
├── public/                 # Static assets
├── Dockerfile              # Docker configuration
├── next.config.mjs         # Next.js configuration
├── tailwind.config.ts      # Tailwind CSS configuration
├── tsconfig.json           # TypeScript configuration
├── components.json         # shadcn/ui configuration
└── package.json            # Dependencies & scripts
```

## Detailed Structure

### `app/` - Routes (Next.js App Router)

The `app/` directory uses Next.js 16's file-based routing system. Each folder represents a URL path.

```
app/
├── layout.tsx              # Root layout with PWA metadata
├── page.tsx                # Home page → "/"
├── globals.css             # Global styles & Tailwind imports
├── login/
│   └── page.tsx            # Login page → "/login"
├── picking/
│   ├── page.tsx            # No active order → "/picking"
│   └── [orderId]/
│       └── page.tsx        # Order picking → "/picking/:orderId"
├── reports/
│   └── page.tsx            # Reports page → "/reports"
└── settings/
    └── page.tsx            # Settings page → "/settings"
```

| File | Route | Description |
|------|-------|-------------|
| `app/page.tsx` | `/` | Home dashboard |
| `app/login/page.tsx` | `/login` | Badge authentication |
| `app/picking/page.tsx` | `/picking` | No active order state |
| `app/picking/[orderId]/page.tsx` | `/picking/:id` | Active picking workflow |
| `app/reports/page.tsx` | `/reports` | Issue reports list |
| `app/settings/page.tsx` | `/settings` | User preferences |

> **Note:** Route pages are thin wrappers that import business logic from the `features/` directory.

### `features/` - Page Business Logic

Contains the actual implementation for each page. This separation keeps routing clean and logic reusable.

```
features/
├── home-page.tsx           # Order dashboard with stats
├── picking-page.tsx        # Picking workflow with 3D viewer
├── reports-page.tsx        # Issue reports management
└── settings-page.tsx       # User profile & preferences
```

| File | Description |
|------|-------------|
| `home-page.tsx` | Order list, stats, start/continue actions |
| `picking-page.tsx` | 3D viewer, navigation, swipe confirm |
| `reports-page.tsx` | Report list, create dialog |
| `settings-page.tsx` | Profile, preferences, logout |

### `components/` - Reusable Components

Split into core application components and base UI components.

```
components/
├── bottom-nav.tsx                  # Legacy bottom navigation
├── navigation-bottom-bar.tsx       # Main bottom navigation bar
├── viewer-pallet-3d.tsx            # Three.js pallet visualizer
├── warehouse-route-navigator.tsx   # SVG warehouse map navigation
├── mock-warehouse-floorplan.tsx    # Warehouse floor plan SVG
├── installer-pwa.tsx               # PWA install prompt
├── provider-theme.tsx              # Theme context provider
└── ui/                             # shadcn/ui base components
    ├── alert.tsx
    ├── badge.tsx
    ├── button.tsx
    ├── card.tsx
    ├── dialog.tsx
    ├── input.tsx
    ├── label.tsx
    ├── separator.tsx
    ├── sheet.tsx
    ├── skeleton.tsx
    ├── swipe-to-confirm.tsx
    ├── switch.tsx
    ├── toast.tsx
    ├── toaster.tsx
    ├── toggle.tsx
    ├── toggle-group.tsx
    └── tooltip.tsx
```

#### Core Components

| Component | Purpose |
|-----------|---------|
| `viewer-pallet-3d.tsx` | Three.js 3D pallet visualization |
| `warehouse-route-navigator.tsx` | SVG map with route drawing |
| `navigation-bottom-bar.tsx` | Mobile bottom tab bar |
| `installer-pwa.tsx` | PWA installation prompt |
| `provider-theme.tsx` | Dark/light theme context |

#### UI Components (shadcn/ui)

Base components from [shadcn/ui](https://ui.shadcn.com/) built on Radix UI primitives.

| Component | Purpose |
|-----------|---------|
| `button.tsx` | Button variants (primary, secondary, etc.) |
| `card.tsx` | Card containers with header/content |
| `dialog.tsx` | Modal dialogs |
| `toast.tsx` | Toast notifications |
| `swipe-to-confirm.tsx` | Custom swipe gesture component |

### `lib/` - Utilities & Services

Core application logic, API communication, and helper functions.

```
lib/
├── api.ts                  # Backend API client (423 lines)
├── store.ts                # Zustand state store (346 lines)
├── warehouse-nav.ts        # Warehouse coordinate transforms
├── warehouse-routing.ts    # Path routing with caching
├── utils.ts                # Helper functions (cn, etc.)
├── use-mobile.ts           # Mobile detection hook
├── use-toast.ts            # Toast notification hook
└── register-sw.ts          # Service worker registration
```

| File | Purpose |
|------|---------|
| `api.ts` | All API calls, types, error handling |
| `store.ts` | Zustand store, actions, persistence |
| `warehouse-nav.ts` | SVG coordinate transforms |
| `warehouse-routing.ts` | Dijkstra path caching |
| `utils.ts` | `cn()` classname helper |
| `use-mobile.ts` | Mobile breakpoint detection |
| `use-toast.ts` | Toast hook wrapper |

### `public/` - Static Assets

Files served directly at the root URL.

```
public/
├── manifest.json           # PWA manifest
├── mock-pallet-data.json   # Demo pallet data for testing
├── sw.js                   # Service worker
├── icon-192.png            # PWA icon (192x192)
├── icon-512.png            # PWA icon (512x512)
└── apple-icon.png          # iOS home screen icon
```

## Configuration Files

| File | Purpose |
|------|---------|
| `next.config.mjs` | Next.js configuration (redirects, images, etc.) |
| `tailwind.config.ts` | Tailwind CSS theme, colors, plugins |
| `tsconfig.json` | TypeScript compiler options, path aliases |
| `components.json` | shadcn/ui component configuration |
| `postcss.config.mjs` | PostCSS plugins for Tailwind |
| `package.json` | Dependencies, scripts, metadata |
| `Dockerfile` | Docker image configuration |

## Naming Conventions

| Type | Convention | Example |
|------|------------|---------|
| **Pages** | `kebab-case` | `home-page.tsx` |
| **Components** | `kebab-case` with prefix | `viewer-pallet-3d.tsx` |
| **UI Components** | `kebab-case` | `button.tsx` |
| **Utilities** | `kebab-case` | `warehouse-routing.ts` |
| **Hooks** | `use-` prefix | `use-toast.ts` |
| **Types** | `PascalCase` | `interface Order {}` |

### Component Prefixes

| Prefix | Meaning |
|--------|---------|
| `viewer-` | Visualization components |
| `navigation-` | Navigation-related |
| `provider-` | Context providers |
| `installer-` | Installation/setup |

## Import Aliases

The project uses TypeScript path aliases for clean imports:

```typescript
// Instead of relative paths
import { Button } from '../../../components/ui/button'

// Use aliases
import { Button } from '@/components/ui/button'
```

| Alias | Path |
|-------|------|
| `@/` | Project root |
| `@/components` | `./components` |
| `@/lib` | `./lib` |
| `@/features` | `./features` |

---

← [[Getting Started]] | [[Architecture]] →
