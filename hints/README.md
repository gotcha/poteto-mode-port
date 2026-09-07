# hints/

goose replacements for upstream's `.cursor/rules` layer.

## pstack-models.md

Per-role model configuration. The pstack skills read it and fall back to
`inherit-parent` when a line is absent.

Install:

```bash
cp hints/pstack-models.md ~/.config/goose/pstack-models.md
```

and add this line to your global `~/.config/goose/.goosehints` (or a project
`.goosehints` for repo-scoped overrides):

```
pstack model roles are configured in ~/.config/goose/pstack-models.md. Read it before any delegate fan-out and honor one delegate per configured entry for panel roles.
```

Or skip manual edits entirely: load the `setup-pstack` skill in goose and it
writes the file for you.
