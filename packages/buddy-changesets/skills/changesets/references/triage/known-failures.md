# Known failures

Release failures seen more than once, each with how to recognize it and what fixes it. Add an entry when `triage` confirms a new cause.

An entry has:

- **Signature**: text in the failed log that identifies it.
- **Cause**: why it fails.
- **Fix**: the change that clears it.
- **Still applies?**: how to check whether upstream has fixed it, so the fix can be dropped.

## `pnpm exec @biomejs/biome` fails in `changeset version`

**Signature**: in the `changeset version` step, an error like

```text
Error: The command `pnpm exec @biomejs/biome format --write --no-errors-on-unmatched …/CHANGELOG.md` exited with a non-zero status (1)
    at … @changesets/format …
```

**Cause**: `@changesets/format` detects Biome from `biome.json` or `biome.jsonc` and runs `pnpm exec @biomejs/biome`. `@biomejs/biome` is a package name, and the binary is `biome`, so pnpm reports `Command "@biomejs/biome" not found`. Only pnpm fails; npm and yarn resolve the package name. A preset cannot fix it, and a bin named `@biomejs/biome` does not work because pnpm links it without the scope.

**Fix**: set `"format": false` in `.changeset/config.json`. Nothing is lost for Markdown when the Biome config already excludes `*.md`, as both `@repobuddy/biome` presets do. Format `package.json` yourself if the version bump needs it.

**Still applies?**: [changesets/format#56](https://github.com/changesets/format/issues/56). When it is closed and the `@changesets/format` version in the lockfile includes the fix, `"format": "auto"` works again.
