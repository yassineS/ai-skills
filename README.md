# ai-skills

A personal repository of [Claude Skills](https://www.anthropic.com/news/skills) — modular, model-invoked instructions that extend Claude's behaviour for specific tasks.

Skills live under `skills/`, each in its own folder:

```
skills/
└── skill-name/
    ├── SKILL.md       # frontmatter + body; loaded into Claude's context on demand
    └── references/    # optional supporting material the skill can read as needed
```

## Skills

| Skill | What it does |
| --- | --- |
| [`science-writing-draft`](skills/science-writing-draft/SKILL.md) | Draft stylish, readable prose for sections of a bioinformatics paper. |
| [`science-writing-edit`](skills/science-writing-edit/SKILL.md) | Edit and rewrite existing paper prose for clarity and style. |
| [`science-writing-review`](skills/science-writing-review/SKILL.md) | Give diagnostic feedback on paper prose without rewriting it. |

## Installation

### With [`skills.sh`](https://skills.sh) (`npx skills`)

Install all skills globally for every detected agent:

```sh
npx skills add yassineS/ai-skills --all -g
```

Pick a specific skill and/or agent:

```sh
npx skills add yassineS/ai-skills --skill science-writing-draft --agent claude-code -g
```

List what's available before installing:

```sh
npx skills add yassineS/ai-skills --list
```

### Claude Desktop

`npx skills` doesn't target the Claude Desktop app. Instead, download a `.skill` archive from the [latest release](https://github.com/yassineS/ai-skills/releases/latest) and upload it in **Settings → Capabilities → Skills**.

### Manually

Clone and copy any skill folder into your Claude skills location:

- **Project-scoped:** `<project>/.claude/skills/<skill-name>/`
- **User-scoped:** `~/.claude/skills/<skill-name>/`

```sh
git clone https://github.com/yassineS/ai-skills.git
cp -r ai-skills/skills/science-writing-draft ~/.claude/skills/
```

## Conventions

- Skill names use kebab-case and match the `name:` field in their frontmatter.
- `SKILL.md` frontmatter must include `name` and `description`. The `description` is what Claude reads when deciding whether to invoke the skill, so it should be specific about *when* to trigger.
- Supporting files live under `references/` and are pulled in by the skill body as needed, keeping the up-front context small.

## Licence

MIT.
