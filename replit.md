# عمر محمد الحلو - Portfolio CMS

## Overview

Arabic personal portfolio for designer Omar Halou. Dark theme, RTL, IBM Plex Sans Arabic, yellow (#EAB308) primary. Built as a pnpm workspace monorepo.

## Features
- Full portfolio (home, /portfolio, /portfolio/:slug, /blog, /blog/:slug, /about, /contact)
- Admin dashboard at /admin (password: omar-admin-2024) with:
  - Projects CRUD
  - Blog posts CRUD
  - Site content CMS with live visual previews for all sections (hero, about, services, testimonials, contact, clients)
  - Image upload (file picker + URL) for hero and about profile images with grayscale toggle
  - Greeting/shortName fields for dynamic heading control
  - 6 social media fields: instagram, twitter, linkedin, youtube, tiktok, pinterest (custom SVG icons for TikTok/Pinterest/YouTube)
- Home page reads all sections dynamically from /api/site-content with hardcoded defaults as fallback
- Footer shows social media icons dynamically from CMS (only platforms with configured links appear)
- contact.tsx (/contact standalone page) fully CMS-driven, shows all 6 social platforms
- about.tsx fully CMS-driven including greeting/shortName/grayscale toggle for profile image
- SocialIcons.tsx component: custom SVGs for TikTok, Pinterest, YouTube

## Architecture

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
