---
title: "Blog 4"
date: 2026-12-04
weight: 4
chapter: false
pre: " <b> 3.4. </b> "
---

# Static analysis and dependency graph visualization with TypeScript AST and React Flow

When a codebase grows past a few dozen files—especially when modules are generated across multiple AI-assisted sessions—reading imports one file at a time stops scaling. Developers need to see which modules depend on a file, what breaks transitively if it changes, and why two files are connected.

In Cartograph, every node and dependency edge comes from deterministic static analysis rather than asking an LLM to guess repository structure. An import graph that is ninety percent accurate is harder to trust than having no graph at all, because there is no reliable way to tell which ten percent is fabricated.

## Why a standalone AST parser instead of framework-coupled scripts

Although the project README mentions `ts-morph`, the actual `parser/` package imports the official `typescript` compiler package (`import * as ts from "typescript"`) directly. Using `ts.createSourceFile` avoids maintaining a heavy `ts-morph` project wrapper across hundreds of arbitrary repositories while still giving full access to TypeScript syntax nodes.

To keep static analysis testable from the command line without booting Next.js or connecting to Supabase, the parser lives in its own isolated boundary (`parser/index.ts`, `parser/cli.ts`). A dedicated verification script (`parser/check-deps.ts`) fails if any file inside `parser/` imports `next`, `react`, `@clerk/*`, `@supabase/*`, or AI SDKs.

The core `parse(repoRoot)` pipeline runs in four stages:

1. `walkRepository` scans the workspace, skips binary or generated directories, computes file hashes and line counts, and groups files by folder.
2. `extractImports` parses each file into a TypeScript AST and records static `import` declarations, `export ... from` re-exports, literal dynamic `import()` calls, and CommonJS `require()` expressions alongside their 1-based line numbers.
3. `resolveImport` maps each specifier to a repository-relative target file or classifies it as `external` or `unresolved` with a concrete reason (`broken-relative`, `unmapped-alias`, `missing-alias-target`, or `no-extension-match`).
4. `deduplicateEdges`, `computeFanInOut`, and `buildCoverage` normalize the graph and calculate exact resolution coverage.

## Handling monorepos, aliases, and type-only edges

Real TypeScript repositories rarely use plain relative paths. Without resolving path aliases, ESM `.js`-to-`.ts` imports, and barrel files, large sections of a graph silently disappear.

In `parser/resolver.ts`, `loadResolutionContext` walks beyond a single root `tsconfig.json` to follow `extends` chains and project `references`, parse `pnpm-workspace.yaml` and `package.json` `workspaces`, and support subpath `#imports` as well as conditional `exports` maps (`types`, `import`, `module-sync`, `node`, `default`, `require`). When a specifier ends in `.js`, `ESM_TS_EXTENSION_MAP` probes `.ts`, `.tsx`, `.mts`, and `.cts` sources before falling back.

TypeScript `import type` and `export type` declarations introduce another common distortion: false circular dependencies. A module might import runtime logic from file B while file B imports only an interface from A. `extractImports` flags these edges with `isTypeOnly: true` by checking `ts.isTypeOnlyImportOrExportDeclaration` and named type specifiers:

```ts
function isTypeOnlyImportDecl(node: ts.ImportDeclaration): boolean {
  if (ts.isTypeOnlyImportOrExportDeclaration(node)) return true;
  const clause = node.importClause;
  if (!clause) return false;
  if (clause.isTypeOnly) return true;
  if (
    !clause.name &&
    clause.namedBindings &&
    ts.isNamedImports(clause.namedBindings) &&
    clause.namedBindings.elements.length > 0 &&
    clause.namedBindings.elements.every((el) => el.isTypeOnly)
  ) {
    return true;
  }
  return false;
}
```

When deduplicating edges in `parser/graph.ts`, a runtime import between two files overrides an earlier type-only edge on the same kind. Graph math (`blastRadius`, `dependencyChain`, `findShortestPath`) excludes `isTypeOnly` edges by default (`includeTypeOnly = false`) so cycle detection reflects actual runtime coupling while still letting users inspect type dependencies on the canvas.

## Isolating framework knowledge in adapters

Knowing that `app/api/analyses/route.ts` is a Next.js API route or that a NestJS controller exposes `@Get()` endpoints is framework convention, not TypeScript module syntax. Putting `if (framework === ...)` checks inside `extractor.ts` or `resolver.ts` would couple the parser to every web framework.

Instead, `parser/adapters.ts` inspects `package.json` dependencies and configuration files to select one implementation of `FrameworkAdapter`: `NextJsAdapter`, `NestJsAdapter`, `ExpressAdapter`, `ReactAdapter`, or `NullAdapter`. Each adapter annotates file roles and extracts HTTP or page routes only when both the method and concrete path can be recovered deterministically from syntax.

## Folding directories and laying out the graph with `@dagrejs/dagre`

Rendering 500 individual file nodes on a browser canvas produces an unreadable hairball. Cartograph solves this with pure functions in `lib/graph/folding.ts` before passing anything to React Flow (`@xyflow/react`).

Starting from the deepest directory level upward, `foldRepository` merges directories with fewer than `threshold` files into their parent directory. If the total node count still exceeds `TARGET_MAX_NODES` (`24`), it raises the threshold and runs a fresh pass until the top-level map fits comfortably on screen and every node holds more than one file. Each folded node receives the shortest unique trailing path label.

Once folded (with user-expanded folder panels kept open), `lib/graph/layout.ts` measures box dimensions and runs `@dagrejs/dagre` in a left-to-right (`LR`) DAG layout:

- Folded node width scales with label length, while height scales with `fanIn` (`clamp(44 + node.fanIn * 9, 44, 180)`).
- Expanded folder panels sort files by `fanIn + fanOut` descending and cap visible rows at `PANEL_MAX_VISIBLE_ROWS` (`12`), routing hidden rows to a shared `__overflow__` handle.
- Visual edges carry explicit `sourceHandle` and `targetHandle` IDs so edges attach to the collapsed module box when folded and directly to the individual file row when expanded.

## Client-side BFS path finding and GitHub source linking

Anything computable from the loaded edge list runs synchronously in memory without network round-trips or loading spinners. In `parser/graph.ts`, `findShortestPath` uses a deterministic breadth-first search (sorted adjacency order by target path, source path, type-only flag, and line number) to answer why file A depends on file B, returning the ordered intermediate files and exact import lines. The same pure graph logic powers both the interactive inspector action in the browser and the `find_dependency_path` tool on the server.

To let developers verify any edge directly in code, `lib/github-links.ts` builds pinned source links from stored `commitHash` and 1-based `line` numbers (`buildGitHubSourceUrl`), producing URLs such as `https://github.com/<owner>/<repo>/blob/<commitHash>/<filePath>#L<line>`. If an edge has no valid line number, it falls back cleanly to the file blob without appending `#Lundefined`.

## Securing and caching graph context with Supabase RLS and LRU cache

All parsed tables (`projects`, `analyses`, `files`, `edges`, `routes`, `explanations`, `file_roles`, `insights`) enable `force row level security` in PostgreSQL (`supabase/migrations/20261123000000_create_core_schema.sql`), reading `org_id` directly from the Clerk session JWT (`auth.jwt() ->> 'org_id'`).

Because post-parse lookups and agent tool calls repeatedly need the full set of files, edges, and routes for an analysis, `lib/pipeline/run.ts` pairs `loadAnalysisContext` with an in-memory `LruCache<LoadedAnalysisContext>(32)` (`lib/pipeline/context-cache.ts`). Crucially, `loadAnalysisContext` always executes an RLS-scoped query against `public.analyses` first before reading from the cache:

```ts
const { data: analysis, error: analysisError } = await supabase
  .from("analyses")
  .select("id, org_id, status, commit_hash, completed_at, created_at, adapter_name, coverage, projects ( repository_url, default_branch )")
  .eq("id", analysisId)
  .maybeSingle();

if (!analysis || analysis.status !== "completed") {
  return null;
}

const cached = cache.get(analysisId);
if (cached && cached.orgId === analysis.org_id && ...) {
  return cached;
}
```

This avoids repaginating thousands of `files` and `edges` rows across consecutive tool calls while preserving identical cross-organization isolation on both cache hits and misses.

## Key takeaways

Separating static AST parsing from web frameworks, layout math, and AI layers keeps every layer verifiable in isolation. Deterministic directory folding and client-side BFS turn raw import edges into a navigable architecture map, while explicit unresolved-import reporting ensures gaps remain visible rather than hidden behind a clean-looking diagram.

## References

- TypeScript Compiler API: https://github.com/microsoft/TypeScript/wiki/Using-the-Compiler-API
- React Flow (`@xyflow/react`): https://reactflow.dev/
- Dagre layout (`@dagrejs/dagre`): https://github.com/dagrejs/dagre
- Supabase Row-Level Security: https://supabase.com/docs/guides/database/postgres/row-level-security
