 Getting Started

This guide will help you set up and run the WarePick application locally.

## Prerequisites

Before you begin, ensure you have the following installed:

| Requirement | Version | Purpose |
|-------------|---------|---------|
| Node.js | 22+ | JavaScript runtime |
| pnpm | Latest | Package manager (recommended) |
| Git | Latest | Version control |

> **Note:** npm or yarn can be used instead of pnpm, but pnpm is recommended for faster installs and better disk efficiency.

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/your-org/AI-Pallet-Piler.git
cd AI-Pallet-Piler/Front-end-App
```

### 2. Install Dependencies

```bash
# Using pnpm (recommended)
pnpm install

# Or using npm
npm install

# Or using yarn
yarn install
```

### 3. Configure Environment Variables

Create a `.env.local` file in the project root:

```bash
cp .env.example .env.local
```

Edit `.env.local` with your configuration:

```env
NEXT_PUBLIC_API_URL=http://localhost:8080/api/v1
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

### Recommended Settings

Add to `.vscode/settings.json`:

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "tailwindCSS.experimental.classRegex": [
    ["cn\\(([^)]*)\\)", "'([^']*)'"]
  ]
}
```

## Next Steps

- [[Project Structure]] - Understand the codebase organization
- [[Architecture]] - Learn how the system works
- [[Development]] - Development workflow and scripts

---

← [[Home]] | [[Project Structure]] →