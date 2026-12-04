---
"buddy-changesets": patch
---

The `init-changesets` forwarder's npx fallback now runs `npx -y --prefix=<its folder>`, so it works from the root of a pnpm workspace that has `@changesets/cli` as a nested dependency. Regenerated with universal-plugin 0.24.2.
