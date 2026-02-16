# Custom Copilot Skills

This repository contains custom skills for GitHub Copilot CLI using the Claude skills format.

## Structure

```
skills/
├── examples/           # Example skill implementations
├── templates/          # Skill template for quick creation
└── your-skill-name/    # Your custom skills
    └── SKILL.md        # Skill definition (required)
```

## Installation

To use these skills with GitHub Copilot CLI, symlink them to `~/.claude/skills/`:

```bash
# Link individual skills
ln -s "$(pwd)/skills/your-skill-name" ~/.claude/skills/

# Or link all skills
for skill in skills/*/; do
  [ -f "$skill/SKILL.md" ] && ln -s "$(pwd)/$skill" ~/.claude/skills/
done
```

## Creating a Custom Skill

1. Copy the template: `cp -r skills/templates/skill-template skills/my-skill`
2. Edit `skills/my-skill/SKILL.md`
3. Define the frontmatter (name, description)
4. Write clear instructions for the agent
5. Symlink to `~/.claude/skills/my-skill`

## Skill Format

Each skill is a directory containing `SKILL.md` with:
- **YAML frontmatter** - name and description
- **Instructions** - Detailed agent behavior and guidance
- **Examples** - When to use, what NOT to use it for
- **Implementation details** - Step-by-step process

See `skills/templates/skill-template/SKILL.md` for the full template.
