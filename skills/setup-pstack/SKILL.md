---
name: setup-pstack
description: Configure which models pstack uses per role and at what reasoning budget. Asks which providers and models you have configured and writes a global hint file that overrides the skill defaults. Use when the `setup-pstack` skill is loaded, for "configure pstack models", "pstack budget", or changing pstack's model choices.
---

# Setup pstack

Write `~/.config/goose/pstack-models.md`, a plain markdown hint file that sets pstack's model per role. The user adds it to their global `.goosehints` (include or copy) so goose applies it every session. The skills read it and fall back to their inline defaults when a line is absent, so this is an override layer, not a requirement.

## Steps

### 1. Detect available models

Goose cannot enumerate entitled models reliably from a session. Ask the user which providers and models they have configured (`goose config`), or check `~/.config/goose/config.yaml` for `GOOSE_PROVIDER` and `GOOSE_MODEL`. Never write a real slug you have not confirmed is available; never invent slugs. The aliases `inherit-parent` and `auto` are always valid even though they are not detected slugs.

### 2. Load current state

The default role-to-model mapping is the hint shape shown in step 5 below. If `~/.config/goose/pstack-models.md` already exists, read it and treat its `# budget` line and its role values as the current choices. Otherwise start from those defaults. A line whose role is not in step 5, such as `how critics`, is from a retired role. Drop it.

### 3. Budget, map, and confirm

**(a) Ask for a budget.** Ask inline rather than free text. Offer these four options with these exact labels, and name the current budget when the hint file records one. With no hint file, say that `large` matches the skill defaults.

- `unlimited — max reasoning`
- `large — xhigh reasoning`
- `medium — high reasoning`
- `small — medium reasoning`

**(b) Apply it.** Build the working table from the skill defaults, and on a re-run keep any role you changed by family, list, or alias (`inherit-parent`, `auto`). `unlimited`, `large`, `medium`, and `small` set the effort token of every real slug, panel entries included, to `max`, `xhigh`, `high`, or `medium`. The effort token is the last token, or the one before a trailing `fast`, on the ladder `max` > `xhigh` > `high` > `medium` > `low`. If the result is not a confirmed slug, use the same family's confirmed slug with the highest effort at or below the target, else mark the role as needing a choice. `inherit-parent` and `auto` do not change. So `unlimited` turns a family's `-xhigh` slug into its `-max` variant; families that top out at `xhigh` stay at `xhigh` under `unlimited`, trailing-`fast` variants included. `large` keeps both defaults. `small` sets every real slug to `-medium`, keeping a trailing `fast`.

**(c) Show the roles and confirm.** Show every role with its current model, marking any real slug not in the confirmed set as needing a choice. Also list each line step 2 dropped. Ask inline whether to accept as-is or change specific roles, offering the confirmed models plus `inherit-parent` and `auto` (both mean: this role runs on the parent session's model; omit `model` on `delegate`) as the options. For panel roles (arena runners, architect runners, interrogate reviewers) the value is a list, and one delegated task runs per entry, alias entries included, so the list length sets the count. `arena cross-judge pool` is also a list, but Arena selects one value from it whose model family differs from the parent's when possible. `swarm workers` is the default model for every worker unless a race or comparison assigns another model per arm.

### 4. Validate

Every real slug written must be in the confirmed set; `inherit-parent` and `auto` always pass. If a chosen real slug is not available, stop and ask again. A hint pointing at a model the user cannot use breaks every delegation that reads it.

### 5. Write the hint file

Write `~/.config/goose/pstack-models.md` with a `# budget` line carrying the chosen label and its target effort, and one line per role, using the same labels poteto-mode uses. Overwrite the whole file so re-runs stay idempotent. Shape:

```
# pstack model configuration. One line per role. Delete a line to fall back to the skill default.
# `inherit-parent` or `auto` as a value: the role runs on the parent session's model (omit `model` on `delegate`). Alias entries in a panel list still count toward its fan-out.
# budget: large (xhigh)
feature, refactoring: inherit-parent
bug-fix: inherit-parent
perf-issue: inherit-parent
hillclimb: inherit-parent
judgment and prose: inherit-parent
hardest tasks: inherit-parent
how explorer: inherit-parent
how explainer: inherit-parent
why investigators: inherit-parent
why synthesizer: inherit-parent
reflect tooling: inherit-parent
reflect judgment, divergent, synthesizer: inherit-parent
arena runners: inherit-parent, inherit-parent
arena cross-judge pool: inherit-parent, inherit-parent
swarm workers: inherit-parent
architect runners: inherit-parent, inherit-parent
interrogate reviewers: inherit-parent, inherit-parent
```

### 6. Confirm

Tell the user the hint file was written and how to enable it: include it from their global `~/.config/goose/.goosehints` or copy its contents there. Re-running this skill updates it.

### 7. Offer a verification skill (optional)

Check whether the project has a way to drive the real app for proof (a `verify-*` skill, or an existing harness). If not, offer once: "want a project-local verification skill, so agents can drive the app the way a user does and prove changes work? I can generate one with the `create-verification-skill` skill." On yes, load the `create-verification-skill` skill. On no, move on without pushing.
