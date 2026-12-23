---
title: "Week 1 worklog"
date: 2026-11-02
weight: 1
chapter: false
pre: " <b> 1.2.1. </b> "
---

### Week 1 objectives:

* Analyze the codebase dependency visualization problem and define non-negotiable architectural principles in `docs/project-doc.md`.
* Select the core technology stack and map out authentication, database isolation, and graph rendering boundaries.
* Establish UI design rules for a high-density developer tool (four-color semantic encoding, monochrome surfaces, theme persistence).
* Prepare initial phase specifications (`docs/specs/phase-01.md`–`phase-02.md`) and initialize the workspace toolchain (`pnpm`, TypeScript, ESLint).

---

### Tasks carried out this week:

| Day | Task | Date | Reference |
|-----|------|------|-----------|
| Mon | - Analyze codebase comprehension bottlenecks in AI-assisted repositories <br> - Define the deterministic-first constraint in `docs/project-doc.md`: all graph nodes and edges come from static AST parsing rather than LLM guesses | 02/11/2026 | <https://github.com/MinhHieu2112/Cartograph> |
| Tue | - Define architectural boundaries: standalone parser isolated from web/database frameworks, framework knowledge isolated in adapters, pure graph math functions <br> - Document out-of-scope boundaries for v1 (no code review scores, no private repo token storage, no approximate routes) | 03/11/2026 | <https://ts-morph.com/> |
| Wed | - Evaluate and select the application stack: `Next.js 16` (App Router), `TypeScript 5`, `Tailwind CSS`, `React Flow` (`@xyflow/react`), `@dagrejs/dagre`, `Clerk`, and `Supabase` (PostgreSQL) | 04/11/2026 | <https://nextjs.org/docs> |
| Thu | - Design the Clerk JWT organization-claim authorization flow with Supabase Row-Level Security (RLS) <br> - Specify UI rules in `docs/project-doc.md`: monochrome surfaces, blue accent for selection, green/amber for incoming/outgoing edges, zero ambient animation | 05/11/2026 | <https://supabase.com/docs/guides/auth/row-level-security> |
| Fri | - Draft initial phase specifications (`phase-01.md`, `phase-02.md`) and agent guidelines (`AGENTS.md`, `CLAUDE.md`) <br> - Prepare base project configuration (`package.json`, `pnpm-workspace.yaml`, `tsconfig.json`, `eslint.config.mjs`) | 06/11/2026 | |

---

### Week 1 achievements:

* Completed problem analysis and product specification (`docs/project-doc.md`), establishing clear rules separating deterministic parsing from AI explanation layers.

* Defined the multi-tenant security model using Clerk organization tokens and database-level PostgreSQL RLS policies.

* Finalized the frontend/backend technology stack and workspace configuration (`pnpm`, strict TypeScript, ESLint).

---

### Knowledge / experience gained:

* Learned how defining explicit architectural invariants upfront (parser isolation, RLS-by-default) prevents boundary violations in later implementation phases.

* Understood why deterministic graph construction must precede any AI summarization layer to avoid unverified dependency edges.
