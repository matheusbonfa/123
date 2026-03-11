# CLAUDE.md — Guia Editorial

## Project Overview

**Guia Editorial** is a social media editorial planning tool built for a Brazilian digital marketing agency (Agência All Win). It helps plan, schedule, and manage social media content for automotive service businesses (and potentially other verticals). The app is written in Portuguese (pt-BR).

The entire application lives in a single React component file (`sistema/page.jsx`, ~453 lines) using Next.js as the framework.

## Tech Stack

- **Framework**: Next.js 14.2.5 (App Router)
- **UI**: React 18.2 — single `"use client"` component, inline styles only (no CSS files, no Tailwind, no CSS-in-JS library)
- **Font**: Poppins (loaded via Google Fonts CDN)
- **State**: React `useState` / `useRef` only — no external state management
- **Language**: JavaScript (JSX), no TypeScript

## Repository Structure

```
/
├── CLAUDE.md              # This file
└── sistema/
    ├── package.json       # Project config (name: "guia-editorial")
    ├── next.config.mjs    # Empty Next.js config (export default {})
    └── page.jsx           # Entire application (single-file SPA)
```

The `sistema/page.jsx` file is a Next.js page component meant to be placed in `app/page.jsx` (or equivalent route). It exports a default `App` component.

## Architecture & Code Organization (page.jsx)

The file is organized top-to-bottom as follows:

1. **Constants & Theme** (lines 1-28): Color palette (`C`), font-family (`ff`), utility functions (`mid`, `pick`, `fmt`, `fmtF`, `fmtM`), date scheduling helpers (`pDates`, `dDate`)
2. **Domain Data** (lines 15-28): `FORMATS` (Reels, Carrossel, Estático, Stories), `TYPES` (Educativo, Entretenimento, Promocional, etc.), `STAGES` (funnel stages: Descoberta → Expansão), `DKCOLS` (Kanban columns), `ICONS`, `BTYPES` (benefit types for campaigns)
3. **Business Logic** (lines 30-117): `suggestCampaignPosts()` — auto-generates campaign post plans; `genScript()` — generates editorial scripts/briefs; `benText()` — formats benefit descriptions
4. **Demo Data** (lines 120-135): `DEMO_PRODS`, `DEMO_FR` (franchises/content series), `buildDemoCamps()`, `DEMO` — pre-loaded example for "Centro Automotivo Uberlândia"
5. **Reusable UI Components** (lines 137-140): `Input`, `Btn`, `Tag` — small inline-styled components
6. **Main App Component** (lines 142-452): State declarations, helper functions, page components (all defined inside `App`):
   - `Sidebar` — navigation sidebar with company list and page links
   - `PageHome` — company selection grid
   - `PageDash` (Dashboard) — overview stats, funnel stage counts, upcoming posts, active campaigns
   - `PageCliente` — client/company settings, product CRUD
   - `PageConteudos` — content formats, types, stages reference + franchise (content series) CRUD
   - `PageCamp` (Campanhas) — campaign management with benefits, linked products, auto-generated post plans
   - `PageGerar` — month generation: creates 12 posts (campaign + regular) scheduled Mon/Wed/Fri
   - `PageKanban` (Demandas) — drag-and-drop kanban board for post production workflow
   - `CardModal` — detailed card view with editable script/brief
   - `Modals` — CRUD modals for companies, products, franchises, campaigns, kanban columns

## Key Domain Concepts

| Concept | Portuguese | Description |
|---------|-----------|-------------|
| Company | Empresa | Client business being managed |
| Product | Produto | Service offered (e.g., "Revisão Completa", "Troca de Óleo") |
| Franchise | Franquia | Recurring content series/format (e.g., "Antes e Depois", "Depoimento") |
| Campaign | Campanha | Time-bound promotional campaign with benefits (discounts, giveaways, etc.) |
| Stage | Etapa | Marketing funnel stage: Descoberta → Consideração → Compra → Retenção → Expansão |
| Format | Formato | Post format: Reels, Carrossel, Estático, Stories |
| Type | Tipo | Content type: Educativo, Entretenimento, Promocional, etc. |
| Demand | Demanda | A post/card in the kanban production board |
| Script | Roteiro | Generated editorial brief for a post |

## Development Commands

Run from the `sistema/` directory:

```bash
cd sistema
npm install        # Install dependencies
npm run dev        # Start dev server (next dev)
npm run build      # Production build (next build)
npm start          # Start production server (next start)
```

## Conventions & Patterns

### Styling
- **All styles are inline** — no external CSS files or utility classes
- Colors come from the `C` constant (dark theme palette)
- Use the existing color tokens; do not introduce new color values without updating `C`

### State Management
- All state lives in the root `App` component via `useState`
- The `up(id, patch)` helper merges partial updates into a company object
- Data is in-memory only (no persistence layer / no backend / no localStorage)

### Code Style
- Variables and functions use short, abbreviated names (e.g., `co` = current company, `fr` = franchise, `stg` = stage, `campF` = campaign form)
- Helper functions are terse/minified (e.g., `mid()`, `pick()`, `fmt()`)
- All UI components are defined inside `App()` — no separate files
- Portuguese is used for all user-facing strings and most domain identifiers

### Content Generation
- `generate()` always creates exactly **12 posts per month**, scheduled on Mon/Wed/Fri
- Campaign posts fill slots first; remaining slots are regular content
- Regular posts are distributed across products (weighted by priority) and funnel stages
- Delivery dates (`deliveryDate`) are set to the 20th of the previous month

### Kanban
- Default columns: A Fazer → Em Produção → Em Análise → Correções → Aprovados
- Cards are draggable between columns
- Custom columns can be added/removed

## Important Notes for AI Assistants

1. **Single-file architecture**: The entire app is in one file. When making changes, be aware of the file's size and structure. Do not split into multiple files unless explicitly asked.
2. **No persistence**: Data resets on page refresh. If asked to add persistence, consider localStorage or a backend API.
3. **No tests**: There are no test files. If adding tests, use a framework compatible with Next.js (e.g., Jest + React Testing Library).
4. **No TypeScript**: The project uses plain JavaScript. Do not introduce TypeScript unless asked.
5. **Brazilian Portuguese**: All UI text, labels, and most comments are in pt-BR. Maintain this convention.
6. **Inline styles only**: Do not introduce CSS modules, Tailwind, or styled-components unless explicitly requested.
7. **Demo data is hardcoded**: The `DEMO` constant provides initial data. Changes to data structure should update demo data accordingly.
