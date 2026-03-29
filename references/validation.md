# Validation Checklist

## Syntax and smoke tests

Run these from `feishu-memory-ingress/` when touching the memory pipeline:

```bash
npm run check
npm run query -- "test"
npm run prompt -- "test"
```

## Skill packaging

Validate the skill before publishing:

```bash
python3 /path/to/package_skill.py /path/to/skill-folder
```

## Git hygiene

- Check `git status` before and after edits.
- Commit only the skill files and references that belong in the package.
