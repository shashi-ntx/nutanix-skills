# nutanix-skills

Shared skills repository for Nutanix contributors.

## Repository Structure

Each skill lives under `skills/<skill-name>/` and must include a `SKILL.md` file.

```text
skills/
  <skill-name>/
    SKILL.md
    references/      # optional
    scripts/         # optional
```

## Current Skills

- `pulse-telemetry`

## Install with Skills CLI

```bash
# List skills in this repo
npx skills add <github-owner>/nutanix-skills --list

# Install one skill
npx skills add <github-owner>/nutanix-skills --skill pulse-telemetry
```

## Contribution Guidelines

1. Add your skill to `skills/<skill-name>/`.
2. Ensure `SKILL.md` includes YAML frontmatter with:
   - `name` (lowercase, numbers, hyphens)
   - `description` (what it does and when to use it)
3. Keep links inside your skill folder relative (for example, `references/foo.md`).
4. Add or update this README to list your skill.
