---
'@paso4/cloudflare-unified-billing': patch
---

Migrate to OpenClaw 2026.12.1.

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
