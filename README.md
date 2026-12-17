# pstack, ported to goose

> Unofficial Goose port maintained by Godefroid Chapelle. Upstream pstack is by Lauren Tan.

i'm [poteto](https://x.com/poteto). i'm not a president or ceo, but i've worked with millions of lines of code at Meta, Netflix, and Cursor. i'm also on the react core team where i help build and maintain react compiler.

there's a growing sense that ai writes too much slop code. i agree. i don't want to ship like a team of twenty slop artists. throughput without quality is not a goal i aspire to. if you want to go fast, go deep first.

**pstack is my answer.** these are the same skills i use everyday to ship high quality code. this turns your agent into a real engineering team. the goal is not to maximize loc, in fact it's the opposite. pstack helps you write less, but higher quality code.

**pstack gives you fearless parallelism.** when you can go deep on one agent and trust it to write good, verifiable code, you can truly parallelize with confidence. start multiple agents up with `poteto-mode` and trust that they'll apply rigorous engineering principles to their work.

this repo is the **goose port** of the [Cursor pstack plugin](https://github.com/cursor/plugins/tree/main/pstack). same skills, same playbooks, retargeted to goose primitives: recipes, skills, the `delegate` tool, `.goosehints`, and extensions. see [PORTING.md](./PORTING.md) for the mapping and the known gaps.

fork it. improve it. make it yours. PRs are welcome!

## install

```bash
git clone <this repo>
cd poteto-mode-port

# install the skills (goose discovers them by description)
mkdir -p ~/.config/goose/skills
for d in skills/*/; do ln -sfn "$PWD/$d" ~/.config/goose/skills/"$(basename "$d")"; done

# optional: model-per-role config (run the setup-pstack skill instead if you prefer)
cp hints/pstack-models.md ~/.config/goose/pstack-models.md

# optional: the subagents (poteto-agent, comment-sicko, the gt team)
mkdir -p ~/.config/goose/recipes
cp agents/*.yaml ~/.config/goose/recipes/
```

goose skills use the same `SKILL.md` format as Cursor, so the skills install as-is. the mode itself runs as a recipe.

working on this repo itself needs no install: the committed `.goose/skills -> ../skills` symlink makes goose discover all 54 skills project-locally the moment you open the repo (53 upstream, plus the goose-native [`dr-eggbot`](./skills/dr-eggbot/SKILL.md)).

## get started

two steps:

1. run the [`setup-pstack`](./skills/setup-pstack/SKILL.md) skill, pick a reasoning budget, and choose which models you want (or skip it; every role defaults to `inherit-parent`).
2. use [`poteto-mode`](./skills/poteto-mode/SKILL.md) whenever you're doing anything that requires rigor: `goose run --recipe recipes/poteto-mode.yaml`, or load the skill in an interactive session and describe the task.

new here? the [pstack guide](./docs/guide/README.md) walks you through a first real task, from setup and prompting through verification and overnight runs. stuck, or unsure which skill fits? ask [`/poteto-help`](./skills/poteto-help/SKILL.md).

that's it. the other skills are situational; the mode skill uses them for you as needed. out of the box every role runs on your parent session model (`inherit-parent`) until you configure slugs per role with `setup-pstack`; panel skills (how, arena, architect, interrogate, reflect) fan out one delegate per configured entry, so multi-model diversity starts the moment you give a role a list.

## usage

use [`poteto-mode`](./skills/poteto-mode/SKILL.md) at the start of a task. it reads your request, picks from a set of playbooks, and runs the other skills as the steps need them.

```
goose run --recipe recipes/poteto-mode.yaml --params task="this pr has a subtle bug where the scroll drifts every 750ms even when idle. repro first, then fix and verify."
```

in an interactive session, just say "use poteto-mode: ..." and goose loads the skill by description match.

<details>
<summary>the twenty-three playbooks</summary>

| playbook | for |
|---|---|
| [investigation](./skills/poteto-mode/playbooks/investigation.md) | a read-only question. how does x work, why was y built this way, are we sure. |
| [bug fix](./skills/poteto-mode/playbooks/bug-fix.md) | reproduce a defect, root-cause it, and fix with runtime evidence. |
| [perf](./skills/poteto-mode/playbooks/perf-issue.md) | trace a measured slowness and improve it against a baseline. |
| [hillclimb](./skills/poteto-mode/playbooks/hillclimb.md) | sustained, scientific improvement of one metric against a target, looping hypotheses with before/after measurement and one commit per accepted win. |
| [runtime forensics](./skills/poteto-mode/playbooks/runtime-forensics.md) | diagnose a live symptom (leak, idle-cpu spin, glitch) from instrumentation. |
| [trace forensics](./skills/poteto-mode/playbooks/trace-forensics.md) | diagnose a captured profiling artifact (cpuprofile, trace, spindump, heap snapshot). |
| [feature](./skills/poteto-mode/playbooks/feature.md) | new or changed behavior, built from a named data shape. |
| [refactoring](./skills/poteto-mode/playbooks/refactoring.md) | a behavior-preserving change to structure or shape. |
| [prototype](./skills/poteto-mode/playbooks/prototype.md) | a throwaway sketch to make a design or behavioral decision cheaply, or to settle an empirical fork by observing it. |
| [visual parity](./skills/poteto-mode/playbooks/visual-parity.md) | pixel-exact ui equivalence between two implementations. |
| [authoring a skill](./skills/poteto-mode/playbooks/authoring-a-skill.md) | writing or editing a SKILL.md. |
| [eval](./skills/poteto-mode/playbooks/eval.md) | test how a skill or prompt change affects agent behavior, blinded. |
| [babysit](./skills/poteto-mode/playbooks/babysit.md) | drive a pr or a stack to merge-ready: conflicts, review threads, ci. |
| [shipping](./skills/poteto-mode/playbooks/shipping.md) | independently verify a green stack, then land the contiguous verified run bottom-up. |
| [autonomous run](./skills/poteto-mode/playbooks/autonomous-run.md) | drive a long task to completion without stopping. |
| [orchestrate](./skills/poteto-mode/playbooks/orchestrate.md) | a standing project handed to one coordinator chat: multi-day, many stacked prs, fleets of subagents. |
| [autopilot-full](./skills/poteto-mode/playbooks/autopilot-full.md) | run independent prs to merged with one owner per pr and a root swarm verdict on each round, from the code-ready head on. |
| [autopilot-stack](./skills/poteto-mode/playbooks/autopilot-stack.md) | build and verify one linear base-branch stack for the operator to review and land. |
| [session pickup](./skills/poteto-mode/playbooks/session-pickup.md) | resume or take over a prior agent's in-flight work. |
| [pause safely](./skills/poteto-mode/playbooks/pause-safely.md) | suspend in-flight work cleanly so it can be resumed later. |
| [multi-phase plan](./skills/poteto-mode/playbooks/multi-phase-plan.md) | work that spans phases or stacked PRs. |
| [worktree cleanup](./skills/poteto-mode/playbooks/worktree-cleanup.md) | reclaim disk by pruning merged or abandoned worktrees and stale ios simulators, safety-gated. |
| [opening a pr](./skills/poteto-mode/playbooks/opening-a-pr.md) | open a ready pr from small ordered commits with a conventional commits title and a briefing-style body. invoked at the end of every other playbook. |

</details>

when invoked it:

1. matches your task to a [playbook](./skills/poteto-mode/playbooks/) and opens a todo list whose first items are its steps, copied in verbatim.
2. routes to the other skills as the steps fire.
3. writes unslopped replies framed for the consumer and the maintainer.

the full rules and playbooks live in [`skills/poteto-mode/SKILL.md`](./skills/poteto-mode/SKILL.md).

to keep [`poteto-mode`](./skills/poteto-mode/SKILL.md) on across turns, load the skill (or run the recipe) and it stays in context every turn, applying itself when a playbook matches or the task needs rigor and staying out of the way otherwise. a bare mention attaches it to one message only. PORT-GAP: cursor's `/`-menu custom-mode mechanism (option+enter / alt+enter) has no goose analogue, so a fresh session re-enters the mode by loading the skill or re-invoking the recipe. say so to opt out.

for long hands-off runs, schedule the recipe (cron, CI, or a Buzz workflow trigger) instead of Cursor's `/loop`; the autonomous-run playbook was written for exactly this shape.

## skills

[`poteto-mode`](./skills/poteto-mode/SKILL.md) runs most of these for you when a step needs them (`how`, `why`, `architect`, `arena`, `swarm`, `interrogate`, `unslop`, `no-comments`, `technical-writing`, `tdd`, and the principles). the table below is for when you want one directly:

```
how do we cancel runs? do we have an n+1 when we look up every run to cancel?
```

```
use the interrogate skill to review this pr.
```

<details>
<summary>all skills</summary>

| skill | use it when |
|---|---|
| [`poteto-mode`](./skills/poteto-mode/SKILL.md) | default entry point for any non-trivial task. |
| [`poteto-help`](./skills/poteto-help/SKILL.md) | you're new to pstack, or unsure which skill, playbook, or principle fits. finds out what you're trying to do, answers that part, and hands you a prompt to type. runs only when you ask for it by name. |
| [`in-your-own-words`](./skills/in-your-own-words/SKILL.md) | you want the agent to play back your goal and the problem before it starts. runs only when you ask for it by name. |
| [`how`](./skills/how/SKILL.md) | you want a walkthrough of how a subsystem works. |
| [`why`](./skills/why/SKILL.md) | you want to know why something was built this way. discovers available extensions at run time and queries each evidence category in parallel (source control, issue tracker, long-form docs, real-time chat, infra observability, error tracking, analytics warehouse). |
| [`recall`](./skills/recall/SKILL.md) | you're starting or resuming work and want your recent context on a topic rebuilt from your own session history and the shared record, handed back as a tight current-state brief. |
| [`ketchup`](./skills/ketchup/SKILL.md) | you want what changed in this chat since your last message, in a short reply built on real visuals, with just enough context on each action item to make the call. |
| [`blast-radius`](./skills/blast-radius/SKILL.md) | you have a small-looking change and want to know what else it could break, with the one fact it's safe because of proven by running code, not asserted. |
| [`architect`](./skills/architect/SKILL.md) | you're about to write code that crosses a function boundary and want the caller's usage, types, and module shape settled first. |
| [`arena`](./skills/arena/SKILL.md) | you want N parallel attempts at the same thing, then to grab the best parts of each. |
| [`swarm`](./skills/swarm/SKILL.md) | you want N parallel workers across different slices or races, then one aggregated report. |
| [`interrogate`](./skills/interrogate/SKILL.md) | you have a diff and want different models to try to break it, including a strict code-quality lens. |
| [`automate-me`](./skills/automate-me/SKILL.md) | you want your own `-mode` skill, drafted from how you've actually worked. |
| [`dr-eggbot`](./skills/dr-eggbot/SKILL.md) | you want a new Buzz agent designed for you: a few preference questions, then an owner-reviewed draft via `buzz agents draft-create`. goose-native port of poteto's grokbot template. |
| [`make-bot-ui`](./skills/make-bot-ui/SKILL.md) | you want a page or dashboard whose buttons wake a bot over a webhook, including the sender-key handoff and Tailscale. |
| [`setup-pstack`](./skills/setup-pstack/SKILL.md) | you want to pick which models pstack uses per role. writes a config file goose reads via hints. |
| [`reflect`](./skills/reflect/SKILL.md) | a long task landed and you want the recipe captured as a skill edit. |
| [`correct`](./skills/correct/SKILL.md) | you keep correcting agents for the same mistakes. mines history for mistake classes, fixes each at the highest level that works (architecture, then types, lint, and ci, then tests, with docs last), and keeps a table pairing each rule with what enforces it. |
| [`teach`](./skills/teach/SKILL.md) | you want to actually understand a change or subsystem, not just have it summarized. runs how + why and weaves one plain explanation, built up diagram by diagram. |
| [`tdd`](./skills/tdd/SKILL.md) | you're fixing a bug and there's a cheap local test path. write the failing test first, then the fix. |
| [`benchmark-checklist`](./skills/benchmark-checklist/SKILL.md) | you ran a benchmark or measured a speedup or regression. vets the number (limiter, tuning, errors, repeat runs, end-to-end relevance) before you report or act on it. |
| [`no-comments`](./skills/no-comments/SKILL.md) | strip comments before review; spawns Comment Sicko, fixes accepted findings, offers encodings for claimed constraints. |
| [`typescript-best-practices`](./skills/typescript-best-practices/SKILL.md) | you're reading or editing typescript. grounds the type-system-discipline principle in syntax. |
| [`figure-it-out`](./skills/figure-it-out/SKILL.md) | no bundled playbook fits. designs a rigorous, auditable playbook for the task. |
| [`show-me-your-work`](./skills/show-me-your-work/SKILL.md) | you want a reviewable decision trail. logs decisions to a tsv you can commit. |
| [`create-verification-skill`](./skills/create-verification-skill/SKILL.md) | your project has no scripted way to prove app behavior. generates a project-local verify skill with a feature map, for any language or platform. |
| [`maintain-verification-skill`](./skills/maintain-verification-skill/SKILL.md) | your verify skill's feature map has drifted from the app. source wave + one live pass, at most one PR of proven corrections. |
| [`unslop`](./skills/unslop/SKILL.md) | you're cleaning up writing. removes AI tells. |
| [`bro`](./skills/bro/SKILL.md) | you want the last message restated in plain human language, no jargon. |
| [`technical-writing`](./skills/technical-writing/SKILL.md) | layered doc standard (Diátaxis + Google developer style + STE + Global English) for docs, RFCs, readmes, PR descriptions, commit messages. |

</details>

### examples

mostly i invoke `poteto-mode` at the start of a task and let it route to a playbook. the other skills fire as the steps need them. a few i reach for directly.

<details>
<summary>all the examples</summary>

```
bug fix:           poteto-mode: this pr has a subtle bug where the scroll drifts every 750ms even
                   when idle. repro first, then fix and verify.
perf:              poteto-mode: a big list takes a second or two to load even though we virtualize.
                   run a cpu trace and tell me why.
feature:           poteto-mode: build a small feature behind a feature flag. verify it really works.
prototype:         poteto-mode: build two prototypes of the markdown renderer so we can compare.
                   spawn an agent for each.
multi-phase:       poteto-mode: open source these skills as a plugin. nothing internal leaks, work
                   in a temp dir, show me the dependency graph first.
overnight run:     poteto-mode: i'm going to bed. land the stack even if ci flakes. i want
                   everything merged by morning.
babysit:           poteto-mode: check on pr 123. anything outstanding?
visual parity:     poteto-mode: the row spacing is too tall when this flag is on. the second image
                   is correct. repro and fix until it matches.
figure it out:     poteto-mode: i'm stepping away. migrate every caller from the synchronous store
                   to the new async one, keeping behavior identical. i want to trust it was done
                   right when i'm back.
how:               how do we cancel runs? do we have an n+1 when we look up every run to cancel?
why:               why is this feature flag not on yet?
architect:         design this instrumentation to be high signal with no false positives. use the
                   architect skill first.
arena:             take my prompt to the arena verbatim. i want to compare their proposals
                   with yours.
swarm:             swarm: check every package under packages/ against its check.sh. one worker per
                   package. one report.
interrogate:       interrogate this pr.
tdd:               tdd this fix.
unslop:            can we unslop and tighten the new changes?
reflect:           reflect: that took too long. capture what we learned so the next run doesn't
                   repeat it.
correct:           correct
show-me-your-work: keep a decision trail i can review when i'm back.
automate-me:       automate-me
help:              poteto-help which skill should i use to review this branch?
```

</details>

## the `poteto-agent` and Comment Sicko subagents

[`poteto-mode`](./skills/poteto-mode/SKILL.md) runs in the chat that receives it, whether via the recipe or a loaded skill. that chat owns the playbook, the todo list, and every delegate spawn.

pstack also ships a subagent that runs my style end to end, as the wrapper for delegates spawned during a run. spawn it from a parent agent via `source: "poteto-agent"` on the `delegate` tool ([`agents/poteto-agent.yaml`](./agents/poteto-agent.yaml)). it reads `poteto-mode` in full, including its inline principles index, before doing any work. substituting a generic delegate skips that read and drifts. do not spawn `poteto-agent` to run the playbook itself.

[`poteto-mode`](./skills/poteto-mode/SKILL.md) and `poteto-agent` route through the same wrapper.

pstack also ships [Comment Sicko](./agents/comment-sicko.yaml), a read-only comment reviewer available as `source: "comment-sicko"`. usually invoke it through the [`no-comments`](./skills/no-comments/SKILL.md) skill, not directly.

## the gt team

goose-native, built with the [`dr-eggbot`](./skills/dr-eggbot/SKILL.md) factory from [the complete guide to pstack pt. 2](https://x.com/poteto/status/2097732320606507506) (*the art of supervising someone smarter than you*). six specialists, one job each, mapped to that post's pipeline — plus **gt-leader**, a Buzz agent that runs the team through the `delegate` tool and stays your single interaction point: you talk to gt-leader, gt-leader runs the factory floor and reports progress as phases land.

| subrecipe | one job |
|---|---|
| [`gt-sleuth`](./agents/gt-sleuth.yaml) | understand. restates the problem in its own words, then investigates with `how` / `why` / `recall` and answers with cited evidence only. never edits code. |
| [`gt-scribe`](./agents/gt-scribe.yaml) | specify by working backwards. writes the tutorial or readme first (`technical-writing` + `unslop`) and lets the interface fall out of it. never implements. |
| [`gt-architect`](./agents/gt-architect.yaml) | design. runs `architect`: competing sketches across model families, cross-judged, scrapped when proven wrong. never writes implementation bodies. |
| [`gt-proto`](./agents/gt-proto.yaml) | prototype. throwaway variants behind a switcher, driven for real, judged on screenshots and timings. output is always disposable. |
| [`gt-planner`](./agents/gt-planner.yaml) | plan. multi-phase execution plans of small, individually verifiable units that land as review-sized PRs. never writes abstract ceremony. |
| [`gt-builder`](./agents/gt-builder.yaml) | build and verify. implements against the settled sketch in poteto-mode style and proves it on the real artifact. never declares done on "it compiles". |

they are subrecipes, not standalone bots, on purpose: the post's inner loop (fan out, cross-judge, synthesize) wants function-call semantics, so the specialists return their briefs into gt-leader's context instead of each becoming an async conversation. install them with the `cp agents/*.yaml` step above and gt-leader (or any session) can route to them via `source: "gt-sleuth"` and friends.


## principles

twenty-four short skills, one principle each. `poteto-mode` indexes them inline and reads that index at task start. the standalone files are there so other skills can reference a principle by name, and so the index can point at the full rule for each.

<details>
<summary>all twenty-four principles</summary>

| principle | group | rule |
|---|---|---|
| [laziness-protocol](./skills/principle-laziness-protocol/SKILL.md) | core | Bias toward deletion and the smallest change that solves the problem. |
| [foundational-thinking](./skills/principle-foundational-thinking/SKILL.md) | core | Apply before writing logic: choosing core types and data structures, sequencing scaffold-vs-feature work, asking what concurrent actors share. Get the data structures right so downstream code becomes obvious. |
| [redesign-from-first-principles](./skills/principle-redesign-from-first-principles/SKILL.md) | core | Redesign as if the requirement had been a foundational assumption from day one, instead of bolting it on. |
| [attack-the-premise](./skills/principle-attack-the-premise/SKILL.md) | core | Apply when two or more fixes that share one premise have failed the same gate. Take a census of which actors hold the imbalance before the next fix, then question the premise instead of writing another fix that assumes it. |
| [subtract-before-you-add](./skills/principle-subtract-before-you-add/SKILL.md) | core | Remove dead weight, redundant validators, and stub references first, then build on the simpler base. |
| [minimize-reader-load](./skills/principle-minimize-reader-load/SKILL.md) | core | Count layers between question and answer, and hidden state in the reader's head; collapse one-caller wrappers and shrink mutable scope. |
| [outcome-oriented-execution](./skills/principle-outcome-oriented-execution/SKILL.md) | core | Apply during planned rewrites and migrations with explicit phase boundaries. Converge on the target architecture; don't preserve smooth intermediate states with throwaway compatibility code. |
| [experience-first](./skills/principle-experience-first/SKILL.md) | core | Choose user delight over implementation convenience; ship fewer polished features over more rough ones. |
| [exhaust-the-design-space](./skills/principle-exhaust-the-design-space/SKILL.md) | core | Build 2-3 competing prototypes and compare side by side before committing. |
| [build-the-lever](./skills/principle-build-the-lever/SKILL.md) | core | Apply to any non-trivial work, not just bulk work: edits, migrations, analyses, checks. Build the tool that does it or proves it (codemod, script, generator, or a skill your subagents follow) instead of working by hand. The tool is the artifact a reviewer can rerun. |
| [model-the-domain](./skills/principle-model-the-domain/SKILL.md) | architecture | Encode the domain in a structure instead of scattered conditionals. |
| [boundary-discipline](./skills/principle-boundary-discipline/SKILL.md) | architecture | Concentrate guards at system boundaries (CLI, config, network, external APIs); trust internal types and keep business logic in pure functions. |
| [type-system-discipline](./skills/principle-type-system-discipline/SKILL.md) | architecture | Make illegal states unrepresentable, brand semantic primitives, parse external data at boundaries, refuse to lie to the compiler, exhaust variants, derive from authoritative schemas. |
| [make-operations-idempotent](./skills/principle-make-operations-idempotent/SKILL.md) | architecture | Converge to the same end state regardless of partial prior runs. |
| [migrate-callers-then-delete-legacy-apis](./skills/principle-migrate-callers-then-delete-legacy-apis/SKILL.md) | architecture | Migrate callers and delete the old API in the same wave instead of preserving compatibility layers. |
| [separate-before-serializing-shared-state](./skills/principle-separate-before-serializing-shared-state/SKILL.md) | architecture | Eliminate the sharing first; serialize structurally only when one shared writer is a real invariant. |
| [prove-it-works](./skills/principle-prove-it-works/SKILL.md) | verification | Apply after completing a task, before declaring done. Verify against the real artifact (run the feature, read the actual value, inspect the diff), not a proxy, self-report, or 'it compiles.'. |
| [fix-root-causes](./skills/principle-fix-root-causes/SKILL.md) | verification | Trace each symptom to its root cause and fix it there; reproduce first, ask why until you reach it, resist nil-check guards that silence crashes. |
| [sequence-verifiable-units](./skills/principle-sequence-verifiable-units/SKILL.md) | verification | Apply to multi-step work (sweeps, migrations, runs of similar edits) and to how you stack commits and PRs. Break work into small units that each end in a verifiable state, check each before the next, and order delivery so the sequence proves itself to a reviewer. |
| [test-behavior-not-implementation](./skills/principle-test-behavior-not-implementation/SKILL.md) | verification | Apply when you write, change, or keep a test. Call the code the way its users do and assert the result they observe against a literal expected value. If the test would still pass when every imported function returns undefined, rewrite the assertion or delete the test. |
| [explain-the-number](./skills/principle-explain-the-number/SKILL.md) | verification | Apply before you trust, report, or act on a number you measured: a speedup, a regression, a throughput, a latency, or an eval result. Find what limits it, and rule out that it measured something other than the work you think. |
| [guard-the-context-window](./skills/principle-guard-the-context-window/SKILL.md) | delegation | Route bulk to subagents; keep summaries in the main thread, not raw payloads. |
| [never-block-on-the-human](./skills/principle-never-block-on-the-human/SKILL.md) | delegation | Proceed, present the result, let the human course-correct after the fact; reserve confirmation for irreversible actions. |
| [encode-lessons-in-structure](./skills/principle-encode-lessons-in-structure/SKILL.md) | meta | Encode the rule as a lint, metadata flag, runtime check, or script instead of more text. |

</details>

## not shipped here

a few things `poteto-mode` references but this port doesn't bundle:

- `/deslop` and the `control-cli` / `control-ui` skills ship in the Cursor-only `cursor-team-kit` plugin and have no goose port yet. steps that reference them are marked optional and no-op until someone ports them.
- Cursor's built-in `/create-skill` and `/babysit` have no goose analogue; inside `poteto-mode`, the [babysit playbook](./skills/poteto-mode/playbooks/babysit.md) covers pr-status requests, and the authoring-a-skill playbook covers skill authoring.

## why are there no planning skills?

goose already has plan-oriented recipes and pstack covers the rest. but personally, i don't believe in planning. the best spec is code. if you do want to make a plan, [`poteto-mode`](./skills/poteto-mode/SKILL.md) covers it, but it's not a default.

## make it yours

`poteto-mode` is my style. you may not want exactly that.

load the [`automate-me`](./skills/automate-me/SKILL.md) skill. it mines your recent sessions, drafts a `<your-name>-mode` skill from how you've actually worked, and routes through pstack underneath. you keep pstack as the base and end up with your own routing skill alongside `poteto-mode`.

models are configurable too. run [`setup-pstack`](./skills/setup-pstack/SKILL.md). it writes `~/.config/goose/pstack-models.md`, a small config mapping each role (code, judgment, the review panels) to a model. every skill reads it and falls back to `inherit-parent` when the file is absent, so you override only what you want.

when a default changes, a rule written before the change still pins the old default. delete those role lines, or delete the file, then run `/setup-pstack` again. a rerun keeps any role whose model differs from the default.

## automations

pstack also ships a dormant [benny automation pack](./automations/benny/). benny triages issue reports, then reproduces and fixes confirmed bugs with real ui evidence. its files are not registered as skills.

`PORT-GAP:` benny is Cursor/GitHub-based upstream. the Buzz-native port (Buzz issues and workflows as triggers, goose recipes as runners) is tracked as a project issue; until then these files document the design.

## license

MIT. upstream by [Lauren Tan (poteto)](https://github.com/cursor/plugins/tree/main/pstack); see [LICENSE](./LICENSE).

`dr-eggbot` is a port of poteto's separate Grokbot template. I could not find a license for that template. This repository includes the port under the MIT license in good faith because pstack is MIT-licensed. That choice does not establish that the original Grokbot template has an MIT license.
