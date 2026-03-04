# Architecture

This page describes the system architecture, component relationships, and data flow within the application.

## System Overview

this app is a client-side Progressive Web App that communicates with backend services through an API Gateway.

```
┌─────────────────────────────────────────────────────────────────┐
│                         User Device                             │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                    PWA                                    │  │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐       │  │
│  │  │  Home   │  │ Picking │  │ Reports │  │Settings │       │  │
│  │  │  Page   │  │  Page   │  │  Page   │  │  Page   │       │  │
│  │  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘       │  │
│  │       │            │            │            │            │  │
│  │       └────────────┴────────────┴────────────┘            │  │
│  │                         │                                 │  │
│  │              ┌──────────▼──────────┐                      │  │
│  │              │   Zustand Store     │                      │  │
│  │              │  (orders, reports)  │                      │  │
│  │              └──────────┬──────────┘                      │  │
│  │                         │                                 │  │
│  │              ┌──────────▼──────────┐                      │  │
│  │              │    API Client       │                      │  │
│  │              │    (lib/api.ts)     │                      │  │
│  │              └──────────┬──────────┘                      │  │
│  └─────────────────────────┼─────────────────────────────────┘  │
└─────────────────────────────┼───────────────────────────────────┘
                              │
                    ┌─────────▼─────────┐
                    │   API Gateway     │
                    │  (Port 8080)      │
                    └─────────┬─────────┘
                              │
         ┌────────────────────┼────────────────────┐
         │                    │                    │
┌────────▼────────┐  ┌────────▼────────┐  ┌───────▼────────┐
│    Backend      │  │  Security API   │  │  Pallet Piler  │
│  (Orders, etc)  │  │ (Auth/JWT)      │  │  (Algorithm)   │
└─────────────────┘  └─────────────────┘  └────────────────┘
```

## Application Layers

### 1. Presentation Layer (Pages)

Located in `app/` and `features/` directories.

```
┌─────────────────────────────────────────────┐
│              Presentation Layer             │
├─────────────────────────────────────────────┤
│  app/           │  features/                │
│  (Routes)       │  (Page Components)        │
│                 │                           │
│  page.tsx ────► │  home-page.tsx            │
│  login/ ──────► │  (inline)                 │
│  picking/ ────► │  picking-page.tsx         │
│  reports/ ────► │  reports-page.tsx         │
│  settings/ ───► │  settings-page.tsx        │
└─────────────────────────────────────────────┘
```

### 2. Component Layer

Located in `components/` directory.

```
┌─────────────────────────────────────────────┐
│              Component Layer                │
├─────────────────────────────────────────────┤
│  Core Components     │  UI Components       │
│  (Business Logic)    │  (Reusable UI)       │
│                      │                      │
│  viewer-pallet-3d    │  button              │
│  warehouse-navigator │  card                │
│  navigation-bar      │  dialog              │
│  installer-pwa       │  toast               │
└─────────────────────────────────────────────┘
```

### 3. State Layer

Managed by Zustand in `lib/store.ts`.

```
┌─────────────────────────────────────────────┐
│               State Layer                   │
├─────────────────────────────────────────────┤
│  ┌─────────────────────────────────────┐   │
│  │         Zustand Store               │   │
│  ├─────────────────────────────────────┤   │
│  │  State:                             │   │
│  │  - orders[]                         │   │
│  │  - activeOrderId                    │   │
│  │  - reports[]                        │   │
│  │  - isLoading                        │   │
│  │  - error                            │   │
│  ├─────────────────────────────────────┤   │
│  │  Actions:                           │   │
│  │  - loadOrders()                     │   │
│  │  - startOrder()                     │   │
│  │  - markTaskPicked()                 │   │
│  │  - completeOrder()                  │   │
│  │  - addReport()                      │   │
│  └─────────────────────────────────────┘   │
└─────────────────────────────────────────────┘
```

### 4. Service Layer

API communication in `lib/api.ts`.

```
┌─────────────────────────────────────────────┐
│              Service Layer                  │
├─────────────────────────────────────────────┤
│  API Client (lib/api.ts)                   │
│                                             │
│  ┌─────────────┐  ┌─────────────┐          │
│  │   Orders    │  │   Reports   │          │
│  │  fetchAll   │  │  fetchAll   │          │
│  │  fetchById  │  │  create     │          │
│  │  update     │  └─────────────┘          │
│  └─────────────┘                            │
│  ┌─────────────┐  ┌─────────────┐          │
│  │  Inventory  │  │  Navigation │          │
│  │  fetchBySku │  │  getMap     │          │
│  └─────────────┘  │  getPath    │          │
│                   └─────────────┘          │
│  ┌─────────────┐  ┌─────────────┐          │
│  │    Auth     │  │   Pallet    │          │
│  │ loginBadge  │  │ getInstr.   │          │
│  └─────────────┘  └─────────────┘          │
└─────────────────────────────────────────────┘
```

## Data Flow

### Order Picking Flow

```
User              App                  Store              API Gateway         Backend
 │                 │                     │                     │                 │
 │  Open App       │                     │                     │                 │
 │────────────────>│                     │                     │                 │
 │                 │  loadOrders()       │                     │                 │
 │                 │────────────────────>│                     │                 │
 │                 │                     │  GET /orders        │                 │
 │                 │                     │────────────────────>│                 │
 │                 │                     │                     │  Query DB       │
 │                 │                     │                     │────────────────>│
 │                 │                     │                     │<────────────────│
 │                 │                     │<────────────────────│                 │
 │                 │<────────────────────│                     │                 │
 │  Show Orders    │                     │                     │                 │
 │<────────────────│                     │                     │                 │
 │                 │                     │                     │                 │
 │  Start Order    │                     │                     │                 │
 │────────────────>│                     │                     │                 │
 │                 │  startOrder(id)     │                     │                 │
 │                 │────────────────────>│                     │                 │
 │                 │                     │  PUT /orders/:id    │                 │
 │                 │                     │────────────────────>│                 │
 │                 │                     │<────────────────────│                 │
 │                 │<────────────────────│                     │                 │
 │  Navigate to    │                     │                     │                 │
 │  Picking Page   │                     │                     │                 │
 │<────────────────│                     │                     │                 │
```

### Authentication Flow

```
User              Login Page           localStorage         API Gateway      Security API
 │                    │                     │                    │                │
 │  Enter Badge       │                     │                    │                │
 │───────────────────>│                     │                    │                │
 │                    │  POST /auth/login-badge                  │                │
 │                    │─────────────────────────────────────────>│                │
 │                    │                     │                    │  Validate      │
 │                    │                     │                    │───────────────>│
 │                    │                     │                    │  JWT Token     │
 │                    │                     │                    │<───────────────│
 │                    │<─────────────────────────────────────────│                │
 │                    │  Store Token        │                    │                │
 │                    │────────────────────>│                    │                │
 │  Redirect Home     │                     │                    │                │
 │<───────────────────│                     │                    │                │
```

## Component Communication

### Props Flow (Parent → Child)

```
HomePage
    │
    ├──► OrderCard (order, onStart, onContinue)
    │       │
    │       └──► Badge (status)
    │       └──► Button (onClick)
    │
    └──► BottomNav (activeTab)
```

### State Flow (Store → Components)

```
┌─────────────────────────────────────────────┐
│              Zustand Store                  │
│  orders, activeOrderId, isLoading, error   │
└──────────────────┬──────────────────────────┘
                   │
        useWarehouseStore() hook
                   │
     ┌─────────────┼─────────────┐
     │             │             │
     ▼             ▼             ▼
 HomePage    PickingPage    ReportsPage
```

## Key Design Decisions

### 1. Separation of Routes and Features

**Why:** Keeps routing clean and business logic reusable.

```
app/page.tsx          →  Simple import, no logic
features/home-page.tsx →  All business logic here
```

### 2. Centralized State Management

**Why:** Single source of truth, predictable updates, easy debugging.

```typescript
// All state access through hooks
const orders = useWarehouseStore((state) => state.orders)
const startOrder = useWarehouseStore((state) => state.startOrder)
```

### 3. API Client Abstraction

**Why:** Single point for API calls, consistent error handling, easy mocking.

```typescript
// All API calls go through lib/api.ts
import { fetchOrders, updateOrderStatus } from '@/lib/api'
```

### 4. Component Composition

**Why:** Reusable UI, consistent styling, easier testing.

```tsx
// Compose from base components
<Card>
  <CardHeader>
    <Badge variant="success">Completed</Badge>
  </CardHeader>
  <CardContent>
    <Button onClick={handleStart}>Start</Button>
  </CardContent>
</Card>
```

## Performance Considerations

| Technique | Implementation | Benefit |
|-----------|----------------|---------|
| **Dynamic Imports** | `dynamic(() => import(...))` | Reduce initial bundle |
| **Route Caching** | Path cache in `warehouse-routing.ts` | Avoid repeated API calls |
| **State Persistence** | Zustand persist middleware | Survive page refreshes |
| **Image Optimization** | Next.js Image component | Automatic optimization |
| **Code Splitting** | Next.js App Router | Per-route bundles |

## Security Considerations

| Aspect | Implementation |
|--------|----------------|
| **Authentication** | JWT tokens stored in localStorage |
| **API Calls** | All routed through API Gateway |
| **Token Refresh** | Refresh token for long sessions |
| **Route Protection** | Auth check on protected pages |

---

← [[Project Structure]] | [[Pages and Features]] →
