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

## Artifacts

### portfolio (React + Vite)
- **Path**: `/` (root)
- **Description**: Professional IT portfolio for Kollapinni Achuth Kumar
- **Features**: 
  - Light/Dark theme toggle (persisted in localStorage)
  - Smooth scroll navigation with fixed navbar
  - Framer Motion animations (entrance, hover, staggered)
  - 8 sections: Hero, About, Education, Skills, Projects, Certifications, Contact, Footer
  - Vibrant blue/cyan color scheme (NOT gold/black)
  - Responsive design
- **Components**: `src/components/` — hero, navbar, about, education, skills, projects, certifications, contact, footer, theme-provider
- **Fonts**: Outfit (headings), Space Mono (code/mono)

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
