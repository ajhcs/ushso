# USHSO

Ground metadata in sources. Keep search projections advisory, disabled features off and failed, blocked, unavailable or unresolved outcomes distinct. Verify access, authorization, schema, joins and fitness separately from listing.

Apply [evaluation](docs/EVALUATION.md) and [release checks](docs/CLOUDFLARE_GO_LIVE.md). `npm run cf:dry-run` checks local artifacts. Verify the serving revision for runtime claims. Production changes require explicit scope.

Use Node 22.15+ and the npm lockfile. Run `npm test` and `npm run build` as applicable. Read the architecture and host production notes before runtime changes.

Edit `.ruler/AGENTS.md` and sync `AGENTS.md`.
