# Getting Started

## Prerequisites

- Node.js 22+
- pnpm (or npm/yarn)
- Git

## Installation

```bash
# Clone and enter project
git clone https://github.com/your-org/AI-Pallet-Piler.git
cd AI-Pallet-Piler/Front-end-App

# Install dependencies
pnpm install

# Configure API URL
echo "NEXT_PUBLIC_API_URL=http://localhost:8080/api/v1" > .env.local
```

## Running

```bash
# Development
pnpm dev

# Production
pnpm build && pnpm start
```

Open http://localhost:3000

## Backend Services

For full functionality, start the backend:

```bash
cd ../Architecture
docker-compose up -d
```

## VS Code Extensions

- ESLint
- Tailwind CSS IntelliSense
- Prettier

---

← [[Home]] | [[Project Structure]] →
```

| Variable | Description | Default |
|----------|-------------|---------|
| `NEXT_PUBLIC_API_URL` | Backend API gateway URL | `http://localhost:8080/api/v1` |

## Running the Application

### Development Mode

Start the development server with hot reload:

```bash
pnpm dev
```

The app will be available at [http://localhost:3000](http://localhost:3000).

### Production Mode

Build and run for production:

```bash
# Build the application
pnpm build

# Start production server
pnpm start
```

## Verifying the Setup

1. Open [http://localhost:3000](http://localhost:3000) in your browser
2. You should see the login page
3. If the API gateway is running, enter a valid badge number to log in

### Expected Behavior

| Status | What You Should See |
|--------|---------------------|
| ✅ Success | Login page loads, can authenticate with badge |
| ⚠️ API Not Running | Login page loads, but authentication fails |
| ❌ Build Error | Check console for missing dependencies |

## Running with Backend Services

For full functionality, you need the backend services running. The easiest way is using Docker Compose from the Architecture folder:

```bash
cd ../Architecture
docker-compose up -d
```

This starts:
- API Gateway (port 8080)
- Backend service
- Security API
- Database

Then return to the Front-end-App and run:

```bash
cd ../Front-end-App
pnpm dev
```

## IDE Setup

### VS Code (Recommended)

Install these extensions for the best experience:

| Extension | Purpose |
|-----------|---------|
| ESLint | Linting |
| Tailwind CSS IntelliSense | CSS autocomplete |
| Prettier | Code formatting |
| TypeScript Vue Plugin (Volar) | TypeScript support |



← [[Home]] | [[Project Structure]] →
