# Uiscias Architecture

This document describes **how the Uiscias mod repository builds, versions, and
publishes mods** from a technical standpoint. It covers the per-mod source
layout, the generated artifacts, the build scripts, the local hooks, and the
release automation that produces the catalog [Findias](https://github.com/tekashi-side/Findias)
consumes.

It is the Uiscias counterpart to Findias's `docs/architecture.md`. For the
_product_ context (what Findias is, how it installs mods, the `.it` naming
rules, and the game's folder structure) read those Findias docs first:

- `Findias/docs/project-overview.md` — what Findias does and the
  `uiscias<ModFileName>_<number>.it` naming convention.
- `Findias/docs/architecture.md` — Findias's engineering design, including the
  swappable `ModCatalogProvider` seam this repo's release feeds.
- `Findias/docs/game-structure.md` — how Mabinogi loads `.it` files from
  `appdata\package`.

For the phased build-out plan, see [`roadmap.md`](./roadmap.md).

## Goals and constraints

1. **Authoring is human; everything else is generated.** A mod author edits
   exactly one human file (`config.yaml`) and the mod's `data/` contents.
   Every other artifact (`config.json`, the packed `.it`, the release
   `manifestCatalog.json`) is produced by tooling.
2. **Idempotent and incremental.** Running the tooling when nothing has changed
   produces no diff. Running it after a change touches **only** the affected
   mod(s), never the whole repository. This matters because we expect hundreds
   of mods and packing is slow.
3. **No manual release steps.** Merging a `feat`/`fix` to `main` produces a
   GitHub release with all current `.it` assets and a `manifestCatalog.json`,
   with no human dragging files into the GitHub UI.
4. **Findias reads a manifest, not a file listing.** The release ships a single
   `manifestCatalog.json` that fully describes the catalog (metadata, variants,
   conflicts, freshness). Findias's future `ManifestCatalogProvider` reads it
   instead of scraping release asset names.
5. **No hosting cost.** GitHub Releases hosts the `.it` assets and the manifest
   that users/Findias actually download. The repo also commits the latest `.it`
   of each mod as a plain (non-LFS) source-controlled build artifact — see
   [Committing `.it` files](#committing-it-files).

## Repository layout

Every mod is a folder inside the top-level **`mods/`** directory (the rest of the
repo root holds tooling and config: `scripts/`, `docs/`, `package.json`,
`catalog.yaml`, etc.).
The location of `mods/` is defined in exactly one place — `MODS_DIR` /
`getModsRoot` in `scripts/src/lib/repo.ts` — so it can be moved again by editing
that constant alone. There are two mod shapes:

### Single mod (no variants)

```text
mods/AchievmentUnhide/
├─ config.yaml            # hand-edited source metadata
├─ config.json            # GENERATED, committed (metadata + usedFiles + sourceHash)
├─ README.md              # human description (+ images/)
├─ images/                # optional screenshots/gifs
├─ data/                  # raw game files this mod modifies (the pack input)
└─ build/
   ├─ uisciasAchievmentUnhide_00002.it   # GENERATED, committed (latest version only)
   └─ build.lock.json                    # GENERATED: { version, fileName, builtFromHash }
```

### Mod with variants

A variant set is a parent folder with **no `data/`** that holds two or more
variant subfolders. Each variant is a fully self-contained mod (its own
`data/`, `config.yaml`, `config.json`, `build/`). Variants of the same parent
are **mutually exclusive**: they modify the same files, so only one may be
installed at a time.

```text
mods/BriHpBars/                  # parent group folder (no data/)
├─ config.yaml                   # group-level metadata (modName, tags, etc.)
├─ config.json                   # GENERATED group config (hasVariants: true)
├─ BriHpBars1And2/               # a variant
│  ├─ config.yaml
│  ├─ config.json                # isVariant: true
│  ├─ data/
│  └─ build/
│     ├─ uisciasBriHpBars1And2_00001.it
│     └─ build.lock.json
└─ BriHpBars1And3/               # another variant
   ├─ config.yaml
   ├─ config.json
   ├─ data/
   └─ build/
      ├─ uisciasBriHpBars1And3_00001.it
      └─ build.lock.json
```

### Variant naming convention (required)

The parent folder and every variant folder **share the parent's prefix**. The
variant id is `<ParentPrefix><VariantSuffix>`. For example, the HP bars group
is `BriHpBars`, with variants `BriHpBars1And2` and `BriHpBars1And3` (the legacy
`HpBars` / `BriHpBar1And2` / `BriHpBar1And3` names are renamed to match). This
keeps grouping derivable from folder names and keeps each variant's `.it`
filename self-describing (`uisciasBriHpBars1And3_00001.it`).

Each variant's `modId` only needs to be **globally unique** (it is the identity
Findias keys on and the `<ModFileName>` segment of the `.it`). The parent's
`modId` is the `groupId`.

## The three artifact tiers

| Tier               | File                       | Authored by        | Committed          | Purpose                                                                                   |
| ------------------ | -------------------------- | ------------------ | ------------------ | ----------------------------------------------------------------------------------------- |
| Source             | `config.yaml`              | Human              | Yes                | The only hand-edited per-mod metadata.                                                    |
| Source             | `catalog.yaml` (repo root) | Human              | Yes                | Catalog-level metadata (game versions) folded into the manifest's `metadata` block.       |
| Source             | `data/`                    | Human              | Yes                | Raw game files; the pack input.                                                           |
| Generated (config) | `config.json`              | `generate-configs` | Yes                | Normalized metadata + `usedFiles` + `sourceHash`. The aggregation input for the manifest. |
| Generated (binary) | `build/uiscias<id>_<n>.it` | `pack`             | Yes (plain git)    | The packed mod. Latest version only.                                                      |
| Generated (state)  | `build/build.lock.json`    | `pack`             | Yes                | Records the version and the source hash the committed `.it` was built from.               |
| Release            | `manifestCatalog.json`     | release workflow   | Release asset only | The full catalog Findias reads.                                                           |
| Release            | `uiscias<id>_<n>.it`       | release workflow   | Release asset only | Copies of each mod's latest `.it`.                                                        |

## Data model and schemas

All shapes are validated with **zod**. Because Uiscias and Findias are separate
repos, the schema is **copied** into both for now (a shared `@uiscias/schema`
package is a later option). The schema is the single source of truth; TypeScript
types are derived with `z.infer`.

### `config.yaml` (hand-edited)

```yaml
modId: AchievmentUnhide # MUST equal the folder name
modName: Achievment Unhide # human-readable display name
modAuthor: Root50199
# modAdditionalCredits: # optional credits
updateType: volatile # one of: stable | volatile
# recentUpdateNotes: # optional human note (defaults to "n/a")
findiasTags: # OPTIONAL subset of the allowed tag set (see below)
  - UI
  - QoL
```

For a variant **parent** folder, `config.yaml` carries the group-level
`modName`, `findiasTags`, and credits; it has no `usedFiles` of its own.

`findiasTags` is **optional** and defaults to `[]` (many mods legitimately have
none). Allowed values: `Combat`, `QoL`, `UI`, `Bri Leith`, `Arcana`,
`Lag Helper`, `Fx`, `Zoom`, `FoV`, `Visual Clarity`. Unknown tags fail
validation.

`updateType` must be exactly `stable` or `volatile`.

### `config.json` (generated, committed)

```json
{
  "modId": "AchievmentUnhide",
  "modName": "Achievment Unhide",
  "modAuthor": "Root50199",
  "modAdditionalCredits": "None",
  "updateType": "volatile",
  "findiasTags": ["UI", "QoL"],
  "recentUpdateNotes": "n/a",
  "isVariant": false,
  "hasVariants": false,
  "usedFiles": ["data/db/AchievementTable.xml"],
  "sourceHash": "sha256-<hex>"
}
```

- Keys are emitted in a **fixed order** and `usedFiles` is **sorted**, so an
  unchanged mod regenerates byte-identically.
- `usedFiles` is every file under the mod's `data/`, repo-relative, using `/`
  separators. It is the data Findias uses to detect cross-mod file conflicts.
- `sourceHash` is a hash over the mod's `data/` contents (file paths + bytes) —
  the pack input. It is the change signal for packing. Metadata-only edits
  (tags, credits) deliberately do **not** change it, so they never force a
  needless repack/version bump; they still update `config.json` and flow to the
  manifest. A variant-parent (no `data/`) hashes to the empty digest.

### `build/build.lock.json` (generated)

```json
{
  "version": 2,
  "fileName": "uisciasAchievmentUnhide_00002.it",
  "builtFromHash": "sha256-<hex>"
}
```

Records which `sourceHash` the committed `.it` was built from. The packer
compares `config.json.sourceHash` against `build.lock.json.builtFromHash` to
decide whether a repack + version bump is required.

### `version-ledger.json` (generated, committed — repo root)

Illustrative shape only (dummy ids); the committed file mirrors the real mods'
highest-ever versions:

```json
{
  "SomeModId": 3,
  "SomeVariantId": 12
}
```

A single repo-root file mapping each **modId → the highest version ever
assigned** to it. It is the durable memory that keeps versions **monotonic**: a
mod's version is otherwise derived only from its `build.lock.json` / committed
`.it`, so wiping the lock (or the whole `build/` folder, or renaming a folder so
a fresh id starts over) would reset the counter to 1 and let a new, different
build **reuse an already-published number**. Findias compares the installed
version against the catalog version, so a reused number is invisible to it — the
user is never prompted to update off a stale file.

Rules:

- `pack` reads the ledger once, **floors** every bump against it
  (`nextVersion = max(lock, newestIt, ledgerFloor) + 1`), records the resulting
  version (keeping the max), and writes the file once per run. It is staged
  alongside the `.it`/lock under `--stage`.
- Never decremented; entries are never removed (a retired modId keeps its floor
  so nothing can reclaim its numbers).
- Managed by the schema/lib in `scripts/src/schema/versionLedger.ts` and
  `scripts/src/lib/versionLedger.ts`. `check` **fails** (CI-blocking) when a
  `build.lock.json` version is **below** its ledger floor — a regression that
  would re-ship an already-published number. The error names the exact fix
  (`npm run pack -- --mods <id> --force`, then commit the new `.it`, lock, and
  ledger).
- This closes the same-modId half of the version-collision problem. A true
  **modId rename** (old id → new id) is a separate concern handled by
  Findias-side `replaces` migration, not the ledger.

### `manifestCatalog.json` (release asset)

The manifest is an object with a `metadata` block and a `modList` of **groups**.
Every entry in `modList` is a group, so Findias has a single code path: a
non-variant mod is simply a group with one variant.

```json
{
  "metadata": {
    "schemaVersion": 1,
    "currentGameVersion": "1.2.4",
    "supportedGameVersion": "1.2.3",
    "generatedAt": "2026-06-27T07:45:00.000Z"
  },
  "modList": [
    {
      "groupId": "AchievmentUnhide",
      "modName": "Achievment Unhide",
      "findiasTags": ["UI", "QoL"],
      "hasVariants": false,
      "mutuallyExclusive": false,
      "variants": [
        {
          "modId": "AchievmentUnhide",
          "modName": "Achievment Unhide",
          "fileName": "uisciasAchievmentUnhide_00002.it",
          "version": 2,
          "size": 20840,
          "downloadCount": 60,
          "updateType": "volatile",
          "usedFiles": ["data/db/AchievementTable.xml"],
          "modAuthor": "Root50199",
          "modAdditionalCredits": "None",
          "recentUpdateNotes": "n/a"
        }
      ]
    },
    {
      "groupId": "BriHpBars",
      "modName": "Bri Hp Bars",
      "findiasTags": ["Combat", "UI", "QoL", "Bri Leith"],
      "hasVariants": true,
      "mutuallyExclusive": true,
      "variants": [
        {
          "modId": "BriHpBars1And2",
          "modName": "Bri Hp Bars 1 And 2",
          "fileName": "uisciasBriHpBars1And2_00001.it",
          "version": 1,
          "size": 8624,
          "downloadCount": 45,
          "updateType": "volatile",
          "usedFiles": ["data/db/Race.xml"],
          "modAuthor": "Root50199",
          "modAdditionalCredits": "None",
          "recentUpdateNotes": "n/a"
        },
        {
          "modId": "BriHpBars1And3",
          "modName": "Bri Hp Bars 1 And 3",
          "fileName": "uisciasBriHpBars1And3_00001.it",
          "version": 1,
          "size": 8624,
          "downloadCount": 38,
          "updateType": "volatile",
          "usedFiles": ["data/db/Race.xml"],
          "modAuthor": "Root50199",
          "modAdditionalCredits": "None",
          "recentUpdateNotes": "n/a"
        }
      ]
    }
  ]
}
```

Design notes:

- The **`metadata`** block carries catalog-wide fields. `currentGameVersion`
  and `supportedGameVersion` are hand-authored in the repo-root `catalog.yaml`
  (see below); `schemaVersion` is a build-tooling constant
  (`MANIFEST_SCHEMA_VERSION`) that lets a consumer detect an incompatible
  format; `generatedAt` is stamped by `build-manifest` at release time. The
  block is open to additional top-level fields later without disturbing
  `modList`.
- Each **variant** carries the real `modId`, `fileName`, and `version` so
  Findias can resolve and download the correct asset (this maps to its
  `CatalogVariant`). It is a bug to share one `modId` across variants.
- `downloadCount` is the variant's **lifetime** downloads — the sum of the
  GitHub `download_count` of every `uiscias<modId>_<n>.it` asset that variant
  has ever shipped, across all stable releases (drafts and prereleases are
  excluded). It is always present; a normal `build-manifest` run (no
  `--with-downloads`) emits `0`, and the nightly refresh replaces it with the
  real total. See [Download counts](#download-counts).
- `mutuallyExclusive: true` tells Findias to render a "pick one" selector for a
  variant group and prevent installing two variants at once (they touch the
  same `usedFiles`); Findias **auto-switches** — installing one removes the
  previously-installed sibling.
- `usedFiles` enables **cross-mod conflict detection**: Findias prevents two
  **enabled** mods from different groups from modifying the same file, disabling
  the conflicting action and naming the blocker.
- `updateType` is the per-mod **freshness** signal (static: how likely the mod
  breaks on a game patch). The `metadata` block adds a **catalog-wide** version
  signal: `supportedGameVersion` (the client version the catalog is verified
  against) vs. `currentGameVersion` (the latest known client version), which
  Findias can compare to the running client. A finer-grained, **per-variant**
  `lastVerifiedGameVersion` remains **deferred future work** (see
  [Deferred / future work](#deferred--future-work)).

### `catalog.yaml` (hand-edited, repo root)

The catalog-level counterpart to each mod's `config.yaml`: the only hand-edited
metadata that is not per-mod. It lives at the repository root and feeds the
manifest's `metadata` block.

```yaml
currentGameVersion: '1.2.4' # latest known client version
supportedGameVersion: '1.2.3' # client version the catalog is verified for
```

`build-manifest` reads + validates it (`catalogConfigSchema`), then emits these
fields into `metadata` alongside the generated `schemaVersion` and
`generatedAt`. It is **not** part of the per-mod drift check (`npm run check`),
which only validates `config.json`/hashes.

## Tooling layout (where the build code lives)

The build tooling is **Node/TypeScript** and lives under `scripts/`. The packer
binary and its single template `.it` live in `scripts/mabi-patcher/`.

```text
scripts/
├─ src/                         # Node/TS tooling
│  ├─ schema/                   # zod schemas + z.infer types (copied to Findias)
│  │  ├─ tags.ts                # findiasTags + updateType enums
│  │  ├─ configYaml.ts
│  │  ├─ configJson.ts
│  │  ├─ buildLock.ts
│  │  ├─ manifestCatalog.ts
│  │  └─ index.ts               # barrel export
│  ├─ lib/                      # shared helpers
│  │  ├─ repo.ts                # repo root + MODS_DIR/getModsRoot + exclusions
│  │  ├─ mods.ts                # discover mod/variant folders; group detection
│  │  ├─ scope.ts               # --all/--changed/--mods/--staged/--stage parsing
│  │  ├─ downloads.ts           # GitHub release-asset download_count → per-modId totals
│  │  ├─ hash.ts                # sourceHash over data/ (CRLF→LF normalized)
│  │  ├─ io.ts                  # BOM-safe text/JSON/YAML I/O + Prettier formatting
│  │  ├─ git.ts                 # git diff + git add helpers (for --stage)
│  │  ├─ config.ts              # load yaml / build + read config.json + build.lock
│  │  ├─ humanize.ts            # camelCase modId → display name
│  │  ├─ itFile.ts              # MANAGED_PREFIX + .it name build/parse/list/prune
│  │  ├─ packer.ts              # mabi-patcher.exe wrapper (template / --salts)
│  │  └─ term.ts                # picocolors semantic color helpers
│  ├─ commands/
│  │  ├─ list.ts                # print discovered mod/group/variant tree
│  │  ├─ changed.ts             # print mods affected by a git scope
│  │  ├─ newMod.ts              # scaffold a new mod folder
│  │  ├─ generateConfigs.ts
│  │  ├─ pack.ts
│  │  ├─ buildManifest.ts       # release aggregation → manifestCatalog.json (+ --assets/--with-downloads)
│  │  └─ check.ts               # CI drift check (hash-only, no packing)
│  └─ index.ts                  # CLI entry (commander: subcommands + scope flags)
└─ mabi-patcher/
   ├─ mabi-patcher.exe          # the packer CLI
   ├─ data_#####.it             # the ONE template (latest official game archive)
   ├─ packData.bat              # hand-run pack of a single data/ folder
   └─ MABI-PATCHER-README.md    # upstream mabi-patcher docs (CLI flags, pack rules)
```

Generated artifacts do **not** live under `scripts/`; they live next to each mod
(`<mod>/config.json`, `<mod>/build/`) as shown in
[Repository layout](#repository-layout). The release-only `manifestCatalog.json`
is produced into the CI workspace and uploaded as a release asset (never
committed).

### CLI parsing & output

The CLI entry (`index.ts`) is built on **commander**: each subcommand declares
its own options (with a shared `withScope` helper for `--all`/`--changed`/
`--staged`/`--base`/`--mods`/`--stage`), so `--help` is generated from the
definitions (no drift), unknown flags error, and option values are validated.
Terminal output uses **picocolors** via `lib/term.ts` (semantic `ok`/`warn`/
`err`/`dim` + glyphs). picocolors auto-detects TTY / `NO_COLOR` / `FORCE_COLOR`,
so commands are colored in a real terminal and on CI runners but degrade to
plain text when piped (e.g. the non-interactive `pre-commit` hook).

### What counts as a mod (discovery & exclusions)

Mod discovery (`lib/mods.ts`) scans the `mods/` directory (resolved via
`getModsRoot`) and treats every folder there as a mod unless it is excluded in
`lib/repo.ts`:

- **`NON_MOD_DIRS`** — non-mod folder names to skip if they ever appear under
  `mods/` (defensive; e.g. `node_modules`). Dot-folders (`.github`, `.husky`,
  `.git`, …) are skipped by the leading-dot rule.
- **`EXCLUDED_MOD_IDS`** — mod-shaped folders to ignore anyway, currently
  `NewModTemplate` (scaffolding, never built or shipped). Add future templates or
  experimental folders here.

Because discovery is confined to `mods/`, repo-root tooling folders (`scripts/`,
`docs/`, config files) are never mistaken for mods.

Excluded folders are skipped by `generate-configs`, `pack`, `check`, and
`build-manifest`, so a template can keep example artifacts without entering the
drift check or any release.

### npm scripts

| Script                    | Runs                                                     |
| ------------------------- | -------------------------------------------------------- |
| `generate-configs`        | regenerate `config.json` (`--all`/`--changed`/`--mods`)  |
| `pack`                    | pack changed mods into `build/`                          |
| `build-manifest`          | manifest aggregator (CI; `--assets`, `--with-downloads`) |
| `check`                   | CI drift check (hash-only; no packing)                   |
| `new-mod`                 | scaffold a new mod folder                                |
| `new-mod-variant`         | scaffold a variant group (parent + two stub variants)    |
| `mods`                    | list discovered mods/groups/variants                     |
| `changed`                 | list mods affected by a git scope                        |
| `typecheck`               | `tsc --noEmit` over the tooling                          |
| `format` / `format:check` | Prettier write / check (repo-wide; `.prettierignore`)    |
| `lint:md`                 | markdownlint on scoped README + docs paths (see above)   |
| `pre-commit`              | the Git hook's staged steps, in order (`pre-commit:*`)   |

### VS Code tasks and WIP publishing

Use **Terminal > Run Task** (or **Tasks: Run Task** in the Command Palette).
The checked-in [tasks configuration](../.vscode/tasks.json) uses category labels:
**New mod**, **Pre-commit**, **Validate**, and **Commit**. Every task except
**Commit** is an npm task that names a script in `package.json`, so the tasks
never repeat a command line that could drift. The **Pre-commit** tasks call the
same `pre-commit` / `pre-commit:*` scripts the Git hook runs: **Pre-commit: Run
ALL steps (same as the git commit hook)** runs `npm run pre-commit`, exactly what
the hook runs on `git commit` (its five steps in order), and each step is also
available on its own. CI doesn't run these tasks; it runs its own checks (see
`.github/workflows/ci.yml`). These tasks
can format, regenerate, pack and stage files, just like the hook. VS Code's
built-in task picker uses labels, not custom nested folders; the NPM Scripts
view still displays the flat package scripts.

**Commit: Publish WIP (stage ALL, commit, PR, wait for CI, merge)** runs:

```bash
npx tsx scripts/src/index.ts publish-wip
# Non-interactive message input:
npx tsx scripts/src/index.ts publish-wip --message "fix: update talent window"
```

This intentionally stages **all tracked and untracked, non-ignored changes**.
Review the displayed status and enter a one-line Conventional Commit message;
blank input cancels. The helper requires branch `wip`, `origin` pointing to this
repository, enabled Husky hooks, and authenticated `gh`. It commits normally
(including formatting/config/packing hooks and the Copilot co-author trailer),
then pushes without force, creates or reuses the open `wip` to `main` PR, and
waits for CI. New PR titles are plain descriptions derived from the last commit.

The `format`, `validate`, `test`, and `commits` checks must all succeed, and all
other reported checks must finish without failure. Missing checks never count
as success. Failures or a one-hour timeout stop the helper and leave the commit
and PR available for inspection/retry. A clean WIP branch resumes publishing
without making an empty commit. Keep the task running until it finishes; this
is a client-side wait-and-merge flow, not a persistent GitHub auto-merge request.

After checks pass, the helper requests a **merge commit**, pinned to the exact
checked PR head. It never uses admin bypass, force-pushes, resets, or checks out
`main`. Branch protection/review requirements still apply and may reject the
merge. Local `wip` is retained; GitHub's repository settings control remote
branch deletion. Merging may trigger the existing release automation.

## Build scripts

The maintainer scripts are **Node/TypeScript**, non-interactive, and selectable
by scope:
`--all`, `--changed` (diff vs. a git ref), or `--mods <id,id,...>`.

### `generate-configs`

1. Determine the target mod set (`--changed` uses `git diff --name-only` mapped
   to mod folders).
2. For each target: load and **validate** `config.yaml` against the schema
   (fail on unknown tags, bad `updateType`, `modId` ≠ folder name, missing
   required fields).
3. Scan `data/` → `usedFiles` (sorted, `/`-separated, repo-relative).
4. Compute `sourceHash` over the mod's `data/` contents (the pack input).
5. Set `isVariant` / `hasVariants` from folder shape.
6. Emit `config.json` with fixed key order. Unchanged input → identical output.

### `pack`

1. Determine the target mod set (same scoping options).
2. For each target with a `data/`: compare `config.json.sourceHash` to
   `build/build.lock.json.builtFromHash`.
   - Equal → **skip** (no repack, no bump).
   - Missing/different → run `mabi-patcher.exe` against `data/` (template mode
     by default, `--salts` to use the hardcoded salts), increment the
     version (**floored against `version-ledger.json`** so it can never reuse a
     number this modId has already published), write `build/uiscias<id>_<nextN>.it`,
     delete the previous `.it` (commit-latest-only), and update `build.lock.json`.
   - Every branch records the resulting version into `version-ledger.json`
     (monotonic max), written once per run. See
     [`version-ledger.json`](#version-ledgerjson-generated-committed--repo-root).
3. Because packer output is **not byte-deterministic**, the bump decision is
   driven entirely by `sourceHash`, never by comparing packed bytes. Swapping
   the template `.it` does not change any `sourceHash`, so it repacks nothing
   on its own.

> **Critical packer constraint:** the `.it` header key is derived from the output
> filename, so a packed file must be written with its **final** name and never
> renamed (copying is fine only if the basename is unchanged) — renaming bricks
> the mod in-game. The full list of packer do's/don'ts lives in
> [`packing.md`](./packing.md).

> "Keep last 3 versions": only the **latest** `.it` is committed per mod. Older
> versions are retained by **release history** (each release is an immutable
> snapshot), which satisfies the retention goal without binary churn in git.

> `README.md` is **hand-edited**, not generated (there is no reliable
> source to generate it from). Mod READMEs, `docs/**/*.md`, and the root
> `README.md` are linted via `markdownlint-cli2` (see
> [Markdown linting](#markdown-linting-readme--docs)); `images/` folders may
> still hold screenshots even though READMEs no longer embed them.

## Local hooks (Git / Husky)

Both config generation **and** packing are automated on commit so a maintainer
never has to remember to run them. Because the work is scoped to the **changed**
mods (typically one), the per-commit cost stays small; the slow path only
appears on bulk changes, which can instead use the explicit `npm run`
all-mods commands.

- **`pre-commit`**: `.husky/pre-commit` runs `npm run pre-commit`. That npm
  script chains the `pre-commit:*` scripts in `package.json`, which is the one
  place the steps and their order are defined. The VS Code tasks call the same
  scripts (see [VS Code tasks](#vs-code-tasks-and-wip-publishing)). For
  staged/changed mods, in order:
  1. `pre-commit:format`: run prettier + markdownlint on the staged files (via
     `lint-staged`; see [Markdown linting](#markdown-linting-readme--docs)),
  2. `pre-commit:configs`: validate `config.yaml` against the schema (fail the
     commit on errors), run `generate-configs` (refresh `config.json` +
     `sourceHash`), and `git add` the regenerated `config.json`,
  3. `pre-commit:pack`: `pack` the changed mods (repack only when `sourceHash`
     differs from `build.lock.json`), writing and `git add`-ing the new `.it` +
     `build.lock.json` so they land in the same commit,
  4. `pre-commit:verify-configs`: re-run `generate-configs --check` as a guard.
     It passes trivially in this order; it exists so a future reordering, or a
     new step that rewrites files, fails locally instead of in CI,
  5. `pre-commit:check-case`: fail if a working-tree file's case differs from
     git's tracked name. On this case-insensitive filesystem that silently
     drifts `config.json`, and it would otherwise only fail on case-sensitive
     CI.

  Each maintainer is on Windows with `mabi-patcher.exe` available locally (see
  the environment rules), so packing in the hook is viable.

- **The formatters must run first.** `generate-configs` captures `README.md` into
  `config.json.readme`, so if prettier reformats the README afterwards the
  committed file and its embedded copy disagree forever and CI's `npm run check`
  fails. This bit us once: a lone trailing space mid-README (which `.trim()` does
  not catch) shipped inside `config.json` while the README itself was cleaned.
  `readReadme` now also normalizes the text with prettier before embedding it, so
  the invariant holds even for a `--no-verify` commit; step 4 catches any future
  reordering locally instead of in CI.
- The same operations are also available as explicit, all-mods npm commands
  (`npm run generate-configs`, `npm run pack`) for bulk rebuilds or recovery.

### Markdown linting (README + docs)

Hand-edited markdown is validated with **markdownlint-cli2**, configured in
[`.markdownlint-cli2.yaml`](../.markdownlint-cli2.yaml). The config extends
`markdownlint/style/prettier` so content rules (headings, structure) are
enforced without fighting Prettier on formatting.

**Scoped paths** (everything else — notably `CHANGELOG.md` — is out of scope):

- `mods/**/README.md`
- `docs/**/*.md`
- `README.md` (repo root)

**Where it runs:**

| Trigger                      | What happens                                                                                             |
| ---------------------------- | -------------------------------------------------------------------------------------------------------- |
| `pre-commit` (`lint-staged`) | On staged scoped files, **before** config generation: Prettier `--write`, then `markdownlint-cli2 --fix` |
| CI `format` job              | `npm run format:check` (Prettier) then `npm run lint:md` (markdownlint, no `--fix`)                      |
| Local                        | `npm run lint:md`; `npm run format` for Prettier                                                         |

`new-mod` scaffolds a README that already matches the expected three-section
shape (`## What it does` / `### How it's made`). Image markdown is not used in
mod READMEs; optional assets may still live under each mod's `images/` folder.

### Why `pre-commit` and not `pre-push`

The packed `.it` + `build.lock.json` must land **in the same commit** as the
source change (that is what makes the "glob the newest `.it` from the tree"
release model correct). `pre-commit` runs before the commit is created, so the
hook can `git add` the freshly packed files into it. `pre-push` runs _after_
commits exist, so packing there would either require amending/creating a commit
mid-push (fragile) or push source without its `.it` (breaks the invariant) — so
it is not used.

### Changing the trigger later (and the CI drift check)

The packing **logic** (`npm run pack`) is decoupled from its **trigger** (the
one-line `pre-commit:pack` script in `package.json`, which the hook runs), so
where it runs is cheap to change. If
per-commit packing ever proves too slow, the fallback is to remove packing from
`pre-commit` and have maintainers run `npm run pack` manually — backed by a
**CI drift check** so "manual" never means "forgotten":

- A workflow step (on **`ubuntu-latest`**, no `.exe`) recomputes every mod's
  `sourceHash` and re-runs `generate-configs` in `--check` mode, then fails the
  PR if any committed `config.json` is stale **or** any `build.lock.json`'s
  `builtFromHash` no longer matches its mod's current `sourceHash` (i.e. someone
  changed `data/` but didn't repack).
- This enforces "configs + packing are not optional" via CI, decoupling _that_
  the work is done from _when/where_ it is done. It validates hashes only — it
  never packs — so it stays fast and Windows-free.

The CI drift check is valuable to add even while packing stays in `pre-commit`,
as a backstop against `--no-verify` commits and hook misconfiguration.

## Committing `.it` files

Packed `.it` files are committed to git **as plain files** (no Git LFS), one —
the latest version — per mod's `build/` folder. This is intentional:

- The release workflow can simply **glob the newest `.it` from the tree**, which
  is what makes carry-forward automatic (unchanged mods keep their committed
  `.it`).
- It keeps the toolchain dependency-free (no `git-lfs` install for
  contributors) and avoids GitHub's LFS storage/bandwidth quotas, which would
  cut against the project's no-cost goal.

What users/Findias download are **GitHub Release assets** served from a CDN —
entirely separate from the committed copies — so the in-repo `.it` files are
purely source-controlled build artifacts.

Trade-off: plain git retains every past `.it` revision in history, so the
repository's history will grow over time. Given the files are mostly small and
only the latest is kept in the working tree, this is acceptable. If history size
ever becomes a problem, migrating `.it` to Git LFS (or a history rewrite) is a
future optimization — it does not change any other part of this design.

## Line endings & hash parity

Maintainers are on Windows (often `core.autocrlf=true`) while CI runs on Linux,
so the same source could otherwise differ by `CRLF` vs `LF`. Two measures keep
the generated artifacts and the drift check **byte-identical across platforms**:

- **`.gitattributes`** marks text as `text=auto eol=lf` (so committed
  `config.json`/`config.yaml` match Prettier's `endOfLine: lf`) and marks `.it`
  and game assets (`.dds`, `.pmg`, …) as `binary` so they are never normalized.
- **`sourceHash` normalizes line endings before hashing:** `lib/hash.ts` detects
  text vs binary (NUL-byte check) and converts `CRLF`→`LF` for text files before
  computing the digest. A Windows working tree and a Linux CI checkout therefore
  produce the **same** `sourceHash`, so the drift check never trips on line
  endings alone.

Practically, a maintainer authors files normally — no special steps. A fresh
clone after these settings lands picks up LF in the working tree automatically;
existing clones may show a one-time renormalization, which Prettier/`.gitattributes`
resolve.

## Release automation

Triggered on merges to `main` that include `feat`/`fix` (Conventional Commits).

- **Versioning + release creation:** **release-please** (release-type **`node`**,
  so `package.json` `version` is the single source of truth; baseline tracked in
  `.release-please-manifest.json`) reads commit messages, decides the repo
  version bump, opens/merges a release PR, tags, and creates the GitHub release.
- **Asset assembly (a workflow step, `ubuntu-latest`):** driven by the tooling
  (`npm run build-manifest -- --out manifestCatalog.json --assets release-assets
--with-downloads`) rather than a raw glob, so the mod-discovery rules (template
  exclusions, variant grouping) apply automatically. `--with-downloads` bakes
  current lifetime download totals into the manifest (see
  [Download counts](#download-counts)):
  1. For every shipped mod, read `build/build.lock.json` to find its single
     latest `.it` (this _is_ the current version, so unchanged mods carry forward
     automatically — no need to fetch the previous release) and copy it into
     `release-assets/`.
  2. Aggregate every committed `config.json` into `manifestCatalog.json`,
     grouping variants and stamping each variant's `size` from its `.it` file.
  3. Upload everything in `release-assets/` (all `.it` + `manifestCatalog.json`)
     to the release. A **drift check** (`npm run check`) runs first so a release
     can never ship stale generated files.

Because packing happens locally and the assembly is pure file/JSON work, the
release job runs on **`ubuntu-latest`** (no Windows runner, no `.exe` in CI).
The packer template and salts therefore stay local and are not CI secrets. (GitHub
`windows-latest` runners _can_ execute arbitrary `.exe`, so moving packing into
CI later is possible — it is simply not needed by this design.)

### Prereleases

A release can be flagged a GitHub **prerelease** via the `prerelease` label,
but the label is applied to the **feature** PR (the `feat`/`fix` PR that
triggers the release), not the release PR itself:

- release-please's release PR is armed for GitHub native auto-merge and lands
  as soon as CI is green — often within minutes — leaving no realistic window
  for a human to label it by hand.
- Instead, a workflow step in the `release-please` job reads the labels off
  the just-merged feature PR (the same "PR behind this commit" lookup the
  final `prerelease` job uses) and forwards `prerelease` onto the open release
  PR, before auto-merge is armed. From there the existing `prerelease` job
  sees the label on the release PR at merge time and runs
  `gh release edit ... --prerelease`, same as before.
- The label is **sticky for the whole release cycle**: if _any_ PR that
  contributes to an open release PR is labeled `prerelease`, the propagation
  step re-applies the label every time that PR (or a later one) merges, so the
  eventual release ships as a prerelease. To promote it back to a full
  release, remove the label from the release PR directly — the final job only
  looks at the release PR's labels at merge time, so a direct edit there still
  wins.
- **Only label PRs that actually cut a release** (i.e. carry a `feat`/`fix`
  commit). Labeling a `chore`-only PR either does nothing (no release PR is
  open, so the propagation step has nothing to label) or attaches prerelease
  intent to whatever release PR happens to be open — the only way to hit the
  narrow race where the label lands after that PR's auto-merge has already
  fired.
- Prereleases are excluded from lifetime download totals; see
  [Download counts](#download-counts).

### Carry-forward example

Release `1.0.0` ships:

```text
uisciasModExampleFoo_00001.it
uisciasModExampleBar_00001.it
```

A change to `ModExampleFoo` only: `pack` bumps Foo to `_00002` (Bar untouched).
The next release globs the tree and ships:

```text
uisciasModExampleFoo_00002.it   # new
uisciasModExampleBar_00001.it   # carried forward unchanged
```

## Download counts

Findias shows a **lifetime download total** per variant (and, for a non-variant
mod, that single variant's total is the mod's total). The count is computed here
in Uiscias's CI and baked into the manifest, so Findias pays **zero** runtime
cost and makes **no** extra API calls — it just reads `downloadCount` off each
variant.

### Where the number comes from

GitHub tracks a `download_count` per **release asset** in real time. Every
shipped mod asset is named `uiscias<modId>_<version>.it` (older releases used
`Uiscias<modId>_<version>.it`; the prefix is matched case-insensitively, so both
count toward the same `modId`), so summing the
`download_count` of every asset that shares a `modId`, across every release,
yields that variant's lifetime total. `scripts/src/lib/downloads.ts` does this:

- `fetchDownloadCounts()` pages through the repo's releases via the authenticated
  GitHub API (5,000 req/hr; only the release **list** is fetched — asset bytes are
  never downloaded), then delegates to…
- `sumDownloadsByModId()`, a pure function that parses each asset name with
  `parseItName` (the `uiscias<modId>_<n>.it` grammar from `itFile.ts`) and accumulates a `modId -> total` map. It
  **skips draft and prerelease releases** (a count should reflect what real users
  download on the stable channel, not opt-in dev builds) and ignores any asset
  that isn't a managed `.it` (e.g. `manifestCatalog.json`). The GitHub payload is
  untrusted, so it is zod-validated and anything malformed is skipped rather than
  trusted.

`build-manifest` merges the map into each variant. **`--with-downloads`** is
opt-in: without it (local/dev builds) every `downloadCount` is emitted as `0` so
builds stay offline, token-free, fast, and deterministic; with it (CI) real
totals are populated. A `modId` present in the tree but never released yet simply
gets `0`; downloads recorded under a legacy asset name that no longer matches the
grammar are not carried over (the count effectively restarts under the current
naming convention).

### Two workflows populate it

1. **Release** (`release.yml`) passes `--with-downloads` (with `GITHUB_TOKEN`), so
   every freshly published release ships a manifest with counts current **as of
   release time**.
2. **Nightly refresh** (`refresh-downloads.yml`) keeps that number fresh between
   releases, since downloads keep accruing after a release is cut.

### The nightly refresh cron job

`refresh-downloads.yml` runs on a schedule and can also be triggered manually
(`workflow_dispatch`):

- **Schedule:** `cron: '0 12 * * *'` — 12:00 UTC daily, which is **4am PST**
  (5am PDT). GitHub cron is always UTC and does **not** observe DST, so the
  local wall-clock time shifts by an hour between standard and daylight time;
  that is acceptable for a nightly refresh.
- **Concurrency:** grouped as `refresh-downloads` with `cancel-in-progress`, so
  two runs never race to clobber the same release asset.
- **Steps:**
  1. Resolve the **latest published** release tag with `gh release view`
     (excludes drafts/prereleases) — the exact release Findias reads.
  2. **Check out that tag** so `build-manifest` reads the same committed
     `build.lock`/`.it` artifacts that shipped, guaranteeing the rebuilt
     manifest's mod/version content is byte-identical to the released one.
  3. Run `build-manifest --with-downloads --ref <tag>` to regenerate
     `manifestCatalog.json` with fresh counts. Only `downloadCount` and
     `generatedAt` change versus the shipped manifest.
  4. Re-upload the manifest to the release with `gh release upload --clobber`.
     Overwriting the asset changes the release feed's ETag, so Findias clients
     pick up the new counts on their next launch/refresh.

Because the refresh rewrites only a single release asset (never a commit or a
tag) and reads pinned artifacts, it cannot drift the catalog's actual mod
content — it is a safe, idempotent metadata update. It needs only
`contents: write` and the default `GITHUB_TOKEN`; no external service, database,
or key-value store is involved, keeping the no-cost goal intact.

## Findias integration (consumer side)

Findias consumes this via its `ManifestCatalogProvider` (now **implemented**; see
Findias `architecture.md`). The confirmed consumer contract:

1. Read the latest release's `manifestCatalog.json` asset; validate with the
   **copied** zod schema. The artifact is `{ metadata, modList }`, so Findias
   reads `modList` for the groups and `metadata` for catalog-wide info. Findias's
   copy parses **leniently** — `findiasTags` as `string[]` (open, not the closed
   enum), `updateType` with a `volatile` fallback, and passthrough `metadata` — so
   an older Findias can still read a newer manifest. A `MANIFEST_SCHEMA_VERSION`
   guard rejects a manifest whose `metadata.schemaVersion` is too new.
2. Findias keeps the **grouped** shape (`{ metadata, groups }`) end-to-end rather
   than flattening — there is a single catalog source — preserving `groupId` /
   `mutuallyExclusive` / `variants` directly for the UI. The `usedFiles` arrays
   drive cross-mod conflict prevention, and each variant's `downloadCount` is
   surfaced in the mod list and detail views.
3. UI: variant "pick one" selector per group (auto-switch on install); cross-group
   `usedFiles` conflict prevention that disables enabling actions and names the
   blocking mod; a catalog-wide freshness banner from
   `metadata.supportedGameVersion` vs `metadata.currentGameVersion`, with the
   per-mod `updateType` (stable/volatile) indicator surfaced only while that banner
   is active. (The deferred per-variant verified-version signal can refine this
   later.) A persisted "include prereleases" toggle controls release selection.

## Open items

- **First live release not yet run.** The release workflow, `release-please`
  config, asset assembly, and drift check are in place but have only been
  verified locally — the end-to-end GitHub release + carry-forward will first
  exercise on a real `feat`/`fix` merge to `main`. Note the
  `.release-please-manifest.json` baseline is `1.0.0`, so the first automated
  release bumps from there (e.g. `1.0.1`/`1.1.0`); to make the _first_ tag itself
  `1.0.0`, add a one-time `release-as: 1.0.0` (or lower the baseline).
- **Phase 6 (Findias consumer) implemented:** the schema is copied into Findias
  and `ManifestCatalogProvider` + the variant/conflict/freshness UI are built. The
  one remaining step is exercising it against a real GitHub release.
- Decide later whether to publish the shared schema as `@uiscias/schema` instead
  of copying it into both repos.

## Deferred / future work

These are intentionally out of scope for the initial build-out:

- **Per-variant client-version freshness.** A catalog-wide signal already
  ships: `metadata.supportedGameVersion` / `metadata.currentGameVersion` (from
  `catalog.yaml`). The finer-grained, **per-variant** signal is **not** ported
  yet. When revisited, each variant gains a `lastVerifiedGameVersion` and Findias
  compares it to the running client to flag out-of-date mods.
- **Publishing a shared schema package** (`@uiscias/schema`) instead of copying.
