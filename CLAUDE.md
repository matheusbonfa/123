# CLAUDE.md — Guia Editorial System

## Project Overview

**Guia Editorial** is a social media editorial planning system built with Next.js. It helps businesses (primarily automotive service centers) plan, organize, and generate social media content across marketing funnel stages. The UI is entirely in Brazilian Portuguese.

## Tech Stack

- **Framework:** Next.js 14.2.5
- **UI:** React 18.2 (single-file client component, no component library)
- **Language:** JavaScript (JSX), no TypeScript
- **Styling:** Inline styles with a centralized color palette (`C` object)
- **State:** React `useState` only (no external state management)
- **Font:** Poppins (sans-serif)

## Repository Structure

```
/
├── CLAUDE.md              # This file
└── sistema/
    ├── package.json       # Project config (name: "guia-editorial")
    ├── next.config.mjs    # Next.js config (empty/default)
    └── page.jsx           # Entire application (~453 lines, single component)
```

**Note:** The project currently lives in a single `page.jsx` file. There is no `app/` or `pages/` directory structure — the file would need to be placed at `app/page.jsx` to work as a Next.js App Router page.

## Architecture

### Single-File Application (`sistema/page.jsx`)

The entire app is a single `"use client"` component exported as `default function App()`. It contains:

1. **Constants & Config (lines 1–28):** Color palette (`C`), font (`ff`), content formats (`FORMATS`), content types (`TYPES`), funnel stages (`STAGES`), Kanban columns (`DKCOLS`), business type icons (`ICONS`), and benefit types (`BTYPES`).

2. **Utility Functions (lines 7–13):** `mid()` (ID gen), `pick()` (random array element), `fmt()`/`fmtF()`/`fmtM()` (date formatters, pt-BR locale), `pDates()` (posting date generator — Mon/Wed/Fri schedule), `dDate()` (delivery date calc — 20th of prior month).

3. **Business Logic (lines 28–133):**
   - `benText()` — Formats benefit descriptions into readable strings
   - `suggestCampaignPosts()` — Auto-generates post plans based on campaign duration and type
   - `genScript()` — Generates detailed content briefs/scripts for designers
   - `buildDemoCamps()` — Creates demo campaign data

4. **UI Components (lines 137–141):** `Input`, `Btn`, `Tag` — Small reusable inline-styled components.

5. **Main App Component (lines 143–453):** Contains all state, navigation, modals, and renders the full dashboard including:
   - Company management (create/select)
   - Product/service catalog with priority weighting
   - Content franchise (recurring content series) management
   - Campaign planner with benefit configuration
   - Monthly content generation engine (weighted by product priority + active campaigns)
   - Kanban board with drag-and-drop
   - Script/brief generator for each post
   - Calendar view

### Key Domain Concepts

| Concept | Portuguese | Description |
|---------|-----------|-------------|
| Company | Empresa | A business client with products, franchises, campaigns |
| Product | Produto/Serviço | Services offered (e.g., oil change, alignment) with priority 1–5 |
| Franchise | Franquia/Editoria | Recurring content series (e.g., "Quick Tips", "Behind the Scenes") |
| Campaign | Campanha | Time-bound promotions with benefits (discounts, giveaways, etc.) |
| Funnel Stage | Etapa do Funil | Descoberta → Consideração → Compra → Retenção → Expansão |
| Kanban Card | Card | A content piece tracked through: A Fazer → Em Produção → Em Análise → Correções → Aprovados |
| Script | Roteiro | Auto-generated content brief for designers |

### Color Palette

Defined in `const C` — dark theme with accent colors:
- Background: `#0e0e10`, Cards: `#18181b`/`#1f1f23`
- Accents: lime (`#bbdb4e`), cyan (`#09add5`), yellow (`#fef009`), orange (`#fe6b21`), purple (`#c501ff`)

## Development

```bash
cd sistema
npm install
npm run dev      # Start dev server
npm run build    # Production build
npm run start    # Start production server
```

## Code Conventions

- **Minified variable names:** The codebase uses short variable names (e.g., `C` for colors, `ff` for font-family, `co` for current company, `cos` for companies array, `aid` for active ID). Follow the existing naming style when making small edits; prefer readable names for new substantial code.
- **Inline styles:** All styling is inline. Use the `C` color palette object and `ff` font constant.
- **Single file:** Everything is in one file. When adding features, add them in the appropriate section (constants at top, logic functions before UI, UI components before App).
- **Portuguese UI text:** All user-facing strings are in Brazilian Portuguese. Keep this consistent.
- **No external dependencies** beyond React and Next.js. Avoid adding libraries unless strictly necessary.
- **State pattern:** All state lives in the root `App` component via `useState`. Updates use the `up(id, patch)` helper to update a company by ID.
- **ID generation:** Use `mid()` for generating unique IDs (`timestamp-random`).

## Important Notes

- The project has no tests, linting config, or CI/CD pipeline.
- There is no backend or database — all data is in-memory (lost on refresh). The demo data is generated via `buildDemoCamps()` and `DEMO_PRODS`/`DEMO_FR` constants.
- The `page.jsx` file is not currently in the correct Next.js directory structure. It likely needs to be at `app/page.jsx` for the App Router.
