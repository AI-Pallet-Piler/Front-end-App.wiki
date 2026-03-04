# Deployment

## Docker

```bash
# Build
docker build -t warepick .

# Run
docker run -p 3000:3000 \
  -e NEXT_PUBLIC_API_URL=http://api-gateway:8080/api/v1 \
  warepick
```

## Docker Compose

```yaml
services:
  frontend:
    build: ./Front-end-App
    ports:
      - "3000:3000"
    environment:
      - NEXT_PUBLIC_API_URL=http://api-gateway:8080/api/v1
```

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `NEXT_PUBLIC_API_URL` | `http://localhost:8080/api/v1` | API Gateway URL |

---

← [[PWA Support]] | [[Development]] →
