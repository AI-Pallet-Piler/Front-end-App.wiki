# WarePick - Warehouse Picking App

Welcome to the **WarePick** documentation wiki. This mobile-first Progressive Web App (PWA) is designed for warehouse picker operators, featuring real-time 3D pallet visualization and seamless integration with the AI Pallet Piler backend.

## Quick Links

| Page | Description |
|------|-------------|
| [[Getting Started]] | Installation, prerequisites, and running locally |
| [[Project Structure]] | Directory layout and file organization |
| [[Architecture]] | System design and data flow |
| [[Pages and Features]] | Detailed documentation for each app page |
| [[Components]] | Reusable UI components reference |
| [[State Management]] | Zustand store and data models |
| [[API Integration]] | Backend API endpoints and types |
| [[Authentication]] | Badge login and JWT handling |
| [[PWA Support]] | Progressive Web App configuration |
| [[Deployment]] | Docker and environment setup |
| [[Development]] | Scripts, code style, and testing |
| [[Troubleshooting]] | Common issues and solutions |

## Overview

**WarePick** provides:

- A streamlined interface for viewing and executing picking orders
- Real-time 3D visualization of pallet stacking instructions (powered by AI Pallet Piler algorithm)
- Interactive warehouse floor navigation with optimized routing
- Issue reporting and tracking system
- Seamless integration with the backend API gateway

The app is optimized for tablet devices used in warehouse environments with support for both light and dark themes.

## Features

| Feature | Description |
|---------|-------------|
| **Order Dashboard** | View all orders with status indicators (pending, in-progress, completed) |
| **3D Pallet Visualization** | Interactive Three.js viewer showing exact item placement on pallets |
| **Warehouse Navigation** | SVG-based floor plan with real-time route guidance using Dijkstra pathfinding |
| **Swipe-to-Confirm** | Touch-friendly gesture to confirm item picks |
| **Issue Reporting** | Report damaged, missing, or blocked items with categorization |
| **Badge Authentication** | Login via warehouse badge number with JWT token management |
| **PWA Installation** | Install as native app on mobile/tablet devices |
| **Offline Support** | Service worker for caching and offline operation |
| **Dark/Light Theme** | Automatic theme switching based on device preference |

## Tech Stack

| Category | Technology |
|----------|------------|
| **Framework** | Next.js 16 (App Router) |
| **Language** | TypeScript |
| **Runtime** | React 19 |
| **Styling** | Tailwind CSS |
| **UI Components** | shadcn/ui + Radix UI primitives |
| **3D Graphics** | Three.js + React Three Fiber + Drei |
| **State Management** | Zustand (with persist middleware) |
| **HTTP Client** | Native Fetch API |
| **Icons** | Lucide React |
| **Date Utilities** | date-fns |
| **Package Manager** | pnpm |
| **Container** | Docker (Node 22 Alpine) |

## Quick Start

```bash
# Install dependencies
pnpm install

# Start development server
pnpm dev

Open [http://localhost:3000](vscode-file://vscode-app/c:/Program%20Files/Microsoft%20VS%20Code/591199df40/resources/app/out/vs/code/electron-browser/workbench/workbench.html) in your browser.