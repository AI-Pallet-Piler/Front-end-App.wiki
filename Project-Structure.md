# Project Structure
This page explains the directory layout and file organization of the WarePick application.

## Directory Overview
Front-end-App/
├── app/ # Next.js App Router (routes)
├── features/ # Page-level business logic
├── components/ # Reusable UI components
├── lib/ # Utilities & services
├── public/ # Static assets
├── Dockerfile # Docker configuration
├── next.config.mjs # Next.js configuration
├── tailwind.config.ts # Tailwind CSS configuration
├── tsconfig.json # TypeScript configuration
├── components.json # shadcn/ui configuration
└── [package.json](vscode-file://vscode-app/c:/Program%20Files/Microsoft%20VS%20Code/591199df40/resources/app/out/vs/code/electron-browser/workbench/workbench.html) # Dependencies & scripts


## Detailed Structure

### `app/` - Routes (Next.js App Router)

The `app/` directory uses Next.js 16's file-based routing system. Each folder represents a URL path.

app/
├── [layout.tsx](vscode-file://vscode-app/c:/Program%20Files/Microsoft%20VS%20Code/591199df40/resources/app/out/vs/code/electron-browser/workbench/workbench.html) # Root layout with PWA metadata
├── [page.tsx](vscode-file://vscode-app/c:/Program%20Files/Microsoft%20VS%20Code/591199df40/resources/app/out/vs/code/electron-browser/workbench/workbench.html) # Home page → "/"
├── globals.css # Global styles & Tailwind imports
├── login/
│ └── [page.tsx](vscode-file://vscode-app/c:/Program%20Files/Microsoft%20VS%20Code/591199df40/resources/app/out/vs/code/electron-browser/workbench/workbench.html) # Login page → "/login"
├── picking/
│ ├── [page.tsx](vscode-file://vscode-app/c:/Program%20Files/Microsoft%20VS%20Code/591199df40/resources/app/out/vs/code/electron-browser/workbench/workbench.html) # No active order → "/picking"
│ └── [orderId]/
│ └── [page.tsx](vscode-file://vscode-app/c:/Program%20Files/Microsoft%20VS%20Code/591199df40/resources/app/out/vs/code/electron-browser/workbench/workbench.html) # Order picking → "/picking/:orderId"
├── reports/
│ └── [page.tsx](vscode-file://vscode-app/c:/Program%20Files/Microsoft%20VS%20Code/591199df40/resources/app/out/vs/code/electron-browser/workbench/workbench.html) # Reports page → "/reports"
└── settings/
└── [page.tsx](vscode-file://vscode-app/c:/Program%20Files/Microsoft%20VS%20Code/591199df40/resources/app/out/vs/code/electron-browser/workbench/workbench.html) # Settings page → "/settings"


| File | Route | Description |
|------|-------|-------------|
| `app/page.tsx` | `/` | Home dashboard |
| `app/login/page.tsx` | `/login` | Badge authentication |
| `app/picking/page.tsx` | `/picking` | No active order state |
| `app/picking/[orderId]/page.tsx` | `/picking/:id` | Active picking workflow |
| `app/reports/page.tsx` | `/reports` | Issue reports list |
| `app/settings/page.tsx` | `/settings` | User preferences |

> **Note:** Route pages are thin wrappers that import business logic from the `features/` directory.

### `features/` - Page Business Logic

Contains the actual implementation for each page. This separation keeps routing clean and logic reusable.
