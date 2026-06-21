# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

This repo archives the **leaked source** of Anthropic's Claude Code CLI (leaked 2026-03-31). It is **not** an active product repo — it is a study/exploration archive. Three independent sub-projects live here, each with its own package manager and build:

| Path | Purpose | Package manager | Modify? |
|------|---------|-----------------|---------|
| `src/` (+ root `scripts/`) | The leaked CLI source, plus a re-created build/dev harness around it | **Bun** | `src/` is preserved as-is — **do not modify it**. The root harness (`scripts/`, `package.json`, configs) is fair game. |
| `mcp-server/` | MCP server for exploring the source (published as `claude-code-explorer-mcp`) | **npm** (`tsc` build) | Yes |
| `web/` | Next.js source-browser web app | **npm** (Next.js) | Yes |

The original unmodified source is preserved on the `backup` branch. Contributions target documentation (`docs/`), the MCP server, and tooling — not the leaked source. When asked to "fix a bug in a tool" or similar, clarify whether the intent is to study/document behavior vs. actually patch `src/` (which breaks the archive's fidelity).

## Commands

All root commands use **Bun** and operate on the leaked `src/`:

```bash
bun install              # install root deps (uses bun.lock)
bun run dev [args...]    # run the CLI directly from TS source (scripts/dev.ts)
bun run typecheck        # tsc --noEmit
bun run lint             # biome check src/
bun run lint:fix         # biome check --write src/
bun run format           # biome format --write src/
bun run check            # lint + typecheck (use this before committing)
bun run build            # dev bundle → dist/cli.mjs (esbuild)
bun run build:prod       # minified production bundle
bun run build:web        # build the web entrypoint
./scripts/ci-build.sh    # full CI pipeline: install → typecheck → lint → build:prod → verify dist/cli.mjs runs
```

### "Tests"

There is no unit-test framework. Verification is done with **smoke-test scripts** that load subsystems and assert they initialize without errors. Run an individual one directly:

```bash
bun scripts/test-commands.ts   # loads all slash commands, checks essentials are present
bun scripts/test-services.ts   # exercises the service layer
bun scripts/test-mcp.ts        # MCP connection/loading
bun scripts/test-auth.ts       # auth/provider resolution
```

### MCP server / web

```bash
cd mcp-server && npm install && npm run dev     # tsx, no build step
cd mcp-server && npm run build                  # tsc → dist/
cd web && npm install && npm run dev            # Next.js dev server on :3000
```

## Build & Runtime Harness (important context)

The original source was compiled by **Bun's bundler**, which this archive does not run. The root harness re-creates that environment with esbuild + shims. Understanding this is essential before touching anything under `scripts/` or `src/shims/`:

- **`bun:bundle` shim** — `src/` imports `feature('FLAG')` and other helpers from the virtual module `bun:bundle`. This module does not exist at runtime, so it is aliased to `src/shims/bun-bundle.ts`:
  - In **dev** (`bun run dev`), `bunfig.toml` preloads `scripts/bun-plugin-shims.ts`, which intercepts `bun:bundle` imports.
  - In **build** (`scripts/build-bundle.ts`), esbuild's `alias` config maps `bun:bundle` → the shim.
- **`MACRO.*` globals** — Originally inlined by Bun (`MACRO.VERSION`, `MACRO.PACKAGE_URL`, etc.). Dev loads `src/shims/macro.ts` first; the build replaces them via esbuild `define`.
- **`src/`-prefixed imports** — The source uses bare imports like `import x from 'src/foo/bar.js'` (relying on `tsconfig` `baseUrl: "."`) and `.js`/`.jsx` extensions that actually resolve to `.ts`/`.tsx`. The `srcResolverPlugin` in `build-bundle.ts` handles this resolution; do not "fix" these to relative paths.
- **`USER_TYPE`** — The build sets `process.env.USER_TYPE = "external"` to dead-code-eliminate Anthropic-internal (`@ant/*`, `USER_TYPE === 'ant'`) branches. Those internal packages are listed as `external` and are not present.
- **Feature flags** — `feature('VOICE_MODE')`, `feature('BRIDGE_MODE')`, etc. gate optional subsystems and are eliminated at bundle time when off.

## Architecture of the Leaked CLI (`src/`)

Pipeline: `User Input → CLI Parser (Commander.js) → QueryEngine → Anthropic API → Tool Execution Loop → React/Ink Terminal UI`. The entire UI is **React rendered to the terminal via Ink** — expect components, hooks, context, and stores, just targeting a TTY instead of the DOM.

Read these "big picture" files first; most behavior fans out from them:

| File | Role |
|------|------|
| `src/main.tsx` | Entrypoint. Fires parallel prefetch side-effects (MDM settings, keychain, API preconnect) *before* heavy module evaluation, parses args, mounts the Ink renderer, hands to `replLauncher.tsx`. |
| `src/entrypoints/` | `cli.tsx` (launch→REPL path), `init.ts` (config/telemetry/OAuth/MDM), `mcp.ts` (run Claude Code *as* an MCP server), `sdk/` (Agent SDK for embedding). |
| `src/QueryEngine.ts` | The core LLM loop: streaming, tool-call loops, extended thinking + budget, retries/backoff, token+cost counting, context-window management. |
| `src/Tool.ts` + `src/tools/` | Tool type system + ~43 self-contained tool modules. Each tool = Zod input schema + permission model + execution logic + Ink render components. Registered in `src/tools.ts`. |
| `src/commands.ts` + `src/commands/` | ~100 slash commands. Three kinds: **PromptCommand** (sends a templated prompt + tools to the LLM, e.g. `/review`, `/commit`), **LocalCommand** (in-process, returns text, e.g. `/cost`), **LocalJSXCommand** (in-process, returns JSX, e.g. `/doctor`). |

Key subsystems (each is a self-contained directory):

- `src/services/` — external integrations & infra: `api/` (Anthropic client), `mcp/` (MCP connections), `oauth/`, `lsp/`, `analytics/` (GrowthBook flags), `compact/` (context compression), `extractMemories/` + `teamMemorySync/` (memory), `policyLimits/`, `remoteManagedSettings/`.
- `src/hooks/toolPermission/` — permission check run on **every** tool invocation; resolves against the active mode (`default`, `plan`, `bypassPermissions`, `auto`).
- `src/bridge/` — bidirectional protocol connecting IDE extensions (VS Code, JetBrains) to the CLI. Entry `bridgeMain.ts`; see `docs/bridge.md`.
- `src/coordinator/` + `src/tasks/` + `AgentTool`/`TeamCreateTool` — multi-agent orchestration and team/task management.
- `src/state/` + `src/context/` — global `AppStateStore` plus React context providers and change observers.
- `src/skills/` (+ `SkillTool`), `src/plugins/`, `src/voice/`, `src/vim/`, `src/keybindings/`, `src/memdir/`, `src/remote/`, `src/server/` — optional/feature-gated subsystems.

For deeper dives consult `docs/` (`architecture.md`, `tools.md`, `commands.md`, `subsystems.md`, `bridge.md`, `exploration-guide.md`) and the staged annotated walkthroughs in `prompts/`.

## Conventions

- **TypeScript strict**, ES modules throughout.
- **Formatting/linting is Biome** (`biome.json`), not ESLint/Prettier, for the root + `src/`. Notable config: **tabs** (width 2), single quotes, semicolons as-needed, line width 100. `noExplicitAny` and `noNonNullAssertion` are **off**; unused imports/vars are warnings. The `web/` app uses its own ESLint (`next lint`).
- Authentication resolution is intricate and env-driven — see the extensive header comment in `.env.example` (provider selection → OAuth vs API-key → key resolution order) before changing anything auth-related.
- Run `bun run check` before committing changes to the root harness.
