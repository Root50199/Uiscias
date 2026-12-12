# Uiscias

Project rules for working in this repo.

## Environment

- **OS:** Windows. The integrated shell is **bash** (Git Bash), so prefer
  POSIX-style commands and forward slashes in shell snippets.
- **Node version manager:** **fnm** (`1.39.x`). The repo pins a Node version via
  `.node-version` (fnm reads it automatically). Don't assume `nvm`.
- **Node:** `v24.x` (currently `24.17.0`). **npm:** `11.x` (currently `11.13.0`).
- **Package manager:** **npm** (not pnpm/yarn) unless the user says otherwise.
- **git:** `2.54.x`.

### Repos in this workspace

- `Findias` — the Electron + TypeScript + React **mod manager**. Built/distributed
  via GitHub Releases on `tekashi-side/Findias`; self-updates via
  electron-updater, and consumes Uiscias releases as its mod source.
- `Uiscias` — the **mods** source (`.it` files) plus the maintainer scripts that
  pack, validate, and publish them. Published as GitHub releases on
  `Root50199/Uiscias`. The source of truth for available mods.

### Conventions

- The maintainer tooling lives in `scripts/src` and is **TypeScript**, run with
  `tsx` via npm scripts (`npm run pack`, `npm run check`, `npm run build-manifest`,
  etc.). Schemas/validation use **zod**; tests use **Vitest**.
- See `docs/architecture.md` for the technical design and `docs/packing.md` /
  `docs/roadmap.md` for the packing pipeline and product/domain context.

### Gotcha (agent-only): Windows drive-letter casing breaks Vitest

This affects the **AI agent's automated tool shell**, not the user. The user's
own bash (`cd /c/code/Uiscias`) and PowerShell shells canonicalize to uppercase
`C:` and run everything (`npm run check`, `npm test`) without issue.

The agent's tool shell sometimes starts with a **lowercase** drive cwd
(`c:\code\Uiscias`). With a lowercase `c:`, Vitest loads two copies of
`@vitest/runner` and every test fails during collection with
`TypeError: Cannot read properties of undefined (reading 'config')`.

Agent fix: prefix commands so the cwd canonicalizes to uppercase via the Git Bash
`/c/` mount (`~` also works, since it expands to `/c/Users/<you>`):

```bash
cd /c/code/Uiscias && npm test

# In an Orca worktree:
cd ~/orca/workspaces/Uiscias/<worktree> && npm test
```

`process.cwd()` should start with an uppercase `C:` (e.g. `C:\code\Uiscias`).
Typecheck/build are unaffected.

## Code Edits

Make changes to files with the Edit or Write tools, not Bash scripts (sed,
heredocs, Python), so every change shows in the turn diff. When a script is the
only practical option, such as a bulk mechanical change across many files, show
`git diff` afterward.

## Pull Requests

Give a pull request a short, human-readable title that describes the change,
such as `Move .cursor rules into CLAUDE.md`. Don't use a Conventional Commit
title (`feat: ...`, `fix(scope): ...`): CI rejects it, because with merge commits
GitHub copies the PR title into the merge commit, duplicating a branch commit in
the history and changelog. Commit messages still follow Conventional Commits.

## Coding Conventions

### Prefer arrow functions

Use arrow functions over the `function` keyword wherever possible — for command
handlers, callbacks, and module helpers. They're more concise and keep `this`
lexical.

```typescript
// ❌ BAD
function buildManifest(opts: BuildOptions) {
  /* ... */
}
function onEntry(file: string) {
  /* ... */
}

// ✅ GOOD
const buildManifest = (opts: BuildOptions) => {
  /* ... */
};
const onEntry = (file: string) => {
  /* ... */
};
```

Exceptions: type-level `function` overloads and cases that genuinely need
hoisting or a named `this` binding.

### Boolean naming

Name every boolean **variable**, **property**, and **parameter** with an
`is`, `has`, `should`, or `will` prefix so the name reads as a yes/no question.

| Prefix   | Use for                             | Examples                               |
| -------- | ----------------------------------- | -------------------------------------- |
| `is`     | Current state or condition          | `isReleased`, `isVariant`, `isStale`   |
| `has`    | Possession or presence of something | `hasVariants`, `hasData`, `hasChanged` |
| `should` | Recommended or conditional behavior | `shouldRepack`, `shouldSkip`           |
| `will`   | Expected future outcome             | `willBumpVersion`, `willCarryForward`  |

```typescript
// ❌ BAD
const released = entry.published === true;
type PackResult = { stale: boolean; skipped: boolean };

// ✅ GOOD
const isReleased = entry.published === true;
type PackResult = { isStale: boolean; isSkipped: boolean };
```

### Code organization

- Name things clearly; prefer full words over abbreviations.
- Keep modules focused — one main concern per file. Commands live in
  `scripts/src/commands`, reusable logic in `scripts/src/lib`, and data shapes in
  `scripts/src/schema`.
- Prefer `const`; reach for `let` only when reassignment is required.
- Validate external/untrusted data (file contents, config, manifests) with the
  **zod** schemas in `scripts/src/schema` rather than hand-rolled checks.
- Co-locate small helpers near their use; share cross-cutting logic via `lib`.
- Co-locate tests next to the code they cover (`foo.ts` → `foo.test.ts`).

## TypeScript Standards

### No `as` type assertions

Never use `as SomeType` to override the compiler — it silently lies about a
value's shape and defers crashes to runtime. Fix the type at its source instead.

`as const` is fine (it narrows/freezes, it doesn't override). `as unknown as T`
double-casts are banned too.

```typescript
// ❌ BAD — lying to the compiler
const config = JSON.parse(raw) as ModConfig;
const data = value as unknown as Manifest;

// ✅ GOOD — validate / narrow with zod, or type the source
const config = modConfigSchema.parse(JSON.parse(raw)); // returns ModConfig, throws on mismatch
if (typeof value === 'object' && value !== null && 'id' in value) {
  /* narrowed */
}

// ✅ GOOD — `as const` is allowed
const MODES = ['install', 'remove'] as const;
```

Prefer zod schemas, type guards (`instanceof`, `in`, `typeof`), and discriminated
unions over assertions. Reserve `as` only for genuinely unavoidable interop, and
add a comment explaining why.

### Prefer precise types over `any`

- Use `unknown` for untrusted input (parsed JSON/YAML, file contents), then
  narrow — ideally by passing it through a zod schema. Never use `any` to silence
  errors.
- Avoid non-null assertions (`value!`); guard explicitly instead.

```typescript
// ❌ BAD
const readEntry = (payload: any) => payload.id;

// ✅ GOOD
const readEntry = (payload: unknown): string => entrySchema.parse(payload).id;
```

### Explicit return types

Annotate an explicit return type on functions wherever possible — always on
exported/public functions, and on non-trivial local ones. It documents intent
and catches accidental changes to the return shape at the definition instead of
at some distant call site.

```typescript
// ❌ BAD — return type inferred
const loadConfig = async () => {
  /* ... */
};

// ✅ GOOD — explicit
const loadConfig = async (): Promise<ModConfig> => {
  /* ... */
};
```

Exception: trivial inline callbacks where the type is obvious (e.g.
`files.map((f) => f.name)`). Prefer letting zod infer schema types via
`z.infer<typeof schema>` rather than restating them by hand.

### General conventions

- Prefer `type`/`interface` and discriminated unions over loose object shapes.
- Use `readonly` and `const` by default; avoid mutation where practical.
- No `// @ts-ignore`; use `// @ts-expect-error` with a reason if truly needed.
