# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.

## Artifacts

### art-store (Premium Art Brand Store)
- **Path**: `artifacts/art-store/`
- **Preview path**: `/`
- **Type**: react-vite (presentation-first, no backend)
- **Stack**: React, Vite, Tailwind CSS, Framer Motion, Wouter, Lucide React
- **Description**: High-end e-commerce landing page for "Aura Atelier" — a luxury art brand selling resin art, scented candles, and textured wall art
- **Features**:
  - Full-screen hero with AI-generated atmospheric background and scroll parallax
  - Sticky translucent navbar with cart icon and item badge
  - Slide-in shopping cart drawer with add/remove/quantity controls
  - Featured Collections grid (Resin Art, Candles, Textured Wall Art) with hover zoom
  - Best Sellers section with quick-add to cart buttons
  - Brand Story section
  - Footer
  - Framer Motion scroll-triggered reveals and micro-animations throughout
  - Mobile-first responsive with hamburger menu
  - Typography: Playfair Display (headings) + DM Sans (body)
  - Warm neutral palette (warm whites, taupes, deep charcoals)
