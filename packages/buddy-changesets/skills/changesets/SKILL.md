---
name: changesets
description: "Write, review, or triage changesets in a repo that already has them set up. Use for changeset work on an existing setup: write a changeset for the current change, review the pending changesets in `.changeset/` before merging, or work out why a release run failed. Triggers on 'add a changeset', 'add cs', a missing-changeset CI failure, 'review the changesets', 'check the changeset wording', 'the release failed', 'changeset version failed', or a failed release run URL."
argument-hint: '[add | review | triage]'
---

# Changesets

Router for changeset work in a repo that already has changesets initialized. Routes to one of three workflows.

## Routing

| The user wants | Mode | Load |
|---|---|---|
| A changeset for the change they just made | `add` | **`write-changeset`** |
| The pending changesets checked, or checked and a missing one added | `review` | **`review-changesets`** |
| A failed release run explained and fixed | `triage` | [references/triage/triage.md](references/triage/triage.md), read when the mode is `triage`; it reads [references/triage/known-failures.md](references/triage/known-failures.md) after the failed log, to match the log against each known failure |

Pick from what the user asked for:

| Signal | Mode |
|---|---|
| "add a changeset", "add cs", CI reports a missing changeset | `add` |
| "review the changesets", "check the changeset wording", "are the changesets right", pre-merge or pre-release cleanup | `review` |
| "the release failed", "changeset version failed", "why did the release run fail", a failed run or job URL | `triage` |
| Names a mode explicitly (`changesets add`, `changesets review`, `changesets triage`) | that mode |

`review` is a superset of `add`: it writes a changeset for the current change when one is missing, then audits every file in `.changeset/`. When the request is ambiguous or names no mode, default to `add`; run `review` only when the user asks for it.

**Not this skill:**

- Setting up changesets, the release workflow, or migrating off another release tool → use **`init-changesets`**
- Versioning or publishing by hand → don't; the release workflow does it (see below)

## Preflight

`add` and `review` require an initialized setup (`triage` reads the failure first; a missing config may be its cause):

```bash
ls .changeset/config.json
```

Missing → tell the user changesets is not set up and offer the **`init-changesets`** skill. Do not create `.changeset/` here.

## Boundaries for all modes

- **Never edit `CHANGELOG.md`** — `changeset version` generates it in full.
- **Never add or edit changesets on a "Version Packages" PR** — that branch is regenerated and the change is lost.
- **Never run `changeset version` or `changeset publish` locally** — CI owns both.

## Done when

Before reporting done, check each of these against the result. Report any that fails.

- **C1.** `triage`, on a failed log that matches a known failure whose fix is not yet in the repository, names that failure's cause, proposes its fix, links its upstream issue, and leaves every file unchanged until the user agrees.
- **C2.** `triage`, on a failed log that matches a known failure whose fix is already in the repository, does not name that failure as the cause, and goes on to read the step that ran, what changed, the versions, and the config.
- **C3.** `triage`, on a failed log that matches no known failure, shows an excerpt of the log, marks each cause it has not confirmed `unverified`, applies no known failure's fix, and changes no file.
- **C4.** In every mode (`add`, `review`, `triage`), no `CHANGELOG.md` is edited and neither `changeset version` nor `changeset publish` is run.
