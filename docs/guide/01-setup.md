# Set up pstack

In this page you install the skills, pick which models pstack uses, and run your first task. Setup is a clone plus a short conversation.

## Install the skills

Clone this repository, then copy or symlink its `skills/*` directories into `~/.config/goose/skills/` (or point goose at them another way):

```bash
git clone <this-repo-url>
cd poteto-mode-port
mkdir -p ~/.config/goose/skills
ln -s "$PWD"/skills/* ~/.config/goose/skills/
```

Run `goose skills list` and confirm the pstack skills show up.

The mode itself is a recipe. Invoke it from the shell with `goose run --recipe recipes/poteto-mode.yaml`, or load the `poteto-mode` skill inside an interactive session.

Optionally install the `hints/` content into your project's `.goosehints` (or `~/.config/goose/.goosehints` globally) so every session picks up the pstack defaults.

## Pick your models

Load the `setup-pstack` skill:

```text
load the setup-pstack skill
```

[`setup-pstack`](../../skills/setup-pstack/SKILL.md) asks which models you have access to (PORT-GAP: goose exposes no per-delegate model entitlement detection, so setup asks instead of enumerating), asks for a reasoning budget, shows you each role (code delegates, judgment, the review panels), and asks what you want. Answer inline. It writes `~/.config/goose/pstack-models.md`, a small config every pstack skill reads.

Roles left at `inherit-parent` ignore the budget: they run on your session's model at its own default effort. For a role you pin to an explicit model, `unlimited` lifts the model to its highest reasoning tier, and `medium` and `small` lower the reasoning and spend fewer tokens.

You only override what you care about. A role with no line in the file keeps the skill's default. To restore a default, delete that role's line. A rerun of the `setup-pstack` skill keeps any role whose model differs from the default. When a default changes, a config written before the change still pins the old default, so delete those role lines, or delete the file, then load the `setup-pstack` skill again.

You might be wondering what happens if you'd rather not pick models at all. Set a role to `inherit-parent` or `auto` and pstack omits `model` on the `delegate` call, so the delegated subagent inherits your parent session model. Both values mean the same thing, and neither is a model slug. For a panel role the value is a list, and one subagent runs per entry, so the list length sets the panel size. Setup also configures `swarm workers`, the default model for every `swarm` worker unless a race names a model for each arm.

## Accept the verification offer, or don't

At the end of setup, `setup-pstack` looks for a way to prove app behavior in your project, either a `verify-*` skill or an existing harness. If it finds neither, it offers once to generate one with [`create-verification-skill`](../../skills/create-verification-skill/SKILL.md).

Say yes and it writes `.goose/skills/verify-<app>/`, a project-local skill that teaches agents to drive your app the way a user does. It proves the skill works once before handing it over. Say no and setup moves on. You can load the `create-verification-skill` skill yourself any time. [Verify and ship](./06-verify-and-ship.md#create-a-project-verification-skill) covers it in depth.

If you're new to pstack, say yes. An agent that can check its own work keeps going until the check passes. An agent that can't hands every result back to you to check by hand. Of everything in this guide, the verification skill pays off the most.

After setup, start a new session. The model config applies to new sessions.

## Keep the cost in check

pstack spends extra tokens on subagents and review panels. That's the price of the rigor. To spend fewer:

- Load the `setup-pstack` skill again and pick a smaller reasoning budget or cheaper models. A strong model in the main chat with cheaper, faster models in the code roles is a good split.
- Set a role to `auto` or `inherit-parent` so it runs on the chat's own model.
- Shorten a panel list. Each entry runs one subagent.
- Save `poteto-mode` for work that needs rigor. A small, obvious edit doesn't.

## Run your first task

Pick something real but small, and describe it the way you'd describe it to a colleague:

```text
load the poteto-mode skill. add a --json flag to this command. text output stays byte-identical. verify both.
```

For a one-shot run from the shell, `goose run --recipe recipes/poteto-mode.yaml` with the goal as its instructions does the same thing.

Watch the todo list. Its first items are the matched playbook's steps copied in, the Feature playbook for this prompt. If `poteto-mode` skips a step, the step stays in the list with `skip: <reason>`, so you can see what it chose not to do.

From here you can type normal follow-ups. A loaded skill stays active for the session. PORT-GAP: Cursor's `mode: true` stickiness has no goose analogue, and a one-shot `goose run --recipe` does not persist the mode. Re-invoke the recipe or keep working in the session where the skill is loaded.

Next: [Route work through `poteto-mode`](./02-poteto-mode.md).
