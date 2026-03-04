# Pages and Features

This page documents each page in the WarePick application, including functionality, components used, and user interactions.

## Page Overview

| Page | Route | File | Purpose |
|------|-------|------|---------|
| Login | `/login` | `app/login/page.tsx` | Badge authentication |
| Home | `/` | `features/home-page.tsx` | Order dashboard |
| Picking | `/picking/:orderId` | `features/picking-page.tsx` | Order fulfillment |
| Reports | `/reports` | `features/reports-page.tsx` | Issue management |
| Settings | `/settings` | `features/settings-page.tsx` | User preferences |

---

## 1. Login Page

**Route:** `/login`  
**File:** `app/login/page.tsx`

### Purpose

Authenticates warehouse workers using their badge number.

### Features

- Badge number input with validation
- Error message display
- Auto-login support via URL parameters
- Loading state during authentication

### Auto-Login

Supports deep-linking from external systems:

```
/login?badge=4782&auto=true
```

### Authentication Flow

1. User enters badge number
2. App sends `POST /auth/login-badge`
3. Security API validates badge
4. JWT tokens returned and stored
5. Redirect to Home page

---

## 2. Home Page (Order Dashboard)

**Route:** `/`  
**File:** `features/home-page.tsx`

### Purpose

Displays all picking orders with status, priority, and actions.

### Features

- Order list grouped by status
- Statistics (active, pending, completed today)
- Start/Continue order actions
- Pull-to-refresh
- Error handling with retry



### Order Card Information

| Field | Description |
|-------|-------------|
| Order Number | Unique identifier |
| Customer | Customer name |
| Progress | Picked items / total items |
| Pallets | Estimated pallet count |
| Priority | High/Medium/Low indicator |
| Status | Pending, In Progress, Completed |

### Order Grouping

| Section | Filter | Sort |
|---------|--------|------|
| In Progress | `status === 'in-progress'` | None |
| Ready to Pick | `status === 'pending'` | Priority (desc) |
| Completed Today | `status === 'completed'` + today | Time (desc) |

---

## 3. Picking Page

**Route:** `/picking/:orderId`  
**File:** `features/picking-page.tsx`

### Purpose

Guides the picker through order fulfillment with 3D visualization and navigation.

### Features

- Current task display
- 3D pallet visualization
- Warehouse navigation map
- Swipe-to-confirm picks
- Issue reporting
- Order completion



### Task Workflow

```
Load Order → Show First Task → Navigate to Location → Pick Item → Swipe Confirm → Next Task → ... → Complete Order
```

### 3D Pallet Viewer

Shows the current pallet state with:
- All items in their calculated positions
- Current item highlighted (flashing)
- Picked items shown in gray
- Interactive camera controls

### Warehouse Navigator

Shows the warehouse floor plan with:
- Current location marker
- Route to next pick location
- Location markers for all stops

### Swipe-to-Confirm

- Touch-friendly gesture
- Visual progress indicator
- Haptic feedback on completion
- Marks task as picked

---

## 4. Reports Page

**Route:** `/reports`  
**File:** `features/reports-page.tsx`

### Purpose

View and create issue reports for warehouse problems.

### Features

- Report list with filtering
- Create new reports
- Report type categorization
- Chronological sorting



### Report Types

| Type | Badge Color | Description |
|------|-------------|-------------|
| Missing | Default | Item not found |
| Damaged | Destructive | Item damaged |
| Blocked | Secondary | Location blocked |
| Other | Secondary | Other issues |

### Create Report Dialog


---

## 5. Settings Page

**Route:** `/settings`  
**File:** `features/settings-page.tsx`

### Purpose

Display user profile, performance stats, and app preferences.

### Features

- User profile display
- Today's performance statistics
- Notification toggle
- Sign out


### Profile Information

| Field | Source |
|-------|--------|
| Name | User database |
| Badge | localStorage (pickerId) |
| Warehouse | User assignment |
| Zone | User assignment |

### Performance Stats

| Stat | Calculation |
|------|-------------|
| Orders | Completed orders today |
| Efficiency | Avg time vs expected |

---

← [[Architecture]] | [[Components]] →
