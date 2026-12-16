# Conventional Commits

Format and types for commit messages.

## Format

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

## Types

| Type       | Description   | Example                          |
|-----------|---------------|----------------------------------|
| `feat`    | New feature   | `feat(auth): add login with Google` |
| `fix`     | Bug fix       | `fix(api): handle null response` |
| `docs`    | Documentation | `docs(readme): update installation` |
| `style`   | Formatting    | `style(components): format code` |
| `refactor`| Refactoring   | `refactor(db): optimize queries` |
| `perf`    | Performance   | `perf(api): optimize response time` |
| `test`    | Tests         | `test(auth): add login tests` |
| `chore`   | Build/tooling | `chore: update dependencies` |
| `ci`      | CI/CD         | `ci: add GitHub Actions` |

## Rules

- Use imperative, present tense: "add" not "added"
- Don't capitalize first letter
- No dot (.) at the end
- Write in English
- Scope is optional but recommended

## Examples

**Good:**

```bash
feat(header): add skip link for accessibility
fix(footer): resolve mailto link styling issue
docs(readme): update installation instructions
chore: bump version to 1.1.0
```

**Bad:**

```bash
Fixed stuff
Updated code
WIP
Quick fix
feat: Added new feature.
```
