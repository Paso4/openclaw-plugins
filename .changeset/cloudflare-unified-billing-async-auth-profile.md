---
'@paso4/cloudflare-unified-billing': patch
---

Remove the synchronous SQLite auth-store deprecation warning.

`catalog.run` now awaits `ensureAuthProfileStoreAsync` (the synchronous
`ensureAuthProfileStore` SDK call is deprecated and is removed in the first
January 2027 stable release). Because the synchronous `normalizeResolvedModel`
hook cannot await the async auth APIs, it no longer re-reads the auth profile
store per request; it instead consumes the baseUrl/headers route that the async
catalog run cached per agent directory. Profile discovery, config/env fallbacks,
and Cloudflare Access custom-domain handling are unchanged.
