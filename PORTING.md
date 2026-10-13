# Porting guide: Cursor pstack -> goose

Upstream: <https://github.com/cursor/plugins/tree/main/pstack> at commit `dbf4981` (plugin version 0.15.23, synced 2026-10-13; previously `f5bdd68` / 0.15.2 and `93b00b89ef425a9c1bac0d0b317dfc49c930ac99` / 0.14.8). Sync notes for 0.15.2 → 0.15.23: new skill `in-your-own-words` (restates goal + problem before work); ketchup rewritten around short replies and real visuals; `/poteto-help` gains the new rows; `principle-fix-root-causes` gains a cheap-always-on-signal bullet; upstream dropped `mode:`/`reminder:` frontmatter (already stripped here) and the `/goal` command (goal-arming items removed; ticks now arm `/loop 1h`, carried here as scheduled `goose run --recipe` PORT-GAPs); `check-plan.mjs` now takes any backticked model in the live-lanes line and checks `/loop 1h` in program markers; swarm lanes run on the `swarm workers` role (`inherit-parent` default here); `poteto-agent` gained a catalog-miss fallback search, adapted to `~/.agents/skills/` and `~/.config/goose/skills/`.

This repo keeps the upstream layout (`skills/`, `agents/`, `automations/`, `docs/`, `assets/`) so future upstream diffs stay easy to apply, and adds goose-specific entry points (`recipes/`, `hints/`).

## Canonical mapping

| Cursor concept | goose port |
|---|---|
| Custom mode (`mode: true` skill) | `recipes/poteto-mode.yaml` + the `poteto-mode` skill. The recipe is the invocable entry point; the skill holds the full mode body. Stickiness (Cursor `mode: true`) has no goose analogue: re-invoke the recipe or load the skill per session. |
| `Task` tool / subagents | `delegate` tool. `run_in_background: true` maps to `async: true`; collect results with `load(source: "<task_id>")`. |
| `subagent_type: "poteto-agent"` | `source: "poteto-agent"` on `delegate` (recipe at `agents/poteto-agent.yaml`), or inline `instructions` when the recipe is not installed. |
| `AskQuestion` | Ask the user inline in the reply. No special tool. |
| `.cursor/rules/*.mdc` (`alwaysApply: true`) | `.goosehints` at project root, or `~/.config/goose/.goosehints` globally. pstack model config lives in `hints/pstack-models.md`; install per `hints/README.md`. |
| `/skill-name` slash invocation | "Load the `<name>` skill" (goose `load_skill` tool) or describe the task and let goose match on skill `description`. |
| Model slugs (`grok-4.6-fast-xhigh`, `claude-fable-5-1-thinking-max`, `gpt-5.6-sol-max`, `claude-opus-5-thinking-xhigh`) | Role-based config in `~/.config/goose/pstack-models.md` (see `hints/pstack-models.md`). Default every role to `inherit-parent` (omit `model` on `delegate`); set explicit `provider`/`model` per role only when configured. Recipes accept `settings.provider` / `settings.model`. |
| `cursor-team-kit` plugin (`/deslop`, `control-cli`, `control-ui`) | External optional dependency with no goose port yet. References are kept but marked optional; skip the step when unavailable. |
| `/loop` | No built-in goose analogue. Schedule repeated `goose run --recipe` runs (cron, CI) or a Buzz workflow trigger. |
| Cursor chat history (recall skill) | goose session history in `~/.config/goose/sessions`, plus Buzz channel history (`buzz messages get`) when running inside Buzz. |
| MCP servers discovered at runtime | goose extensions. Discover with the extension manager (`extensionmanager__search_available_extensions`, `extensionmanager__manage_extensions`). |
| Cursor Cloud Agents / cloud-agent URLs | Buzz agents (`buzz agents`) or remote `goose run` sessions. |
| `gh` CLI in playbooks (babysit, shipping, opening-a-pr) | Kept as-is for GitHub-hosted repos. When the repo is Buzz-hosted, use the `buzz pr` / `buzz issues` CLI instead; the playbooks note both. |
| Cursor-only frontmatter (`mode`, `icon`, `color`, `reminder`, `disable-model-invocation`) | Dropped. goose skill frontmatter keeps `name` and `description`; stickiness guidance moves into `description`. |

## Adaptation rules for porters

1. Retarget tool references, never rewrite substance. Keep poteto's prose style (lowercase, terse) untouched outside the retargeted spans.
2. A reference to a skill by name stays a reference by name; goose resolves installed skills the same way Cursor does.
3. Where a Cursor feature has no goose analogue, mark it `PORT-GAP:` with a one-line note instead of inventing a replacement.
4. Keep relative links between files valid after the move (playbooks, references, scripts).
5. Scripts that are editor-agnostic (`check-plan.mjs`, `worktree-audit.sh`, `log.sh`) port verbatim.

## Status

| Area | Status | Notes |
|---|---|---|
| `skills/poteto-mode/` (mode + 23 playbooks) | ported | Core entry point, adapted to `delegate` and role-model config. |
| Workflow skills (`how`, `why`, `architect`, `arena`, `swarm`, `interrogate`, `reflect`) | ported | Multi-model panels now read role config; default `inherit-parent`. |
| Support skills (`recall`, `blast-radius`, `bro`, `figure-it-out`, `automate-me`, `make-bot-ui`, `no-comments`, `unslop`, `show-me-your-work`, `tdd`, `teach`, `technical-writing`, `typescript-best-practices`, `create-verification-skill`, `maintain-verification-skill`, `setup-pstack`) | ported | `setup-pstack` writes `~/.config/goose/pstack-models.md` instead of an `.mdc` rule. |
| `skills/principle-*/` (23 leaf principles) | verbatim | Model-agnostic prose. |
| `agents/` | ported | `poteto-agent` and `comment-sicko` as goose subrecipes. |
| `recipes/` | added | goose-native entry points, absent upstream. |
| `skills/dr-eggbot/` + `recipes/dr-eggbot.yaml` | added | goose-native port of poteto's dr eggbot grokbot template (agent factory); not upstream pstack, ignore on upstream syncs. |
| `agents/gt-*.yaml` | added | goose-native gt team (sleuth, scribe, architect, proto, planner, builder) built with dr-eggbot from poteto's "guide to pstack pt. 2" post; not upstream pstack, ignore on upstream syncs. |
| `hints/` | added | `.goosehints` templates, replacing `.cursor/rules`. |
| `docs/guide/` | ported | Setup/overnight chapters retargeted to goose + Buzz. |
| `automations/benny/` | reference only | GitHub/App-specific automation; Buzz port tracked as an issue. `PORT-GAP`. |
| `skills/poteto-mode/scripts/watch-pr` | reference only | TypeScript GitHub watcher; works when `gh` is available, Buzz-native variant tracked as an issue. |

## Known gaps

- No sticky modes in goose. The recipe must be invoked per run, or the skill loaded per session.
- No per-subagent model entitlement detection. `setup-pstack` asks the user for slugs instead of enumerating them.
- `cursor-team-kit` (`deslop`, `control-cli`, `control-ui`) has no goose equivalent. Steps that reference it are optional no-ops until ported.
- Buzz-native `watch-pr` and benny automations are not yet written.

## Syncing upstream

First executed for 0.14.8 → 0.15.2 (commit `b3b4ebf`); the 0.15.2 → 0.15.23 round ran the same steps in a worktree with diff3 markers (`<<<<<<< port` / `||||||| upstream-<pin>` / `>>>>>>> upstream-<new>`). The process:

1. Sparse-fetch upstream and diff the pin: `git diff --name-status <pin> origin/main -- pstack/`.
2. Classify each changed file: if our copy equals upstream at the old pin, overwrite verbatim (`git show origin/main:pstack/<f>`). Otherwise three-way merge with `git merge-file` (ours, base = upstream at old pin, theirs = upstream new). Files upstream deleted get deleted; check nothing references them.
3. Resolve conflict hunks by base side, then re-apply the adaptations from the mapping table as targeted edits: our side where the text is a goose rewrite (setup-pstack, poteto-mode subagent defaults, transcript paths), their side plus substitutions where upstream rewrote prose (model slugs → `inherit-parent`, `Task` → `delegate`, `/loop` → scheduled runs + `PORT-GAP`).
4. Sweep for reintroduced Cursor-isms (`subagent_type`, `AskQuestion`, `.cursor/rules`, model slugs, `/loop`, `agent-transcripts`). Only `PORT-GAP` notes, this file, optional cursor-team-kit references, and real on-disk paths may hit.
5. Validate: `goose recipe validate` on all YAMLs, `goose skills list` from the repo (count should match `ls skills/ | wc -l`), frontmatter keys `name` + `description` only.
6. Update the pin above and the counts in this file and `README.md`. Commit, push.
