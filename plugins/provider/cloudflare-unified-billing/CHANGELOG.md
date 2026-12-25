# @paso4/cloudflare-unified-billing

## 2026.12.16

### Patch Changes

- 753db42: Migrate to OpenClaw 2026.12.16.

  Bump `catalog.openclaw` to `^2026.12.16` and sync the global version, the plugin
  `version`, `openclaw.minOpenclawVersion`, the `openclaw.plugin.json` version, and
  the ClawHub compat/build/install metadata via `bun run sync:versions`.

  The tracked range (2026.12.10 -> 2026.12.16: 2026.12.11 through 2026.12.16)
  contains no breaking changes to this plugin's surface. It imports only
  `plugin-sdk/plugin-entry`, `plugin-sdk/core`, `plugin-sdk/provider-auth`,
  `plugin-sdk/string-coerce-runtime`, and `plugin-sdk/runtime-env` — all still
  exported. The new optional `resolveVendorModelRow` provider helper (2026.12.11)
  is unused, and no manifest contract field was renamed or removed. The Node
  compatibility floor is unchanged (`>=24.16.0 <25 || >=26.1.0`); 2026.12.15/.16
  recommend the December 2026 security patch (Node 24.24.0 on 24.x / 26.15.1 on
  26.x), which the test workflow now pins (24.24.0).

  No source, manifest, or test changes were required for the migration; `bun run
verify` and `bun run build` are green against 2026.12.16.

## 2026.12.16

### Patch Changes

- eb83c82: Migrate to OpenClaw 2026.12.10.

  Bump `catalog.openclaw` to `^2026.12.10` and sync the global version, the plugin
  `version`, `openclaw.minOpenclawVersion`, the `openclaw.plugin.json` version, and
  the ClawHub compat/build/install metadata via `bun run sync:versions`.

  The tracked range (2026.12.1 -> 2026.12.10: 2026.12.2 through 2026.12.10)
  contains no breaking changes to this plugin's surface. It imports only
  `plugin-sdk/plugin-entry`, `plugin-sdk/core`, `plugin-sdk/provider-auth`,
  `plugin-sdk/string-coerce-runtime`, and `plugin-sdk/runtime-env` — all still
  exported. The range's breaking work is the 2026.12.9 compaction replacement
  (the `agent-core` `compact`/`generateSummary` summarizer and
  `api.registerCompactionProvider(...)` are gone, along with the retired
  `agents.defaults.compaction.*` strategy/summarizer keys and
  `contextLimits.postCompactionMaxChars`). This provider plugin owns no compaction
  summarizer, registers no compaction provider, and writes no agent defaults, so
  none of it applies; no manifest contract field was renamed or removed.

  No source, manifest, or test changes were required for the migration;
  `bun run verify` and `bun run build` are green against 2026.12.10. The Node
  engine floor is unchanged since 2026.10.10
  (`>=24.16.0 <25 || >=26.1.0`), which the test workflow's Node 24.22.1 satisfies.

## 2026.12.10

### Patch Changes

- ea34586: Migrate to OpenClaw 2026.11.6.

  Bump `catalog.openclaw` to `^2026.11.6` and sync the global version, the plugin
  `version`, `openclaw.minOpenclawVersion`, the `openclaw.plugin.json` version, and
  the ClawHub compat/build/install metadata via `bun run sync:versions`.

  The tracked range (2026.11.4 → 2026.11.6) contains no breaking changes to this
  plugin's surface. It imports only `plugin-sdk/plugin-entry`, `plugin-sdk/core`,
  `plugin-sdk/provider-auth`, `plugin-sdk/string-coerce-runtime`, and
  `plugin-sdk/runtime-env` — none of which moved. The only plugin-SDK surface
  removed in the range is the A2UI custom widget-renderer hook (2026.11.4), which
  this provider plugin does not use. No source, manifest, or test changes were
  required for the migration; `bun run verify` and `bun run build` are green
  against 2026.11.6.

  2026.11.6 is a patch release (386 PRs) with no new configuration options and no
  new model-provider catalogs, so `src/models.ts` is unchanged. The version is
  pinned to 2026.11.6 rather than 2026.11.7 (published 2026-11-23) because 2026.11.7
  carries three breaking plugin-SDK changes (session-controller
  `setActiveEmbeddedRun` registration, `chatAbortControllers` /
  `chatQueuedTurns` → `dispatchGatewayMethod`, and
  `AgentTurnStartOwner.observe()` `expiresAtMs` → `startDeadlineAtMs`) that are
  tracked as a separate migration.

  The Node engine floor is unchanged since 2026.10.10
  (`>=24.16.0 <25 || >=26.1.0`), which the plugin's test workflow (Node 24.22.1)
  satisfies.

- 3255af6: Migrate to OpenClaw 2026.11.7 (session-controller SDK cutover).

  Bump `catalog.openclaw` to `^2026.11.7` and sync the global version, the plugin
  `version`, `openclaw.minOpenclawVersion`, the `openclaw.plugin.json` version, and
  the ClawHub compat/build/install metadata via `bun run sync:versions`.

  2026.11.7 contains three **breaking Plugin SDK changes with no compatibility
  alias** (approved exception, see `docs/plugins/sdk-migration.md`):

  1. **Session-keyed harness registration** — `setActiveEmbeddedRun(...)` now
     requires a host-admitted `runAttempt`; unadmitted calls throw
     `AgentHarnessPreflightError` / `SESSION_CONTROLLER_ADMISSION_REQUIRED`.
  2. **Gateway session control** — `GatewayRequestHandlerOptions.context` no
     longer exposes the mutable `chatAbortControllers` / `chatQueuedTurns` maps
     (`PLUGIN_CAPABILITY_REMOVED`). Handlers must declare
     `contracts.gatewayMethodDispatch: ["authenticated-request"]` and dispatch via
     `dispatchGatewayMethod` from `openclaw/plugin-sdk/gateway-method-runtime`.
  3. **Agent turn start observation** — `AgentTurnStartOwner.observe()` returns
     `startDeadlineAtMs`; the old `expiresAtMs` property is removed.

  None applies to this plugin: it registers a model provider, its catalog, auth
  methods and stream wrappers only — no agent harness, no Gateway RPC methods, and
  no turn-start observation. Its manifest `contracts` stay limited to the
  web-search, web-fetch and image-generation providers, so no manifest change is
  required. `src/sdk-cutover.test.ts` pins that boundary: it fails if any shipped
  source reintroduces one of the removed surfaces or if a
  `gatewayMethodDispatch` contract appears without a dispatch import.

  No model catalog change (2026.11.7 ships no provider or model changes for this
  provider), so `src/models.ts` is untouched. `bun run verify` and `bun run build`
  are green against 2026.11.7.

- 2cd647a: Migrate to OpenClaw 2026.12.1.

  Bump `catalog.openclaw` to `^2026.12.1` and sync the global version, the plugin
  `version`, `openclaw.minOpenclawVersion`, the `openclaw.plugin.json` version, and
  the ClawHub compat/build/install metadata via `bun run sync:versions`.

  The tracked range (2026.11.7 -> 2026.12.1) contains no breaking changes to this
  plugin's surface. It imports only `plugin-sdk/plugin-entry`, `plugin-sdk/core`,
  `plugin-sdk/provider-auth`, `plugin-sdk/string-coerce-runtime`, and
  `plugin-sdk/runtime-env` — all still exported. The 2026.12.1 plugin-SDK work is
  additive (the fail-closed `before_model_request` hook and its
  `plugins.entries.*.hooks.allowModelRequest` gate, `ctx.turnTainted` on lifecycle
  hooks, `conversationAccess` install consent, and the versioned caller-scope
  entry point); this provider plugin uses none of them and declares no new
  capabilities. No manifest contract field was renamed or removed.

  No source, manifest, or test changes were required for the migration;
  `bun run verify` and `bun run build` are green against 2026.12.1 (17 test files,
  262 tests). The Node engine floor is unchanged since 2026.10.10
  (`>=24.16.0 <25 || >=26.1.0`), which the test workflow's Node 24.22.1 satisfies.

- 932f34b: Drop the Workers AI models Cloudflare retires on 2026-11-20 and add the
  recommended replacements.

  Cloudflare's [planned model deprecations](https://developers.cloudflare.com/changelog/post/2026-11-05-planned-model-deprecations/)
  retire 24 Workers AI models on 2026-11-20; requests then fail with HTTP `410`
  and error `5028`. The catalog no longer advertises the eleven retired models it
  carried:

  - `@cf/moonshotai/kimi-k2.6`, `@cf/moonshotai/kimi-k2.7-code`
  - `@cf/zai-org/glm-5.2`, `@cf/zai-org/glm-5.3-flash`
  - `@cf/deepseek-ai/deepseek-v4-pro-0813`,
    `@cf/deepseek-ai/deepseek-v4-flash-0731`,
    `@cf/deepseek-ai/deepseek-r1-distill-qwen-32b`
  - `@cf/meta-llama/llama-2-7b-chat-hf-lora`
  - `@cf/google/gemma-2b-it-lora`, `@cf/google/gemma-7b-it-lora`
  - `@cf/meta/llama-3.1-8b-instruct-fp8`

  The retired entries are removed from the catalog entirely — both the
  `CloudflareUnifiedBillingModel` enum and `ALL_MODELS` — so no deprecated model
  appears in the plugin catalog.

  Adds the recommended replacements (Workers AI unit pricing is billed per
  neuron, so they keep the zero cost block; max output is not published on the
  model pages, so the plugin default of 4096 is used):

  - `@cf/deepseek-ai/deepseek-v4.1-flash-1017` (1,048,576-token context,
    reasoning + vision)
  - `@cf/google/gemma-4-26b-a4b-it` (256,000-token context, reasoning + vision)
  - `@cf/qwen/qwen3.8-27b` (262,144-token context, reasoning + vision)

  `@cf/zai-org/glm-5.3` (the replacement for GLM 5.2 / GLM 5.3 Flash) was already
  in the catalog. `src/registration.test.ts` pins both the retired list and the
  replacements.

## 2026.12.1

### Patch Changes

- a4c4c6a: Migrate to OpenClaw 2026.11.3 and add Gemini 4 Argon to the catalog.

  Bump `catalog.openclaw` to `^2026.11.3` and sync the global version, the plugin
  `version`, `openclaw.minOpenclawVersion`, the `openclaw.plugin.json` version, and
  the ClawHub compat/build/install metadata via `bun run sync:versions`.

  The tracked range (2026.10.9 → 2026.11.3: 2026.10.10, 2026.11.1, 2026.11.2,
  2026.11.3) contains no breaking changes to this plugin's surface. It imports
  only `plugin-sdk/plugin-entry`, `plugin-sdk/core`, `plugin-sdk/provider-auth`,
  `plugin-sdk/string-coerce-runtime`, and `plugin-sdk/runtime-env` — none of which
  moved. 2026.11.3's release notes state "No new configuration options or
  features". No source, manifest, or test changes were required for the migration;
  `bun run verify` and `bun run build` are green against 2026.11.3.

  The Node engine floor moved: OpenClaw 2026.10.10 lowered it from
  `>=24.22.1 <25 || >=26.12.1` to `>=24.16.0 <25 || >=26.1.0`, which the
  plugin's test workflow (Node 24.22.1) already satisfies.

  Model catalog: add **Gemini 4 Argon** (`google/gemini-4-argon`), the first
  Gemini 4 model, now available through the Cloudflare AI Gateway catalog and
  selectable in OpenClaw 2026.10.10+. Metadata follows Cloudflare's published
  model page ($2.00 input / $10.00 output / $0.10 cached input per 1M tokens,
  1,048,576-token context) and the OpenClaw provider catalog for the 65,536-token
  output bound and reasoning/vision capability. `src/models.test.ts` pins the
  entry.

## 2026.11.3

### Patch Changes

- e61cdaf: Migrate to OpenClaw 2026.10.7.

  Bump `catalog.openclaw` to `^2026.10.7` and sync the global version, the plugin
  `version`, `openclaw.minOpenclawVersion`, the `openclaw.plugin.json` version,
  and the ClawHub compat/build/install metadata via `bun run sync:versions`.

  2026.10.7 is a patch release (updates/recovery, lost-reply and
  conversation-context repairs, provider fixes, Bun startup DB check) with no
  breaking changes to this plugin's surface. It imports only
  `plugin-sdk/plugin-entry`, `plugin-sdk/core`, `plugin-sdk/provider-auth`,
  `plugin-sdk/string-coerce-runtime`, and `plugin-sdk/runtime-env` — none of which
  changed. No source, manifest, or test changes were required; `bun run verify`
  and `bun run build` are green against 2026.10.7.

  The Node engine floor is unchanged (`>=24.22.1 <25 || >=26.12.1`).

- 3759008: Migrate to OpenClaw 2026.10.8.

  Bump `catalog.openclaw` to `^2026.10.8` and sync the global version, the plugin
  `version`, `openclaw.minOpenclawVersion`, the `openclaw.plugin.json` version,
  and the ClawHub compat/build/install metadata via `bun run sync:versions`.

  2026.10.8 is a bug-fix/security release with no breaking changes to this
  plugin's surface. It imports only `plugin-sdk/plugin-entry`, `plugin-sdk/core`,
  `plugin-sdk/provider-auth`, `plugin-sdk/string-coerce-runtime`, and
  `plugin-sdk/runtime-env` — none of which changed. No source, manifest, or test
  changes were required; `bun run verify` and `bun run build` are green against
  2026.10.8.

  Relevant upstream fixes for a gateway running this provider: plugin lifecycle
  repairs (older plugins process incoming messages again after an upgrade, and
  scheduled plugin work no longer stops after startup or reload), prompt handling
  of oversized model-provider responses (the streaming error is reported instead
  of leaving the request waiting), and Gemini/Vertex requests no longer wait after
  a compatible proxy signals the end of a response — the Cloudflare AI Gateway
  REST transport in this plugin is exactly such a proxy.

  The model catalog is unchanged: 2026.10.8 added no models, and the release's
  "Models and Providers" section contains provider bug fixes only. The Node engine
  floor is unchanged (`>=24.22.1 <25 || >=26.12.1`).

## 2026.10.8

### Patch Changes

- 5831830: Republish the 2026.10.6 plugin release as `2026.10.6-2`.

  The first 2026.10.6 publication was blocked on ClawHub by an upstream ClawScan
  failure (`skillspector` crashed with a serialization error while scanning the
  plugin), which left version 2026.10.6 staged by a failed publish attempt.
  ClawHub reserves that version number and only the original CI publish
  authorization can recover the attempt, so the release ships under the
  documented `-N` build suffix instead (`2026.10.6-2`; the base still tracks
  OpenClaw 2026.10.6).

  No plugin source, manifest, or test changes: the artifact is the 2026.10.6
  migration retried with fresh security checks.

## 2026.10.6-2

### Patch Changes

- 7109e3a: Migrate the plugin to OpenClaw 2026.10.6. Bumps the global version,
  `minOpenclawVersion`, and the ClawHub `compat`/`build`/`install` metadata to
  2026.10.6.

  OpenClaw 2026.10.6 is a security patch release (eMudhra certificate remediation,
  Windows setup and Discord command fixes, iPhone Talk fixes) with no breaking
  changes to this plugin's surface. The plugin imports only
  `plugin-sdk/plugin-entry`, `plugin-sdk/core`, `plugin-sdk/provider-auth`,
  `plugin-sdk/string-coerce-runtime`, and `plugin-sdk/runtime-env` — none of the
  surfaces the 2026.10.x releases changed. No source, manifest, or test changes
  were required.

  The release raises the OpenClaw Node engine floor to `>=24.22.1 <25 || >=26.12.1`;
  hosts that manage Node themselves must upgrade before starting OpenClaw.

## 2026.10.6

### Patch Changes

- 7d9e848: Migrate the plugin to OpenClaw 2026.10.5. Bumps the global version,
  `minOpenclawVersion`, and the ClawHub `compat`/`build`/`install` metadata to
  2026.10.5.

  OpenClaw 2026.10.5 is a feature release (refreshed sidebar, Skill Workshop 2.0,
  public conversation links) with no breaking changes to this plugin's surface.
  The plugin imports only `plugin-sdk/plugin-entry`, `plugin-sdk/core`,
  `plugin-sdk/provider-auth`, `plugin-sdk/string-coerce-runtime`, and
  `plugin-sdk/runtime-env` — none of the surfaces the 2026.10.x releases changed.
  No source, manifest, or test changes were required.

## 2026.10.5

### Patch Changes

- 177c9d8: Migrate the plugin to OpenClaw 2026.10.4. Bumps the global version,
  `minOpenclawVersion`, and the ClawHub `compat`/`build`/`install` metadata to
  2026.10.4.

  OpenClaw 2026.10.4 is a maintenance release and requires no plugin-sdk,
  manifest, or runtime changes for this plugin. The plugin imports only
  `plugin-sdk/plugin-entry`, `plugin-sdk/core`, `plugin-sdk/provider-auth`,
  `plugin-sdk/string-coerce-runtime`, and `plugin-sdk/runtime-env` — none of the
  surfaces the 2026.10.x releases changed.

  Also reflows `openclaw.plugin.json` back to the repository's oxfmt formatting
  (the v2026.10.2 release commit wrote the manifest with expanded arrays, which
  failed `format:check`).

## 2026.10.2

### Patch Changes

- e04b174: Ship the plugin icon at the portable `assets/icon.png` path and include
  `assets/` in the published package so ClawHub can surface it as the plugin
  logo. The icon is a 512×512 PNG under the 256 KB cap OpenClaw enforces when it
  reads a packaged plugin icon.

## 2026.10.2

### Patch Changes

- 74ed117: Migrate the plugin to OpenClaw 2026.10.2. Bumps the global version,
  `minOpenclawVersion`, and the ClawHub `compat`/`build`/`install` metadata to
  2026.10.2.

  OpenClaw 2026.10.2 retires several plugin-sdk subpaths
  (`channel-lifecycle`, `channel-message`, `channel-reply-pipeline`,
  `config-runtime`, `infra-runtime`, `command-auth`, `discord`,
  `telegram-account`) and removes the whole-store/transcript-file SDK bridges.
  This plugin imports only `plugin-sdk/plugin-entry`, `plugin-sdk/core`,
  `plugin-sdk/provider-auth`, `plugin-sdk/string-coerce-runtime`, and
  `plugin-sdk/runtime-env` — none of the retired surfaces — so no source,
  manifest, or runtime changes are required.

## 2026.10.2

### Patch Changes

- 4a05512: Reword the README credential documentation so the Cloudflare Access header is
  described as prose instead of an inline `key: <placeholder>` pair. The previous
  wording (`cf-access-token: <CF_ACCESS_TOKEN>`) tripped the ClawHub security
  audit's secret scanner (`suspicious.exposed_secret_literal`), which misread the
  documented header format as a hardcoded token.
- 4e8f82c: Migrate the plugin to OpenClaw 2026.9.9. Bumps the global version,
  `minOpenclawVersion`, and the ClawHub `compat`/`build`/`install` metadata to
  2026.9.9. OpenClaw 2026.9.9 requires no plugin-sdk, manifest, or runtime changes
  for this plugin: it ships a managed-Codex reliability hotfix, the already
  advertised GPT-6.1 Sol model, and Windows/update fixes.

  Also refreshes the unified-billing catalog against the Cloudflare AI model
  catalog: adds `openai/gpt-6.1-sol` (enabled by 2026.9.9) and
  `anthropic/claude-sonnet-5.5`, and aligns the Anthropic REST model ids with the
  Cloudflare catalog's dot form (for example `anthropic/claude-sonnet-4.6`
  instead of `anthropic/claude-sonnet-4-6`).

  Expands the catalog further with the Cloudflare catalog's new text-generation
  author Unbiased (`unbiased/pareto`) plus 13 additional Workers AI `@cf/*`
  text-generation models (GLM 5.3 / 4.7 Flash, Apertus, EuroLLM, Gemma LoRA /
  SEA-LION, Granite, DeepSeek R1 Distill Qwen, and Llama 2 / 3.1 / 3.2 variants).
  The `unbiased/` prefix is added to `modelSupport.modelPrefixes`; the Workers AI
  entries keep the zero cost block used by the existing `workers-ai` models. Only
  OpenAI chat-completions-compatible models are listed — the Cloudflare catalog's
  non-chat models (Thinking Machines Inkling, TypeSafe Jev, and the
  `@cf/cloudflare/clef` decision models) are intentionally excluded because this
  plugin invokes every model through `/chat/completions`.

## 2026.9.9

### Patch Changes

- 60adefb: Migrate the plugin to OpenClaw 2026.9.8. Bumps the global version,
  `minOpenclawVersion`, and the ClawHub `compat`/`build`/`install` metadata to
  2026.9.8. The 2026.9.8 release requires no plugin-sdk, manifest, or runtime
  changes for this plugin.

## 2026.9.8

### Patch Changes

- Migrate the plugin to OpenClaw 2026.9.8. Bumps the global version,
  `minOpenclawVersion`, and the ClawHub `compat`/`build`/`install` metadata to
  2026.9.8. The 2026.9.8 release requires no plugin-sdk, manifest, or runtime
  changes for this plugin.

## 2026.9.6-2

### Patch Changes

- 0795f94: Reduce gateway log verbosity and stop logging credential values. Per-model
  `normalizeResolvedModel` / `resolveDynamicModel`, catalog-provider, onboard,
  and stream-wrapper diagnostics move from `info`/`warn` to `debug` so a boot
  with 155 models no longer spams ~1000 info lines. All header logging goes
  through a redactor covering `Authorization`, `cf-aig-authorization`,
  `cf-access-*`, `api-key`, `token`, `secret`, and `client-id`; onboard and
  stream-wrapper logs now record credential presence instead of values.

## 2026.9.6

### Patch Changes

- 8eceb22: Initial public import of the Cloudflare Unified Billing provider plugin:
  full Cloudflare AI Gateway model catalog, unified billing support, web
  search/fetch and image-generation capabilities, and the Cloudflare Access /
  custom-domain auth paths.
