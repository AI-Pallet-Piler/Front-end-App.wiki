# State Management

This page documents the Zustand state store and data models used in the application.

## Overview

the application uses [Zustand](https://github.com/pmndrs/zustand) for global state management with the following features:

- Simple hook-based API
- No boilerplate (no reducers, actions, dispatchers)
- TypeScript support
- Persistence middleware for localStorage

## Store Location

**File:** `lib/store.ts`

## Store Structure

```typescript
interface WarehouseStore {
  // State
  orders: Order[]
  activeOrderId: string | null
  isLoading: boolean
  error: string | null
  reports: IssueReport[]
  isLoadingReports: boolean
  
  // Actions
  setActiveOrder: (orderId: string | null) => void
  startOrder: (orderId: string) => Promise<void>
  markTaskPicked: (orderId: string, taskId: string) => Promise<void>
  completeOrder: (orderId: string) => Promise<void>
  resetOrders: () => void
  loadOrders: () => Promise<void>
  loadReports: () => Promise<void>
  addReport: (report: Omit<IssueReport, 'id' | 'createdAt'>) => Promise<void>
}
```

## Data Models

### Order

```typescript
interface Order {
  id: string
  orderNumber: string
  customer: string
  priority: number           // 1 = low, 2 = medium, 3 = high
  totalLines: number         // Number of order lines
  totalItems: number         // Total quantity to pick
  pickedItems: number        // Quantity already picked
  tasks: PickTask[]          // Picking tasks
  status: OrderStatus
  completedAt: string | null // ISO timestamp
}

type OrderStatus = 'pending' | 'in-progress' | 'completed'
```

### PickTask

```typescript
interface PickTask {
  id: string
  location: string           // Warehouse location code
  productName: string
  sku: string
  quantity: number           // Quantity to pick
  status: PickTaskStatus
  sequence: number           // Order in route
  orderLineId: number        // Backend reference
}

type PickTaskStatus = 'pending' | 'picked'
```

### IssueReport

```typescript
interface IssueReport {
  id: string
  createdAt: string          // ISO timestamp
  orderId: string
  orderNumber?: string
  taskId?: string
  taskLocation?: string
  taskSku?: string
  type: IssueType
  message: string
}

type IssueType = 'damage' | 'missing' | 'blocked' | 'other'
```

## Actions

### `loadOrders()`

Fetches all orders from the backend API.

```typescript
loadOrders: async () => {
  set({ isLoading: true, error: null })
  try {
    const apiOrders = await fetchOrders()
    const orders = await Promise.all(apiOrders.map(transformApiOrder))
    set({ orders, isLoading: false })
  } catch (error) {
    set({ error: error.message, isLoading: false })
  }
}
```

**Called from:** Home page on mount

### `startOrder(orderId)`

Starts an order, setting its status to 'in-progress'.

```typescript
startOrder: async (orderId: string) => {
  const order = get().orders.find(o => o.id === orderId)
  if (!order) throw new Error('Order not found')
  
  await updateOrderStatus(parseInt(orderId), 'in-progress')
  
  set(state => ({
    orders: state.orders.map(o =>
      o.id === orderId ? { ...o, status: 'in-progress' } : o
    ),
    activeOrderId: orderId
  }))
}
```

**Called from:** Home page "Start Order" button

### `markTaskPicked(orderId, taskId)`

Marks a picking task as completed.

```typescript
markTaskPicked: async (orderId: string, taskId: string) => {
  const order = get().orders.find(o => o.id === orderId)
  const task = order?.tasks.find(t => t.id === taskId)
  
  if (!task) throw new Error('Task not found')
  
  await updateOrderLinePicked(task.orderLineId, task.quantity)
  
  set(state => ({
    orders: state.orders.map(o =>
      o.id === orderId
        ? {
            ...o,
            pickedItems: o.pickedItems + task.quantity,
            tasks: o.tasks.map(t =>
              t.id === taskId ? { ...t, status: 'picked' } : t
            )
          }
        : o
    )
  }))
}
```

**Called from:** Picking page swipe-to-confirm

### `completeOrder(orderId)`

Marks an order as completed.

```typescript
completeOrder: async (orderId: string) => {
  await updateOrderStatus(parseInt(orderId), 'completed')
  
  set(state => ({
    orders: state.orders.map(o =>
      o.id === orderId
        ? { ...o, status: 'completed', completedAt: new Date().toISOString() }
        : o
    ),
    activeOrderId: null
  }))
}
```

**Called from:** Picking page "Finish Order" button

### `loadReports()`

Fetches all issue reports from the backend.

```typescript
loadReports: async () => {
  set({ isLoadingReports: true })
  try {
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

---

← [[Components]] | [[API Integration]] →
