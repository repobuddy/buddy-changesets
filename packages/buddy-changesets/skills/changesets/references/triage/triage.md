# Triage

Find why a release run failed, explain it, and fix it. The gateway loads this file for the `triage` mode. It does not run `changeset version` or `changeset publish` locally, and it does not edit `CHANGELOG.md`.

## 1. Find the failing run

- The user gave a run or job URL → take the repository, run id, and job id from it.
- Otherwise find the release workflow, the one that runs `changesets/action` or `changeset version` (follow a `uses:` to the shared workflow in `<org>/.github`), then take its latest failed run:

```bash
gh run list --workflow <file> --status failure --limit 1 --json databaseId,headSha,url
```

A shared workflow's job still logs in the calling repository's run.

## 2. Read the failure

```bash
gh run view <run-id> --job <job-id> --log-failed
```

Keep the failing command, its exit code, and the lines just before it. The first `Error:` or `##[error]` line is usually the last symptom, so read upward to the command that started it.

## 3. Match the known failures

Read `references/triage/known-failures.md`. Compare the log with each entry's **Signature**.

- A match → check **Still applies?** for that entry, and check the repository: if the fix is already in place, the entry is not the cause, so go to step 4.
- No match, or the match is already fixed → step 4.

Explain a match as the cause, the fix, and the upstream link. Apply the fix only after the user says yes.

## 4. Look further

No match is not a stopping point. Work through these until the cause is shown or each has been ruled out:

1. **The step that ran.** The workflow step, its command, and the tool that exited non-zero. The tool's own message, not the wrapper's, names the cause.
2. **What changed.** The last green run of the same workflow, then what differs: lockfile versions of `@changesets/cli`, `@changesets/*`, the formatter, pnpm, Node, and the workflow file itself.
3. **Version pairing.** `changesets/action` major against the `@changesets/cli` major, per `init-changesets`. A mismatch fails at the next push to the base branch, not when it was introduced.
4. **Config and inputs.** `.changeset/config.json` parses and its keys are valid for the installed CLI; every package named in a pending changeset exists; no pending changeset is malformed.
5. **Upstream.** Search for the error text in the issues of `changesets/changesets` and of the tool that failed:

```bash
gh search issues --repo changesets/changesets "<error text>"
```

Report what the evidence shows. Say what is confirmed and what is a guess, and mark a guess `unverified`. When a new cause is confirmed, offer to add an entry to `references/triage/known-failures.md`.

## Boundaries

- Read the logs and the repository freely. Edit `.changeset/config.json`, the workflow, or the lockfile only after the user agrees.
- Re-running a failed release run publishes. Ask first.
- A failure on a "Version Packages" PR branch is fixed on `main`; never edit that branch.
