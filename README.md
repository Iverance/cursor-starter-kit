# Cursor Starter Kit

A ready-to-clone full-stack starter that ships with [Cursor Agent Skills](https://cursor.com/docs/skills) preconfigured. Clone it, open in Cursor, and the agent auto-discovers the skills on workspace load.

## Skills included

Located in `.cursor/skills/` — each is a folder with a `SKILL.md` (plus optional `scripts/`, `references/`, `assets/`).

| Skill | What it does |
|---|---|
| `saving-workspace-context` | Persists research, decisions, and learnings to workspace files across sessions. |
| `grinding-until-pass` | Loops fix → run → check until tests/build/lint are green. |
| `detecting-port-conflicts` | Diagnoses `EADDRINUSE`/port conflicts and resolves them. |
| `recording-browser-flow-as-test` | Records a browser flow and emits a Playwright test. |
| `tdd` | Red-green-refactor test-driven development workflow. |
| `grill-me` | Interviews you to stress-test a plan or design. |
| `caveman` | Ultra-compressed, terse communication mode. |

`example-skill/` is a template — copy it to author your own.

## Adding a skill

```
.cursor/skills/
└── <skill-name>/
    ├── SKILL.md        # required: `name` + `description` frontmatter
    ├── scripts/        # optional
    ├── references/     # optional
    └── assets/         # optional
```

See `.cursor/skills/README.md` for the full frontmatter reference.
