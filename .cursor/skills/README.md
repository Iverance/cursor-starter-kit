# Cursor Skills

Cursor auto-discovers skills from this directory on workspace load. Each skill is a
folder containing a required `SKILL.md` and optional `scripts/`, `references/`, and
`assets/` subfolders.

```
.cursor/skills/
└── <skill-name>/
    ├── SKILL.md        # required — frontmatter + instructions
    ├── scripts/        # optional — executable helpers
    ├── references/     # optional — docs the agent can read on demand
    └── assets/         # optional — templates, images, fixtures
```

## SKILL.md frontmatter

| Field                      | Required | Purpose                                                        |
|----------------------------|----------|----------------------------------------------------------------|
| `name`                     | yes      | Identifier. Lowercase letters, numbers, hyphens only.          |
| `description`              | yes      | What the skill does and when to use it (drives auto-invoke).   |
| `paths`                    | no       | Glob(s) limiting the skill to matching files.                  |
| `disable-model-invocation` | no       | `true` → only runs when called explicitly as `/<name>`.        |
| `metadata`                 | no       | Arbitrary key-value pairs.                                     |

Skills are also discovered from `.agents/skills/` (project) and `~/.cursor/skills/`,
`~/.agents/skills/` (global). Commit this folder so the whole team shares the same skills.

See `example-skill/` for a working template.
