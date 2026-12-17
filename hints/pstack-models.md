# pstack model configuration. One line per role. Delete a line to fall back to the skill default.
# `inherit-parent` or `auto` as a value: the role runs on the parent session's model (omit `model` on `delegate`). Alias entries in a panel list still count toward its fan-out.
# IMPORTANT — delegate tool param wants the BARE model: pass model=glm-5-3 (+provider=custom_maple), not the prefixed form. `provider/model` only parses in recipe `settings:`; as a delegate model string it is stored verbatim and the API 400s (observed 2026-10-15, session 20261015_13).
# recipe pin sync: gt-builder.yaml and gt-sleuth.yaml carry hard pins matching this chart (marked "chart-pinned"); gt-architect/planner/proto/scribe are deliberately unpinned (inherit-parent roles). When editing this chart, update those pins/comments too.
# Tiered chart set via setup-pstack on 2026-10-14 after a live kimi vs glm-5-3-flash trial (quality draw, flash 3x faster, rare silent miss caught by dispatcher rules).
# budget: large (xhigh)
feature, refactoring: custom_maple/glm-5-3
bug-fix: custom_maple/glm-5-3
perf-issue: custom_maple/glm-5-3
hillclimb: inherit-parent
judgment and prose: inherit-parent
hardest tasks: inherit-parent
how explorer: custom_maple/glm-5-3-flash
how explainer: inherit-parent
why investigators: custom_maple/glm-5-3-flash
why synthesizer: inherit-parent
reflect tooling: inherit-parent
reflect judgment, divergent, synthesizer: inherit-parent
arena runners: inherit-parent
arena cross-judge pool: inherit-parent
swarm workers: custom_maple/glm-5-3-flash
architect runners: inherit-parent
interrogate reviewers: inherit-parent
