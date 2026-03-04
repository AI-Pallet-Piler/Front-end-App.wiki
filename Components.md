# Components

This page documents the reusable components in the WarePick application.

## Component Categories

| Category | Location | Purpose |
|----------|----------|---------|
| Core Components | `components/*.tsx` | Application-specific components |
| UI Components | `components/ui/*.tsx` | Base UI components (shadcn/ui) |

---

## Core Components

### `viewer-pallet-3d.tsx`

3D visualization of pallet stacking using React Three Fiber.

#### Purpose

Displays items on a pallet in 3D, showing the picker where to place each item according to the AI-calculated optimal positions.

#### Props

```typescript
interface PalletViewerProps {
  palletData: PalletData | null
  highlightedItemId?: string
  highlightedProductName?: string
  pickedProductNames?: string[]
}

interface PalletData {
  pallet_id: number
  items: PalletItem[]
}

interface PalletItem {
  id: string
  name: string
  x: number      // X position (cm)
  y: number      // Y position (cm)
  z: number      // Z position (cm)
  w: number      // Width (cm)
  h: number      // Height (cm)
  d: number      // Depth (cm)
  weight: number
  tipped: boolean
}
```

#### Features

| Feature | Description |
|---------|-------------|
| Box Rendering | Renders each item as a colored 3D box |
| Color Coding | Each product type has a consistent color |
| Highlighting | Current item flashes yellow |
| Picked Items | Already-picked items shown grayed out |
| Camera Controls | Orbit, zoom, pan with mouse/touch |
| Pallet Base | Shows wooden pallet base with grid |

#### Usage

```tsx
import PalletViewer from '@/components/viewer-pallet-3d'

<PalletViewer
  palletData={palletData}
  highlightedProductName={currentTask.productName}
  pickedProductNames={pickedTasks.map(t => t.productName)}
/>
```

---

### `warehouse-route-navigator.tsx`

SVG-based warehouse floor plan with route visualization.

#### Purpose

Shows the warehouse layout and guides the picker to the next location with an optimized path.

#### Props

```typescript
interface WarehouseRouteNavigatorProps {
  title?: string
  currentLocation: string
  stops: WarehouseStop[]
  activeStopId?: string | null
  className?: string
}

interface WarehouseStop {
  id: string
  kind: 'pick' | 'place'
  location: string
  label: string
  meta?: string
}
```

#### Features

| Feature | Description |
|---------|-------------|
| Floor Plan | SVG warehouse layout |
| Location Points | Markers for each location |
| Route Drawing | Polyline path between stops |
| Current Location | Highlighted current position |
| Path Caching | Caches API routes for performance |

#### Usage

```tsx
import { WarehouseRouteNavigator } from '@/components/warehouse-route-navigator'

<WarehouseRouteNavigator
  currentLocation="A-01-01"
  stops={navigationStops}
  activeStopId={currentTask.id}
/>
```

---

### `navigation-bottom-bar.tsx`

Mobile-style bottom navigation bar.

#### Purpose

Provides primary navigation between app sections on mobile devices.

#### Tabs

| Tab | Icon | Route | Description |
|-----|------|-------|-------------|
| Home | 🏠 | `/` | Order dashboard |
| Active Order | 📦 | `/picking/:id` | Current picking task |
| Reports | 📋 | `/reports` | Issue reports |
| Settings | ⚙️ | `/settings` | User preferences |

#### Features

| Feature | Description |
|---------|-------------|
| Active Indicator | Highlights current tab |
| Smart Navigation | "Active Order" goes to current order or shows message |
| Touch Friendly | Large tap targets (80px min) |
| Fixed Position | Always visible at bottom |

#### Usage

```tsx
import { BottomNav } from '@/components/navigation-bottom-bar'

<BottomNav />
```

---

### `installer-pwa.tsx`

PWA installation prompt component.

#### Purpose

Detects when the app can be installed and shows an install prompt.

#### Features

| Feature | Description |
|---------|-------------|
| Install Detection | Listens for `beforeinstallprompt` event |
| Install Prompt | Shows native install dialog |
| Dismissible | User can dismiss the prompt |

---

### `provider-theme.tsx`

Theme context provider for dark/light mode.

#### Purpose

Wraps the application to provide theme context and automatic theme detection.

#### Features

| Feature | Description |
|---------|-------------|
| System Detection | Uses `prefers-color-scheme` |
| Manual Toggle | Supports manual theme switching |
| Persistence | Remembers user preference |

---

## UI Components (shadcn/ui)

Base components from [shadcn/ui](https://ui.shadcn.com/) built on Radix UI primitives.

### `button.tsx`

Button component with multiple variants.

#### Variants

| Variant | Usage |
|---------|-------|
| `default` | Primary actions |
| `secondary` | Secondary actions |
| `destructive` | Dangerous actions |
| `outline` | Bordered buttons |
| `ghost` | Minimal styling |
| `link` | Link-style button |

#### Sizes

| Size | Class |
|------|-------|
| `sm` | Small |
| `default` | Normal |
| `lg` | Large |
| `icon` | Icon-only |

#### Usage

```tsx
import { Button } from '@/components/ui/button'

<Button variant="default" size="lg">
  Start Order
</Button>

<Button variant="destructive">
  Report Issue
</Button>
```

---

### `card.tsx`

Card container with header and content sections.

#### Components

| Component | Purpose |
|-----------|---------|
| `Card` | Container |
| `CardHeader` | Top section |
| `CardTitle` | Title text |
| `CardDescription` | Subtitle text |
| `CardContent` | Main content |
| `CardFooter` | Bottom section |

#### Usage

```tsx
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card'

<Card>
  <CardHeader>
    <CardTitle>Order #12345</CardTitle>
  </CardHeader>
  <CardContent>
    <p>Order details here</p>
  </CardContent>
</Card>
```

---

### `dialog.tsx`

Modal dialog component.

#### Components

| Component | Purpose |
|-----------|---------|
| `Dialog` | Root component |
| `DialogTrigger` | Opens the dialog |
| `DialogContent` | Dialog container |
| `DialogHeader` | Title area |
| `DialogTitle` | Title text |
| `DialogDescription` | Description text |
| `DialogFooter` | Action buttons |

#### Usage

```tsx
import {
  Dialog,
  DialogContent,
  DialogHeader,
  DialogTitle,
  DialogFooter,
} from '@/components/ui/dialog'

<Dialog open={isOpen} onOpenChange={setIsOpen}>
  <DialogContent>
    <DialogHeader>
      <DialogTitle>Report Issue</DialogTitle>
    </DialogHeader>
    {/* Content */}
    <DialogFooter>
      <Button onClick={handleSubmit}>Submit</Button>
    </DialogFooter>
  </DialogContent>
</Dialog>
```

---

### `badge.tsx`

Status badge component.

#### Variants

| Variant | Color | Usage |
|---------|-------|-------|
| `default` | Primary | Default state |
| `secondary` | Gray | Secondary info |
| `destructive` | Red | Errors, warnings |
| `outline` | Bordered | Subtle badges |

#### Usage

```tsx
import { Badge } from '@/components/ui/badge'

<Badge variant="default">In Progress</Badge>
<Badge variant="destructive">Missing</Badge>
```

---

### `swipe-to-confirm.tsx`

Custom swipe gesture component for confirming actions.

#### Purpose

Touch-friendly confirmation mechanism that requires the user to swipe to confirm an action.

#### Props

```typescript
interface SwipeToConfirmProps {
  onConfirm: () => void
  label?: string
  confirmLabel?: string
  disabled?: boolean
  className?: string
}
```

#### Features

| Feature | Description |
|---------|-------------|
| Swipe Gesture | Drag thumb to confirm |
| Visual Feedback | Progress indicator |
| Haptic Feedback | Vibration on complete |
| Threshold | Configurable swipe distance |

#### Usage

```tsx
import { SwipeToConfirm } from '@/components/ui/swipe-to-confirm'

<SwipeToConfirm
  onConfirm={handleConfirmTask}
  label="Swipe to confirm pick"
/>
```

---

### Other UI Components

| Component | Purpose |
|-----------|---------|
| `alert.tsx` | Alert messages |
| `input.tsx` | Text input fields |
| `label.tsx` | Form labels |
| `separator.tsx` | Visual dividers |
| `sheet.tsx` | Slide-out panels |
| `skeleton.tsx` | Loading placeholders |
| `switch.tsx` | Toggle switches |
| `toast.tsx` | Toast notifications |
| `toaster.tsx` | Toast container |
| `toggle.tsx` | Toggle buttons |
| `toggle-group.tsx` | Grouped toggles |
| `tooltip.tsx` | Hover tooltips |

---

## Adding New Components

### From shadcn/ui

```bash
npx shadcn-ui@latest add [component-name]
```

### Custom Components

1. Create file in `components/` with descriptive name
2. Use prefix: `viewer-`, `navigation-`, `provider-`, etc.
3. Export as default or named export
4. Add TypeScript props interface
5. Document with JSDoc comments

---

← [[Pages and Features]] | [[State Management]] →
