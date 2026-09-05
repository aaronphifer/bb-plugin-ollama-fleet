# bb-plugin-ollama-fleet

A BB plugin that discovers Ollama servers, classifies their models, and chooses
an available model for a task with deterministic routing rules.

- endpoint management and health/latency checks through Ollama's `/api/tags`
- best-effort running-model, VRAM, and context visibility through `/api/ps`
- real `/api/chat` smoke tests with latency and tokens-per-second metrics
- model metadata, including local/cloud classification and capability tags
- deterministic recommendations with context and currently-loaded constraints
- bounded endpoint-health and generation benchmark history
- reliability-aware scoring, automatic model cooldowns, and ordered fallbacks
- optional per-model location, tag, and routing-priority overrides
- authoritative Ollama Cloud catalog sync into BB's Pi-backed model picker
- a sidebar dashboard, CLI commands, RPC methods, and native bb agent tools

The dashboard refreshes health every 60 seconds while open. Failure of the
optional `/api/ps` request is reported separately and never marks an otherwise
healthy `/api/tags` endpoint offline.

Try it after adding an endpoint:

```
bb ollama-fleet status
bb ollama-fleet models
bb ollama-fleet recommend coding
bb ollama-fleet recommend security --local-only
bb ollama-fleet recommend coding --min-context 32768 --prefer-running
bb ollama-fleet test <endpoint-id> qwen3-coder:30b --generate
bb ollama-fleet history
bb ollama-fleet route coding "Fix this TypeScript error" --local-only
bb ollama-fleet bb-models sync
```

Fleet tags chat models with `coding`, `reasoning`, `security`, and/or `general`
using simple name-based rules. Model names ending in forms such as `-cloud` or
`:cloud` are classified as cloud-backed; other models are local by default.
Embedding and image models are left out of routing unless overridden.

## Testing and routing constraints

The default `test` remains a fast `/api/show` metadata check. Add `--generate`
to make a small, deterministic `/api/chat` request and report wall-clock time,
Ollama durations, generated tokens, and tokens per second. `--prompt` accepts a
quoted custom smoke-test prompt and implies `--generate`.

```
bb ollama-fleet test <endpoint-id> qwen3-coder:30b
bb ollama-fleet test <endpoint-id> qwen3-coder:30b --generate
bb ollama-fleet test <endpoint-id> qwen3-coder:30b --prompt "Reply with READY"
```

`recommend --min-context <tokens>` lazily checks `/api/show` only for the
highest-ranked candidates until it has enough eligible choices. This avoids
probing every model during normal health refreshes. `--prefer-running` adds an
explainable score bonus to models already loaded according to `/api/ps`.

## Reliability and fallback routing

Fleet retains at most 500 endpoint health events and 200 model-test events, so
history remains bounded. `history` shows recent availability and generation
performance. `recommend --prefer-reliable` adds an explainable reliability
bonus derived from the latest endpoint checks and generation results.

Two consecutive generation failures place that endpoint/model pair in a
15-minute cooldown. Cooldown models are omitted from new recommendations while
other eligible models remain available.

`route` recommends an ordered chain, performs generation with the first model,
and tries the next candidate only when an attempt fails. The default is three
attempts and the hard maximum is five because every fallback performs inference.

```
bb ollama-fleet recommend coding --prefer-reliable
bb ollama-fleet history 7ce10826
bb ollama-fleet route coding "Return a TypeScript function that adds two numbers" \
  --local-only --prefer-running --prefer-reliable --max-attempts 3
```

## Model overrides

Overrides are matched case-insensitively by exact model name and persist in bb's
plugin storage. Omitted values keep their existing setting.

```
bb ollama-fleet override list
bb ollama-fleet override set ops:latest --tags security,general --priority 20
bb ollama-fleet override set my-model:latest --location cloud
bb ollama-fleet override set nomic-embed-text:latest --tags none
bb ollama-fleet override clear ops:latest
```

A priority from `-100` to `100` adjusts the deterministic recommendation score.
The recommendation result includes the score and reasons so routing decisions
remain inspectable.

## Ollama Cloud in BB's model list

BB's Pi provider reads `~/.pi/agent/models.json` for custom providers and its
live `model/list` response feeds BB's model picker. Fleet can safely merge the
current catalog from Ollama Cloud's authoritative `https://ollama.com/api/tags`
endpoint without modifying BB core or replacing any other Pi providers:

```
bb ollama-fleet bb-models sync
bb ollama-fleet bb-models status
```

The sync owns only the `ollama-cloud` provider entry. It preserves the rest of
the JSON document, writes atomically with mode `0600`, and creates
`models.json.ollama-fleet.bak` before changing an existing file. The catalog
stores the environment-variable name `OLLAMA_API_KEY`, never its value. When
that variable is available to BB, Fleet also writes the credential to Pi's
protected `~/.pi/agent/auth.json` store with mode `0600`, preserving every
other credential and backing up an existing file. This is required because a
custom Pi provider cannot reliably inherit a newly added BB environment key.

The catalog endpoint is live, so rerun `sync` when Ollama adds or retires cloud
models. `remove` deletes Fleet's provider entry and its matching Pi credential
while preserving every other provider and credential:

```
bb ollama-fleet bb-models remove
```

## UI components

`components/ui/` is vendored source you own (the shadcn model): edit the
files freely — they never update out from under you. Add more from the BB
component registry (the full shadcn set, version-matched to your BB install
via the pinned ref in `components.json`):

```
npx shadcn add @bb/select @bb/table
```

Run `npm install` once before `bb plugin build` — the vendored components'
npm deps bundle into your dist. React, and BB-shimmed packages like the
radix portal primitives and `sonner` (`import { toast } from "sonner"`
reaches BB's own toaster), are provided by the BB app at runtime and never
bundled. Every shimmed package is declared in `devDependencies` at the
host's version so those imports typecheck; keep them there (never in
`dependencies`, which would bundle a second copy), and `bb plugin types`
repins them alongside the SDK. Ship `dist/` (npm tarball or committed for
git installs) so people installing your plugin never need npm.

## Manifest

`package.json` is the plugin manifest. Notable fields:

- `bb.server` — backend entry (required).
- `bb.app` — frontend entry. Delete it, `app.tsx`, `components/`,
  `hooks/`, and `lib/` for a headless plugin.
- `bb.skills` — skill roots; omitted here, so BB reads `skills/`. Each
  directory with a `SKILL.md` is one skill, named after the directory.
- `bb.name` and `bb.description` — required human-facing identity.
- `bb.branding` — required; declare `icon` as a BB icon name or a
  plugin-relative compact SVG, or declare `logo.light` (with optional
  `logo.dark`). Logo assets must be relative `.svg`, `.png`, or
  `.webp` files.
- `engines.bb` — supported bb app version range.
- `engines.bbPluginSdk` — the lowest plugin SDK you need (scaffold:
  `>=0.4.21`). BB reads this as a floor, not a ceiling: a later
  SDK in the same major still loads your plugin.
- `dependencies` — every package your source imports that BB does not provide.
  `bb plugin build` inlines them into `dist/`, and git installs resolve this
  list alone, so a build-required package here rather than in
  `devDependencies` is what keeps your plugin installable. `devDependencies`
  is for types and tooling only (BB shims React, the portal primitives, and
  `@get-bb/plugin-sdk` at runtime — never bundle them).

Run `bb plugin build` before publishing git/npm installs. It writes
`dist/server.js` + `server.meta.json` and `app.js` / `app.css` /
`app.meta.json`. Each `*.meta.json` stamps SDK major/version,
`artifactFormatVersion`, `pluginId`, `pluginVersion`, and
`builtWith` so managed installs can verify the artifacts.

## Install

From this directory (`bb plugin new` already ran the install; a fresh clone
needs it):

```
npm install
bb plugin install .
```

After editing sources, reload:

```
bb plugin reload ollama-fleet
```

Or let `bb plugin dev` rebuild and reload on every save.

## Configure

```
bb plugin config ollama-fleet
bb plugin reload ollama-fleet
```

## Types & API reference

The plugin API ships as the npm package `@get-bb/plugin-sdk`, pinned to an
exact version in `devDependencies` (`0.4.21` — the SDK of the BB
that scaffolded this plugin). After `npm install`, the full surface is on disk
at:

```
node_modules/@get-bb/plugin-sdk/bundled-types/bb-plugin-sdk.d.ts      # backend
node_modules/@get-bb/plugin-sdk/bundled-types/bb-plugin-sdk-app.d.ts  # frontend
```

Your editor and `tsc` resolve `@get-bb/plugin-sdk` there through ordinary node
resolution — no path mapping. These are readable declarations: open them for an
exact signature.

The SDK surface grows with every BB release, so the pin has to track the BB you
actually run:

```
bb plugin types          # sync this plugin's SDK surface to the running BB
bb plugin types --check  # CI: fail when it does not match
```

Ask BB to write plugins for you: the `bb-plugin-authoring` skill documents
the whole surface with examples.

Confused by the API, or need something the types don't explain? Clone the BB
repo and read the source: <https://github.com/get-bb/bb>.

## Job observability (0.6.0)

Public RPC `fleet_observability_snapshot({ limit?: number, activeOnly?: boolean,
originThreadId?: string })` returns `{ schemaVersion: 1, observedAt, truncated, jobs }`.
The default and hard maximum are 20 rows; larger limits are rejected. Active
rows sort first, then most recently updated. The independent wire contract is
defined in `lib/observability.ts`. Each row contains only job identity/revision,
state, origin, task type/label, actual model, friendly server ID/name, lifecycle
timestamps/duration, attempt count, coarse activity, and categorical error.

`fleet_route`, the CLI route command (`--label`), and `ollama_fleet_route` accept
an optional label of at most 120 characters. Without one, labels are generic
`Local <task type> task`; no label is derived from the prompt. Only the agent
tool captures trusted thread/project origin. Direct RPC and CLI jobs have null
origin. The existing route response is unchanged and still includes its answer.

Jobs transition routing → running → completed/failed/cancelled. Fallback keeps
the job ID, increments revision/attempt count, and replaces actual model/server.
No queue state or inference internals are invented. Agent abort cancels the
Ollama HTTP generation request and prevents further fallbacks; ongoing model
discovery may finish before the call returns. Cancellation of the HTTP request
does not prove remote compute stopped.

A single `observability-v1` KV record keeps at most 100 terminal jobs plus 20
active jobs, with a 240 KB byte ceiling. Oldest terminal metadata is evicted.
All current active calls remain tracked in memory, including calls outside that
persisted active window. Reload reconciles persisted nonterminal records to
cancelled with an explanation that Fleet reloaded before a recorded finish;
it makes no claim about underlying remote compute. Writes coalesce serially
and never serialize route execution. KV and signal failures are fail-open.

The tiny `fleet-jobs-changed` signal carries only jobId/revision/state. There is
no custom cross-plugin event bus. Snapshot consumers must handle truncation.
No prompts, answers, reasoning, endpoint URLs, or provider payloads enter this
registry. Display fields redact URLs/common credential forms and stay bounded.
Errors use a small categorical allowlist (always ≤360 characters), never raw
provider messages. Caller labels and configured server/model names are public
display metadata; callers must not intentionally put private content in them.

Run `npm test`, `npm run typecheck`, and `bb plugin build`. Tests include the
public SDK dependency scan and actual registered RPC/agent-tool lifecycle paths.
