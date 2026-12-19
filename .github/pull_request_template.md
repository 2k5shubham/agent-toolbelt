## What does this add or change?
<!-- e.g. "Adds the `api-design-review` skill" -->

## Checklist

### Skill changes
- [ ] Skill lives in `skills/<kebab-case-name>/SKILL.md` with `name` (same as folder) and `description`
- [ ] The description says what it does **and when to use it**
- [ ] I ran `python3 scripts/validate_skills.py --refresh` and committed the generated `rule.mdc`
- [ ] I tried the skill with a real agent and it worked
- [ ] Content is original (or properly attributed and compatibly licensed)
- [ ] I added a row to the skills table in `README.md`

### Script and test changes
- [ ] I ran `python3 -m unittest discover -s tests` and `python3 scripts/validate_skills.py` (no `--refresh`)

Docs-only PRs do not need a skill demo or the skill checklist above.

## How did you test it?
<!-- Which agent, which task, what happened -->
