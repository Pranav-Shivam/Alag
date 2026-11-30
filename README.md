# ALAG: Lead to Estimate to Order

ALAG is a clickable proof of concept for an AI-assisted quoting workflow at a custom furniture and woodwork shop. It follows a job from the first customer email, through document reading, costing, margin and quotation, to an order that gets made, delivered and paid for.

The idea behind it, as the app puts it: **use AI to understand, ML to predict, rules to calculate, and humans to approve.**

> **Everything is simulated.** No model, API or backend is called. Quotations, agent runs, extractions and evaluation scores are deterministic fake data, so every load looks the same. Your edits are saved in the browser (`localStorage`) and nowhere else.

**Live demo:** https://pranav-shivam.github.io/Alag/ (deployed from `main` by GitHub Pages)

## What's in the app

The left sidebar has five screens.

| Screen | What it shows |
|---|---|
| **Quotations** | All 26 sample quotations (awarded, in progress, rejected) with customer, product, value, margin and current step. Click one to open it in Workflow. |
| **Workflow** | One quotation on the 14-step rail. Each step opens an inspector with Overview, Agent and Activity tabs, plus a working screen for steps 1 to 6 and a pricing Rules tab for steps 4, 5, 6 and 12. |
| **Agents** | How the domain agents are designed and run: Overview, Behavior specs, Orchestration (orchestrator diagram, event fan-out, trust ladder) and a Catalog of all 14 steps. |
| **Connectors** | The external systems agents reach through MCP (Model Context Protocol): CRM, mailbox, files, ERP, payments and more. Filter by step or status and connect or disconnect them. |
| **Evaluation** | Agent runs recorded as trajectories and scored against their behavior specs: Scoreboard, Runs, Scoring rules and Test suites. |

A light/dark toggle sits at the bottom of the sidebar. It defaults to your OS setting.

### The 14 workflow steps

| # | Step | # | Step |
|---|---|---|---|
| 1 | Lead & RFQ intake | 8 | Procurement |
| 2 | Document intelligence | 9 | Inventory |
| 3 | Lead Smart (qualify and approve the RFQ) | 10 | Manufacturing |
| 4 | Estimate Desk (manufacturing, then procurement costing) | 11 | Delivery & installation |
| 5 | Margin intelligence | 12 | Payments |
| 6 | Customer quotation (awarded or lost) | 13 | After-sales |
| 7 | Order conversion | 14 | Business intelligence |

A quotation can only be lost at step 6. An awarded quotation becomes an order at step 7. Step definitions live in [src/data/steps.ts](src/data/steps.ts).

Steps 1 to 6 have hands-on screens:

1. **Email and files**: the incoming RFQ email and its attachments. Sample sketches, drawings and PDFs come from `public/samples/`.
2. **Review extraction**: fields pulled from the drawings, shown with confidence scores and boxes on the document. Edit, confirm or add fields.
3. **RFQ approval**: check what's missing, draft a clarification email, then approve the RFQ for estimating.
4. **Costing**: cost lines, suggestions and a recommendation, with regional pricing rules.
5. **Margin**: the suggested margin on a scale, plus the selling price (`price = cost / (1 - margin)`) and minimum-margin rules.
6. **Quotation**: quote preview, cover email, negotiation and the final decision.

## Getting started

**Requires** Node.js 22 or newer (CI uses Node 24) and npm.

```bash
git clone https://github.com/Pranav-Shivam/Alag.git
cd Alag
npm install
npm run dev
```

Open **http://localhost:5173/Alag/**. The `/Alag/` path matters because the Vite `base` is set for GitHub Pages.

### Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Starts the Vite dev server with hot reload on port 5173. |
| `npm run build` | Type-checks with `tsc -b`, then builds into `dist/`. |
| `npm run preview` | Serves the built `dist/` locally to check a production build. |

There is no test suite or linter configured. `npm run build` is the check: it fails on type errors and on unused locals or parameters.

### Resetting the demo

Edits, connector states and evaluation data stay in your browser. To start fresh, clear the site's storage in DevTools, or remove these keys:

| Key | Holds |
|---|---|
| `alag-studio-v2` | Per-quotation case edits, agent configs and pricing rules |
| `alag-eval-v1` | Evaluation runs, scoring rules and suites |
| `alag-connectors-v1` | Which connectors are connected |
| `alag-theme` | Light, dark or system |

## Tech stack

- **React 19** and **TypeScript** (strict mode)
- **Vite 8** with `@vitejs/plugin-react`
- **Tailwind CSS 4** through `@tailwindcss/vite`, with design tokens in CSS
- **Zustand** for state, using `persist` to save to `localStorage`
- **Motion** for animation (respects reduced-motion settings)
- **Sonner** for toasts
- **lucide-react**, Material Symbols and **simple-icons** for icons
- Satoshi (self-hosted, in `public/fonts/`) and Lato (Google Fonts)

## Project structure

```
.
├── index.html                  # Entry HTML; applies the saved theme before first paint
├── vite.config.ts              # base "/Alag/", React + Tailwind plugins, port 5173
├── DESIGN.md                   # Design system rules (read before touching UI)
├── public/
│   ├── fonts/                  # Satoshi web fonts
│   └── samples/                # Sample RFQ attachments + manifest.json with sources and licenses
├── .github/workflows/deploy.yml  # Build and deploy to GitHub Pages on push to main
└── src/
    ├── main.tsx                # React root and viewport-based font scaling
    ├── App.tsx                 # Shell: sidebar, header, tab switching, cross-screen navigation
    ├── types.ts                # Quotation, WorkflowStep and status types
    ├── pages/                  # One file per sidebar screen
    ├── steps/                  # Working screens for steps 1-6 (review/, costing/, quotation/)
    ├── rules/                  # Pricing rules editor: region, margin, discount, history
    ├── components/
    │   ├── ui.tsx              # Shared primitives: Button, Card, Chip, Callout, Segmented, PageHeader...
    │   ├── inspector/          # Step inspector panel and which tabs each step gets (registry.ts)
    │   ├── agent/              # Agent config panels: prompts, schema, guardrails, versions, test, publish
    │   ├── orchestration/      # Agents screen: diagrams, behavior specs, trust ladder
    │   ├── evaluation/         # Scoreboard, runs, scoring rules, suites, charts
    │   ├── connectors/         # Connector card
    │   ├── attachments/        # Attachment picker, list and thumbnails
    │   ├── workflow/           # Bottom sheet and step metadata
    │   └── common/             # Loaders, icons, copy button
    ├── data/                   # Static seed data: quotations, steps, connectors, brand icons
    ├── studio/                 # Main Zustand store, seed data, types, calculations, evaluation store
    ├── store/                  # Connector and global loader stores
    ├── hooks/, lib/            # Theme, status helpers, root font scaling
    └── styles/                 # tokens.css, base.css, components.css
```

## How it works

- **No router.** `App.tsx` holds the active tab in state. Screens ask the shell to navigate by dispatching window events:
  - `alag:goto` with `{ tab, stepId?, ruleId? }` switches screens, for example to open a step's agent from the workflow.
  - `alag:open-tab` with `{ tab, stepId? }` picks a sub-tab inside the Agents screen.
  - `alag:select-step` with `{ stepId }` selects a step on the workflow rail.
- **Fake data is deterministic.** [src/data/quotations.ts](src/data/quotations.ts) is fixed. The simulators ([src/steps/review/simulate.ts](src/steps/review/simulate.ts), [src/components/agent/simulate.ts](src/components/agent/simulate.ts)) derive their output from the inputs, so the same quotation always gives the same result.
- **Adding a step screen.** Build the component in `src/steps/`, then register it in [src/components/inspector/registry.ts](src/components/inspector/registry.ts) with a `caseLabel`, and set `rulesFocus` if it needs the pricing Rules tab.
- **Connector catalog.** [src/data/connectors.ts](src/data/connectors.ts) lists each system with its steps, MCP status (official, preview, community or REST adapter), auth and example tools. It was researched in November 2026, and MCP offerings change quickly, so check vendor docs before relying on any entry.
- **Responsive type.** [src/lib/rootFontSize.ts](src/lib/rootFontSize.ts) scales the root font size with the viewport (15 to 20px, reference 1920x834), so the whole rem-based UI scales together on desktop.

## Design system

Read [DESIGN.md](DESIGN.md) before changing UI. The short version:

- Colors come only from semantic tokens in `src/styles/tokens.css` (`bg-surface`, `text-ink`, `text-muted`...). No hex values and no Tailwind palette names. Dark mode works automatically through the tokens.
- Use three radii (`rounded-chip`, `rounded-control`, `rounded-surface`), two shadows and the `t-*` type scale.
- Every page uses the `page` class and starts with `<PageHeader>`.
- Use the primitives in `src/components/ui.tsx` before writing a new control.
- Status is never shown by color alone. Pair it with an icon and a word.
- `src/data/brandIcons.ts` is generated, so don't edit it by hand.

## Deployment

[.github/workflows/deploy.yml](.github/workflows/deploy.yml) runs on every push to `main`, and can also be started by hand from the Actions tab. It runs `npm ci` and `npm run build`, then publishes `dist/` to GitHub Pages.

To deploy a fork:

1. In the repo settings, under **Pages**, set the source to **GitHub Actions**.
2. If the repo isn't named `Alag`, change `base` in [vite.config.ts](vite.config.ts) to `/<your-repo-name>/`.

## Sample files and credits

The attachments in `public/samples/` are public-domain or openly licensed files from Wikimedia Commons: a Cooper Hewitt bed design, a HABS cabin plan, USDA woodworking and farmhouse plans, and a CC BY-SA 4.0 wardrobe photo by Kleon3. [public/samples/manifest.json](public/samples/manifest.json) lists the source, author and license for each file.

Brand logos on the Connectors screen belong to their owners. They're only used to identify the connected product.

## License

No license file is included. © ALAG. All rights reserved.
