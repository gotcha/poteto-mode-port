# pstack model configuration for goose. One line per role.
# Install: copy to ~/.config/goose/pstack-models.md and reference it from your
# global ~/.config/goose/.goosehints, or paste these lines into a project
# .goosehints. The setup-pstack skill maintains this file for you.
#
# Value formats:
#   inherit-parent | auto   -> the role runs on the parent session model
#                              (omit `model` on the delegate call). Default.
#   provider/model          -> explicit goose provider and model slug you have
#                              configured (e.g. anthropic/claude-opus-4-5).
# Panel roles take a comma-separated list; one delegate runs per entry, and
# alias entries in a panel list still count toward its fan-out.
# `arena cross-judge pool` is a list, but arena selects one value from it whose
# model family differs from the parent's when possible.
# `swarm workers` is the default model for every worker unless a race or
# comparison assigns another model per arm.
#
# Delete a line to fall back to the skill default (also inherit-parent in this
# port). Never write a provider/model pair you have not confirmed works in
# `goose providers` / your goose config.

feature, refactoring: inherit-parent
bug-fix: inherit-parent
perf-issue: inherit-parent
hillclimb: inherit-parent
judgment and prose: inherit-parent
hardest tasks: inherit-parent
how explorer: inherit-parent
how explainer: inherit-parent
how critics: inherit-parent
why investigators: inherit-parent
why synthesizer: inherit-parent
reflect tooling: inherit-parent
reflect judgment, divergent, synthesizer: inherit-parent
arena runners: inherit-parent
arena cross-judge pool: inherit-parent
swarm workers: inherit-parent
architect runners: inherit-parent
interrogate reviewers: inherit-parent
