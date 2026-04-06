# Claude Code Custom Skills — PR Review

Custom [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skills for automated pull request code review.

## Skills

### `/review-pr` (v1)

Lightweight PR review that analyzes the diff for:

- **Logic correctness** — race conditions, null handling, return mismatches
- **Edge cases & error handling** — missing validation, swallowed exceptions
- **Security patterns** — credentials in code, SQL injection, missing auth
- **Design & readability** — SRP violations, misleading names, duplication
- **FastAPI/SQLAlchemy specifics** — async session lifecycle, N+1 queries, missing migrations

### `/review-pr-v2` (v2)

Everything in v1, plus:

- **Dependency & import audit** — verifies every new import in production code has a matching entry in `dependencies` (not just `devDependencies`). Flags mismatches as CRITICAL since they cause deploy failures.
- **Test coverage gap check** — heuristic check that new production modules have corresponding test files in the diff.
- **Scope summary** — includes file count, insertion/deletion stats, and key files in the output.

## Output Format

Both skills output a structured review:

```
## PR Review: <branch-name>

### Summary
...

### Findings

#### CRITICAL (must fix before merge)
- [file:line] description → suggested fix

#### WARNING (should fix)
- [file:line] description → suggestion

#### SUGGESTION (nice to have)
- [file:line] description → suggestion

### Verdict: APPROVE | REQUEST CHANGES | NEEDS DISCUSSION
```

## Installation

Copy the `.claude/skills/` directory into your project root:

```bash
# Clone and copy
git clone https://github.com/EvanjyChen/claude-code-skills.git
cp -r claude-code-skills/.claude/skills/review-pr your-project/.claude/skills/
cp -r claude-code-skills/.claude/skills/review-pr-v2 your-project/.claude/skills/
```

Or copy individual skill files directly — each skill is a single `SKILL.md` file.

## Customization

The skills are written for a FastAPI + SQLAlchemy + Pydantic v2 stack. To adapt for your project:

1. Edit the checklist categories in `SKILL.md` to match your stack
2. Update the dependency check paths (`pyproject.toml` → `package.json`, etc.)
3. Adjust the verdict rules to match your team's review standards

## License

MIT
