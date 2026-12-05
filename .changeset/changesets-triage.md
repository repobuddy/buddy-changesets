---
"buddy-changesets": minor
---

The `changesets` skill has a `triage` mode that explains a failed release run. It reads the failed log, matches it against `references/triage/known-failures.md` (the first entry is `pnpm exec @biomejs/biome` failing in `changeset version`, fixed with `"format": false`), and otherwise keeps looking at what changed, the action and CLI pairing, the config, and upstream issues.
