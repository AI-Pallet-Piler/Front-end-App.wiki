# API Integration

All API calls go through `lib/api.ts`.

**Base URL:** `NEXT_PUBLIC_API_URL` (default: `http://localhost:8080/api/v1`)

## Endpoints

| Endpoint | Method | Function |
|----------|--------|----------|
| `/orders` | GET | `fetchOrders()` |
| `/orders/:id` | GET | `fetchOrderById()` |
| `/orders/:id/status` | PUT | `updateOrderStatus()` |
| `/inventory/sku/:sku` | GET | `fetchInventoryBySku()` |
| `/reports` | GET/POST | `fetchReports()`, `createReport()` |
| `/pallet-instructions/:orderId` | GET | `fetchPalletInstructions()` |
| `/navigation/path/code/:from/:to` | GET | `fetchNavigationPath()` |
| `/auth/login-badge` | POST | Login page |

---

### Inventory

#### Get Inventory by SKU

```typescript
GET /inventory/sku/:sku
```

**Function:** `fetchInventoryBySku(sku: string): Promise<ApiInventory[]>`

**Response:**
```json
[
  {
    "inventory_id": 1,
    "product_id": 101,
    "location_id": 5,
    "quantity": 50,
    "sku": "WGT-001",
    "product_name": "Widget Pro",
    "product_description": "Professional widget",
    "location_code": "A-03-02"
  }
]
```

---

### Reports

#### Fetch All Reports

```typescript
GET /reports
```

**Function:** `fetchReports(): Promise<ApiReport[]>`

**Response:**
```json
[
  {
    "report_id": 1,
    "order_id": 123,
    "order_number": "ORD-2024-001",
    "task_id": 456,
    "task_location": "A-03-02",
    "task_sku": "WGT-001",
    "issue_type": "missing",
    "message": "Item not found at location",
    "created_at": "2024-01-15T14:30:00Z"
  }
]
```

#### Create Report

```typescript
POST /reports
```

**Function:** `createReport(report: ApiReportCreate): Promise<ApiReport>`

**Body:**
```json
{
  "order_id": 123,
  "order_number": "ORD-2024-001",
  "task_id": 456,
  "task_location": "A-03-02",
  "task_sku": "WGT-001",
  "issue_type": "missing",
  "message": "Item not found at location"
}
```

---

### Pallet Instructions

#### Get Pallet Instructions

```typescript
GET /pallet-instructions/:orderId
```

**Function:** `fetchPalletInstructions(orderId: number): Promise<PalletData[]>`

**Response:**
```json
[
  {
    "pallet_id": 1,
    "items": [
      {
        "id": "item-1",
        "name": "Widget Pro",
        "x": 0,
        "y": 0,
        "z": 0,
        "w": 40,
        "h": 30,
        "d": 25,
        "weight": 5.5,
        "tipped": false
      }
    ]
  }
]
```

---

### Navigation

#### Get Warehouse Map

```typescript
GET /navigation/warehouse-map
```

**Function:** `fetchWarehouseMap(): Promise<WarehouseMapData>`

**Response:**
```json
{
  "width": 100,
  "height": 80,
  "aisles": [...],
  "zones": [...]
}
```

#### Get Navigation Locations

```typescript
GET /navigation/locations
```

**Function:** `fetchNavigationLocations(): Promise<{ locations: WarehouseLocation[] }>`

**Response:**
```json
{
  "locations": [
    {
      "code": "A-01-01",
      "x": 10.5,
      "y": 20.3,
      "zone": "A"
    }
  ]
}
```

#### Get Navigation Path

```typescript
GET /navigation/path/code/:from/:to
```

**Function:** `fetchNavigationPath(fromCode: string, toCode: string): Promise<NavigationPath>`

**Response:**
```json
{
  "from": "A-01-01",
  "to": "A-03-02",
  "distance": 15.5,
  "geometry": {
    "type": "LineString",
    "coordinates": [[10.5, 20.3], [12.0, 22.0], [15.0, 25.5]]
  }
}
```

---

### Authentication

#### Login with Badge

```typescript
POST /auth/login-badge
```

**Function:** Called directly in login page

**Body:**
```json
{
  "badge_number": "4782"
}
```

**Response:**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIs...",
  "refresh_token": "eyJhbGciOiJIUzI1NiIs...",
  "token_type": "bearer"
}
```

---

## API Types

### Order Types

```typescript
interface ApiOrder {
  order_id: number
  order_number: string
  customer_name: string
  status: string
  priority: number
  created_at: string
  completed_at: string | null
  promised_ship_date: string
  order_lines: ApiOrderLine[]
}

interface ApiOrderLine {
  order_line_id: number
  order_id: number
  product_id: number
  quantity_ordered: number
  quantity_picked: number
  product_name: string
  product_sku: string
}
```

### Inventory Types

```typescript
interface ApiInventory {
  inventory_id: number
  product_id: number
  location_id: number
  quantity: number
  sku: string
  product_name: string
  product_description: string | null
  location_code: string
}
```

### Report Types

```typescript
type ApiIssueType = 'damage' | 'missing' | 'blocked' | 'other'

interface ApiReport {
  report_id: number
  order_id: number
  order_number?: string | null
  task_id?: number | null
  task_location?: string | null
  task_sku?: string | null
  issue_type: ApiIssueType
  message: string
  created_at: string
}

interface ApiReportCreate {
  order_id: number
  order_number?: string
  task_id?: number
  task_location?: string
  task_sku?: string
  issue_type: ApiIssueType
  message: string
}
```

### Pallet Types

```typescript
interface PalletData {
  pallet_id: number
  items: PalletItem[]
}

interface PalletItem {
  id: string
  name: string
  x: number
  y: number
  z: number
  w: number
  h: number
  d: number
  weight: number
  tipped: boolean
}
```

### Navigation Types

```typescript
interface WarehouseMapData {
  width: number
  height: number
  aisles: any[]
  zones: any[]
}

interface WarehouseLocation {
  code: string
  x: number
  y: number
  zone: string
}

interface NavigationPath {
  from: string
  to: string
  distance: number
  geometry: {
    type: string
    coordinates: [number, number][]
  }
}
```

## Usage Examples

### Fetching Orders

```typescript
import { fetchOrders } from '@/lib/api'

async function loadOrders() {
  try {
    const orders = await fetchOrders()
    console.log('Loaded', orders.length, 'orders')
  } catch (error) {
    console.error('Failed to fetch orders:', error)
  }
}
```

### Creating a Report

```typescript
import { createReport } from '@/lib/api'

async function submitReport() {
  const report = await createReport({
    order_id: 123,
    issue_type: 'missing',
    message: 'Item not found at location'
  })
  console.log('Created report:', report.report_id)
}
```

### Fetching Pallet Instructions

```typescript
import { fetchPalletInstructions } from '@/lib/api'

async function loadPalletData(orderId: number) {
  const pallets = await fetchPalletInstructions(orderId)
  if (pallets.length > 0) {
    setPalletData(pallets[0])
  }
}
```

---

← [[State Management]] | [[Authentication]] →
