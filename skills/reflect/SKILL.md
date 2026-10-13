---
name: reflect
description: Spawn three parallel review subagents over the active transcript, surface learnings, and route each to a concrete edit on an existing skill. Use when the user says reflect.
---

# Reflect

Mine the current conversation for durable learnings, then route them into skill edits.

Invoke when the user says "reflect" or "/reflect". Skip when the conversation is trivial, off-topic, or already covered by an existing skill the parent followed correctly. One-offs are not learnings.

## 1. Locate the active transcript

Before fanning out, find this conversation's session file. Goose sessions live under `~/.config/goose/sessions/`; match by working directory and recency. When running inside Buzz, `buzz messages get --channel <UUID>` is the shared record. Do not read sessions from unrelated projects. That crosses workspace boundaries and reads private chats.

```bash
ls -t ~/.config/goose/sessions/*.jsonl 2>/dev/null | head -10
```

Goose sessions are flat `.jsonl` files under `~/.config/goose/sessions/`; order by real modification time, never by name. For each candidate, read the first JSONL line. Take the file whose `message.content[0].text` contains the conversation's opening user prompt. If none matches, pass a tight digest of the session instead.

## 2. Spawn three reviewers in parallel

One message, three `delegate` calls with `async: true`. Reviewers need MCP extension access to look up the tickets, chat threads, and observability traces the transcript references; run them where the relevant extensions stay enabled. The prompt forbids file writes; the parent applies edits.

Each reviewer and the synthesizer name a role line in `~/.config/goose/pstack-models.md` and a default. Set `model` on the `delegate` call to that line's value, or to the default if the file or the line is missing. Leave `model` unset when the value is `auto` or `inherit-parent`. If the `delegate` call rejects a slug, use the default and say so. If it rejects the default, use the closest valid slug of the same family from the error message.

| Lens | Role line | Default `model` | Prompt template |
|---|---|---|---|
| Judgment | `reflect judgment, divergent, synthesizer` | `inherit-parent` | `references/judgment-reviewer.md` |
| Tooling | `reflect tooling` | `inherit-parent` | `references/tooling-reviewer.md` |
| Divergent | `reflect judgment, divergent, synthesizer` | `inherit-parent` | `references/divergent-reviewer.md` |

Pass each template verbatim, substituting the transcript path or digest where marked. Reviewers return findings in the delegate results; collect them with `load(source: "<task_id>")`.

## 3. Synthesize

One `delegate` call, `model` from the `reflect judgment, divergent, synthesizer` line (default `inherit-parent`; omit `model` in that case). It spot-verifies citations through MCP extensions; run it where those stay enabled. Pass `references/synthesizer.md` verbatim, with each reviewer's full output inlined where marked. It returns an Accepted / Rejected / Backlog list.

## 4. Structural enforcement check

Move any Accepted item that a lint rule, script, metadata flag, or runtime check would enforce more reliably to Backlog. See the **encode-lessons-in-structure** principle skill.

## 5. Apply

Present the synthesizer's full Accepted / Rejected / Backlog output and wait for explicit approval before applying any Accepted edit. The user picks the subset and may redirect routings. Skill changes affect every future agent in the org. Do not auto-apply.

File each Backlog item to your team's devex or backlog tracker without waiting. Only the Accepted list waits for approval.

Follow each approved row's Routing exactly:

- Trivial existing-skill edit (a one-line bullet, a tightened sentence, a stale fact corrected): the parent does it directly.
- Substantive existing-skill edit (a new section, a new pattern table, more than ~10 lines): follow the **authoring-a-skill** playbook (`poteto-mode/playbooks/authoring-a-skill.md`) draft / test / iterate loop. PORT-GAP: goose has no built-in `create-skill`; the playbook carries the rules.
- `tune description: <skill path>` (the skill exists but didn't trigger when it should have): rewrite the frontmatter `description` per the authoring-a-skill playbook's description guidance, then test trigger matching in a fresh session.
- `new skill via create-skill: <kebab-name>`: author the SKILL.md directly per the authoring-a-skill playbook. Do not invent the shape ad hoc.

If your environment ships a SKILL.md validator, run it on every touched skill before declaring done.

## 6. Summarize for the user

Short list, no preamble:

- Edits applied: `<skill path>`. What changed, one line each.
- New skills created: `<skill path>`. One line each (rare).
- Backlog filed to the devex tracker: `<issue title>` (`<tags>`). One line each.
- Dropped: one line per rejected finding + reason from the synthesizer.
