# Getting Started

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
### 2. Install dependencies
Using pnpm (recommended)
pnpm install

Or using npm
npm install

Or using yarn
yarn install

### 3. Configure .env.local
execute this command in the project root to create an .env file
``` cp .env.example .env.local ```

edit with your confifuration:
Backend API Gateway URL: 
```
NEXT_PUBLIC_API_URL=http://localhost:8080/api/v1
```

### 4. Running the app seperatly and local
``` npm run dev ```

if you open http://localhost:30000 you should see the login page meaning the setup is complete

# Running with backend services
navigate to the architecture directory and execute the following docker compose command:

```
cd ../Architecture
docker compose up -d --build
```

This starts:

* API Gateway (port 8080)
* Backend service
* Security API
* Database