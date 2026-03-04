# State Management

Using [Zustand](https://github.com/pmndrs/zustand) for global state.

**File:** `lib/store.ts`

## State

| Property | Type | Description |
|----------|------|-------------|
| `orders` | `Order[]` | All orders |
| `activeOrderId` | `string | null` | Current order |
| `reports` | `IssueReport[]` | Issue reports |
| `isLoading` | `boolean` | Loading state |

## Actions

| Action | Description |
|--------|-------------|
| `loadOrders()` | Fetch orders from API |
| `startOrder(id)` | Start picking an order |
| `markTaskPicked(orderId, taskId)` | Mark task complete |
| `completeOrder(id)` | Finish an order |
| `loadReports()` | Fetch reports |
| `addReport(report)` | Create new report |

## Usage

```typescript
import { useWarehouseStore } from '@/lib/store'

const orders = useWarehouseStore(state => state.orders)
const loadOrders = useWarehouseStore(state => state.loadOrders)
```
    const apiReports = await fetchReports()
    const reports = apiReports.map(transformApiReport)
    set({ reports, isLoadingReports: false })
  } catch (error) {
    set({ isLoadingReports: false })
  }
}
```

**Called from:** Reports page on mount

### `addReport(report)`

Creates a new issue report.

```typescript
addReport: async (report) => {
  const apiReport = await createReport({
    order_id: parseInt(report.orderId),
    order_number: report.orderNumber,
    task_id: report.taskId ? parseInt(report.taskId) : undefined,
    task_location: report.taskLocation,
    task_sku: report.taskSku,
    issue_type: report.type,
    message: report.message
  })
  
  const newReport = transformApiReport(apiReport)
  set(state => ({ reports: [newReport, ...state.reports] }))
}
```

**Called from:** Reports page create dialog, Picking page report modal

## Using the Store

### Accessing State

```typescript
import { useWarehouseStore } from '@/lib/store'

function MyComponent() {
  // Select specific state
  const orders = useWarehouseStore(state => state.orders)
  const isLoading = useWarehouseStore(state => state.isLoading)
  
  // Select multiple values
  const { orders, activeOrderId } = useWarehouseStore(state => ({
    orders: state.orders,
    activeOrderId: state.activeOrderId
  }))
  
  return <div>...</div>
}
```

### Calling Actions

```typescript
import { useWarehouseStore } from '@/lib/store'

function MyComponent() {
  const startOrder = useWarehouseStore(state => state.startOrder)
  const loadOrders = useWarehouseStore(state => state.loadOrders)
  
  // Load on mount
  useEffect(() => {
    loadOrders()
  }, [])
  
  // Handle action
  const handleStart = async (orderId: string) => {
    await startOrder(orderId)
    router.push(`/picking/${orderId}`)
  }
  
  return <button onClick={() => handleStart('123')}>Start</button>
}
```

## Data Transformation

### API to Application

The store transforms API responses to application models:

```typescript
async function transformApiOrder(apiOrder: ApiOrder): Promise<Order> {
  const tasksPromises = apiOrder.order_lines.map(async (line, index) => {
    // Fetch location for each order line
    let location = 'UNKNOWN'
    try {
      const inventory = await fetchInventoryBySku(line.product_sku)
      if (inventory.length > 0) {
        location = inventory[0].location_code
      }
    } catch (error) {
      console.error(`Failed to fetch inventory for SKU ${line.product_sku}`)
    }
    
    return {
      id: `t${line.order_line_id}`,
      location,
      productName: line.product_name,
      sku: line.product_sku,
      quantity: line.quantity_ordered,
      status: line.quantity_picked >= line.quantity_ordered ? 'picked' : 'pending',
      sequence: 0,
      orderLineId: line.order_line_id,
    }
  })
  
  const tasks = await Promise.all(tasksPromises)
  // Sort by location for optimal route...
  
  return {
    id: String(apiOrder.order_id),
    orderNumber: apiOrder.order_number,
    customer: apiOrder.customer_name,
    priority: apiOrder.priority,
    totalLines: apiOrder.order_lines.length,
    totalItems: apiOrder.order_lines.reduce((sum, l) => sum + l.quantity_ordered, 0),
    pickedItems: apiOrder.order_lines.reduce((sum, l) => sum + l.quantity_picked, 0),
    tasks,
    status: mapApiStatus(apiOrder.status),
    completedAt: apiOrder.completed_at,
  }
}
```

## State Flow Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                      Components                             │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │  Home    │  │ Picking  │  │ Reports  │  │ Settings │   │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘   │
│       │             │             │             │          │
│       │    useWarehouseStore()   │             │          │
│       └─────────────┴─────────────┴─────────────┘          │
│                         │                                  │
│                         ▼                                  │
│  ┌─────────────────────────────────────────────────────┐  │
│  │                  Zustand Store                       │  │
│  │  ┌─────────────────────────────────────────────┐    │  │
│  │  │ State                                       │    │  │
│  │  │ - orders: Order[]                           │    │  │
│  │  │ - activeOrderId: string | null              │    │  │
│  │  │ - reports: IssueReport[]                    │    │  │
│  │  │ - isLoading: boolean                        │    │  │
│  │  └─────────────────────────────────────────────┘    │  │
│  │  ┌─────────────────────────────────────────────┐    │  │
│  │  │ Actions                                     │    │  │
│  │  │ - loadOrders()                              │    │  │
│  │  │ - startOrder()                              │    │  │
│  │  │ - markTaskPicked()                          │    │  │
│  │  │ - completeOrder()                           │    │  │
│  │  │ - addReport()                               │    │  │
│  │  └─────────────────────────────────────────────┘    │  │
│  └──────────────────────┬──────────────────────────────┘  │
│                         │                                  │
└─────────────────────────┼──────────────────────────────────┘
                          │
                          ▼
                    ┌──────────┐
                    │ API Layer│
                    │(lib/api) │
                    └──────────┘
```

---

← [[Components]] | [[API Integration]] →
