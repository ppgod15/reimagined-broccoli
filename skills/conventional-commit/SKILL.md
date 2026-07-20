---
name: conventional-commit
description: Generate structured git commit messages following Conventional Commits specification. Use this skill whenever the user asks to "commit", "write a commit message", "create a commit", or mentions "conventional commit". Also applies when the user has staged changes and needs a properly formatted commit message.
metadata:
  trigger: commit, commit message, conventional commit, git commit
  version: 1.0.0
---

# Conventional Commit

Generate structured git commit messages following the [Conventional Commits](https://www.conventionalcommits.org/) specification.

## Workflow

1. **Read the diff** — run `git diff --cached` to inspect staged changes. If nothing is staged, run `git diff` for unstaged changes, or `git status` first and notify the user.

2. **Analyze the changes** — identify:
   - What files were changed and why
   - The nature of the change (feature, fix, refactor, etc.)
   - Any breaking changes
   - The scope of the change (which module/component)

3. **Select the commit type**:

   | Type       | When to use                                       |
   |------------|---------------------------------------------------|
   | `feat`     | A new feature                                     |
   | `fix`      | A bug fix                                         |
   | `docs`     | Documentation only changes                        |
   | `style`    | Formatting, missing semicolons, etc. (no code change) |
   | `refactor` | Code change that neither fixes a bug nor adds a feature |
   | `perf`     | Code change that improves performance             |
   | `test`     | Adding or correcting tests                        |
   | `build`    | Changes to the build system or dependencies       |
   | `ci`       | Changes to CI configuration files and scripts     |
   | `chore`    | Other changes that don't modify src or test files |
   | `revert`   | Reverts a previous commit                         |

4. **Format the message**:

   ```
   <type>(<scope>): <description>

   <body>

   <footer>
   ```

   - **type**: from the table above
   - **scope** (optional): the module/component affected
   - **description**: imperative mood, no period, max 72 chars
   - **body** (optional): motivation for the change, contrasts with previous behavior
   - **footer** (optional): `BREAKING CHANGE:` or issue references

5. **Present the result** — show the commit message to the user for confirmation before executing.

## Rules

- Description must be in imperative mood ("add", not "added" or "adds")
- First line must be 72 characters or fewer
- Use the body to explain **why** the change was made, not what changed
- If there are breaking changes, append `!` after the type/scope (e.g., `feat!(api):`)
- Reference issues in the footer when applicable (e.g., `Closes #123`)
- If the user has no staged changes, suggest using `git add -p` for interactive staging

## Examples

```
feat(auth): implement JWT-based authentication

Add JWT token generation and validation middleware.
Tokens expire after 24 hours and are refreshed automatically.

Closes #45
```

```
fix(parser): handle null input in JSON parser

The parser crashes when receiving null input. Add an early return
for null values before the parsing step.

Fixes #102
```

```
docs(readme): update installation instructions

Replace manual setup steps with the new one-command install script.
```
