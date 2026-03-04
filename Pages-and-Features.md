# Pages and Features

| Page | Route | Description |
|------|-------|-------------|
| Login | `/login` | Badge authentication |
| Home | `/` | Order dashboard |
| Picking | `/picking/:orderId` | Order fulfillment workflow |
| Reports | `/reports` | Issue management |
| Settings | `/settings` | User preferences |

## Login

- Badge number input
- Auto-login: `/login?badge=4782&auto=true`
- JWT token storage

## Home

- Order list (pending, in-progress, completed)
- Start/Continue order buttons
- Progress indicators

## Picking

- 3D pallet visualization
- Warehouse map with route
- Swipe-to-confirm picks
- Report issue option

## Reports

- List of issue reports
- Create new report
- Filter by type

## Settings

- User profile info
- Theme toggle
- Logout

---

← [[Architecture]] | [[Components]] →
