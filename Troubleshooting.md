# Troubleshooting

## Quick Fixes

| Issue | Solution |
|-------|----------|
| Blank page | Run `pnpm build`, check console |
| API errors | Start API gateway |
| Login fails | Check Security API, clear localStorage |
| 3D not loading | Check WebGL support |
| PWA won't install | Use HTTPS or localhost |

## Clear Auth

```javascript
// In browser console
localStorage.clear()
location.reload()
```

## Reset Build

```bash
rm -rf .next node_modules
pnpm install
pnpm dev
```

---

← [[Development]] | [[Home]] →
