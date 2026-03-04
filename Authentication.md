# Authentication

Badge-based login for warehouse workers.

## Flow

1. User enters badge number
2. `POST /auth/login-badge` to Security API
3. JWT tokens returned
4. Tokens stored in localStorage
5. Redirect to Home

## Storage

| Key | Purpose |
|-----|---------|
| `access_token` | API authentication |
| `refresh_token` | Token renewal |
| `pickerId` | User identification |

## Auto-Login

Deep-link from external systems:

```
/login?badge=4782&auto=true
```

---

← [[API Integration]] | [[PWA Support]] →
