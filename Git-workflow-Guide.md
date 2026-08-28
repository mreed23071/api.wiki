# GitHub Workflow & CI/CD Pipeline

Branching strategy, conventional commit standards, pre-push verification, and GitHub Actions CI/CD pipeline mechanics.

## Quick Navigation

* [Branching Strategy](#branching-strategy)
* [Commit Standards](#commit-standards)
* [Pre-Push Checklist](#pre-push-checklist)
* [GitHub Actions Pipeline](#github-actions-pipeline)
* [Workflow: From Idea to Production](#workflow-from-idea-to-production)
* [Common Issues & Troubleshooting](#common-issues--troubleshooting)
* [Summary Reference](#summary-reference)

---

## Branching Strategy

The repository follows a structured GitFlow pattern with protected base branches and work-item-scoped feature branches.

### Branch Structure

```text
main
├── Production-ready at all times
├── Tagged releases (e.g., v1.2.3)
└── Protected: Direct pushes blocked, signed PR + passing CI required

develop
├── Primary integration branch
├── Staging/nightly release target
└── Protected: PR-only, no direct pushes

feature/*
├── Branched from: develop
├── Naming standard: feature/WI-{work-item-number}-{short-description}
└── Merged into: develop via Pull Request

hotfix/*
├── Branched from: main (critical production patches only)
├── Naming standard: hotfix/WI-{work-item-number}-{short-description}
└── Merged into: BOTH main AND develop
```

---

### Managing Feature Branches

#### 1. Sync and Create Branch
```bash
git checkout develop
git pull origin develop
git checkout -b feature/WI-1234-add-bookmarks
```

#### Branch Naming Guidelines
* `feature/WI-1234-add-bookmarks` — **Correct:** Includes work item prefix and clear context
* `feature/WI-1234` — **Acceptable**
* `feature/add-bookmarks` — **Invalid:** Missing work item identifier
* `feature/1234` — **Invalid:** Missing `WI-` prefix
* `add-bookmarks` — **Invalid:** Missing `feature/` namespace

#### 2. Publish Upstream Tracking
```bash
git push -u origin feature/WI-1234-add-bookmarks
```

---

## Commit Standards

Commits must be atomic, isolated, and formatted according to the [Conventional Commits](https://www.conventionalcommits.org/) specification.

### Message Syntax

```text
<type>(<scope>): <subject>

[optional body]

[optional footer(s)]
```

### Commit Types

| Type | Purpose |
| :--- | :--- |
| `feat` | New functionality or API endpoint |
| `fix` | Bug fix |
| `refactor` | Code change that neither fixes a bug nor adds a feature |
| `test` | Adding or updating unit, integration, or E2E tests |
| `docs` | Documentation updates (Markdown, inline docstrings) |
| `perf` | Code changes focused on execution speed or memory efficiency |
| `style` | Formatting, whitespace, or import sorting (no logic changes) |
| `chore` | Build scripts, dependencies, tooling, or CI updates |

---

### Examples

**Feature Addition:**
```text
feat(messaging): add bookmark functionality

Implement user ability to save messages for later reference.
Includes API endpoint, database model, and service layer.

Related to: WI-1234
```

**Bug Fix:**
```text
fix(auth): prevent token reuse after expiration

Cached token entries were persisting beyond their expiration window.
Ensure expired JWT entries are purged upon evaluation.

Closes: WI-5678
```

---

### Commit Quality Rules

* **Single logical change per commit:** Do not bundle unrelated modifications across different layers into a single commit.
* **Avoid compound commits:** If a message requires the word "and", split the change into two distinct commits.

```bash
# Good: Isolated commits
git log --oneline
a1b2c3d feat(messaging): add bookmark endpoint
e4f5g6h test(messaging): add bookmark service unit tests
i7j8k9l docs(readme): update API reference for bookmarks

# Bad: Mixed concerns
git log --oneline
z9y8x7w feat+fix+docs: add bookmarks, fix auth issue, update readme
```

---

## Pre-Push Checklist

Run verification tooling locally before pushing code to remote branches to prevent unnecessary CI failures:

### 1. Code Style & Formatting
```bash
# Verify Black formatting
black --check src/ tests/

# Auto-format with Black
black src/ tests/

# Check import order
isort --check src/ tests/

# Auto-sort imports
isort src/ tests/

# Flake8 style audit
flake8 src/ tests/

# Static type verification
mypy src/
```

### 2. Automated Testing & Coverage
```bash
# Run entire test suite
pytest

# Run with minimum coverage threshold assertion
pytest --cov=src/app --cov-report=term-missing --cov-fail-under=80

# Run specific domain tests
pytest tests/unit/domains/messaging/test_service.py
```

### 3. OpenAPI Schema Validation
```bash
# Export and validate OpenAPI spec without breaking contract
python -m app.scripts.generate_openapi
```

---

### Automating via Git Pre-Push Hook

**File:** `.git/hooks/pre-push`

```bash
#!/usr/bin/env bash
set -e

echo "--> Verifying code style and formatting..."
black --check src/ tests/
isort --check src/ tests/
flake8 src/ tests/

echo "--> Running static type analysis..."
mypy src/

echo "--> Executing test suite..."
pytest --cov=src/app --cov-fail-under=80

echo "--> All pre-push checks passed successfully."
```

Make the hook executable:
```bash
chmod +x .git/hooks/pre-push
```

---

## GitHub Actions Pipeline

Pushing branches or opening Pull Requests triggers the automated verification pipeline:

```mermaid
flowchart TD
    A[Trigger: Push / Pull Request] --> B[Stage 1: Lint & Formatting<br/>black, isort, flake8]
    B --> C[Stage 2: Type Analysis<br/>mypy]
    C --> D[Stage 3: Fast Unit Tests<br/>pytest -m 'not integration']
    D --> E[Stage 4: Integration Tests<br/>pytest -m 'integration' against Postgres]
    E --> F[Stage 5: OpenAPI Schema Check<br/>generate_openapi validation]
    F --> G[Stage 6: Coverage Enforcement<br/>Must meet >= 80% threshold]
    G --> H[Pipeline Complete: PR Merge Allowed]
```

### PR Merge Requirements
* All GitHub Actions pipeline checks must pass.
* Minimum of 1 peer code review approval.
* No unresolved merge conflicts with target branch.
* Branch must be up-to-date with `origin/develop`.

---

## Workflow: From Idea to Production

```bash
# 1. Branch from develop
git checkout develop
git pull origin develop
git checkout -b feature/WI-1234-add-bookmarks

# 2. Develop iteratively with atomic commits
git add src/app/domains/messaging/models.py
git commit -m "feat(models): add MessageBookmark table definition"

git add src/app/domains/messaging/service.py
git commit -m "feat(service): implement bookmark creation logic"

git add tests/unit/domains/messaging/test_service.py
git commit -m "test(messaging): add unit tests for bookmark service"

# 3. Rebase against latest develop before pushing
git fetch origin
git rebase origin/develop

# 4. Push upstream
git push -u origin feature/WI-1234-add-bookmarks

# 5. Open PR on GitHub: feature/WI-1234-add-bookmarks -> develop
# Address code review feedback with explicit fix commits:
git commit -m "fix(service): validate message existence prior to bookmarking"
git push origin feature/WI-1234-add-bookmarks

# 6. Merge PR (Squash and Merge into develop)

# 7. Production Release (develop -> main)
# When staging milestones pass, open PR from develop to main.
# After merge to main, tag the release:
git checkout main
git pull origin main
git tag -a v1.2.3 -m "Release v1.2.3 - Message Bookmarking"
git push origin v1.2.3
```

---

## Common Issues & Troubleshooting

### Branch Out of Date with Target
Rebase the feature branch against upstream changes:
```bash
git fetch origin
git rebase origin/develop
git push --force-with-lease origin feature/WI-1234-add-bookmarks
```

### Committed to the Wrong Branch Locally
```bash
# 1. Move unpushed commits to a new feature branch
git checkout -b feature/WI-1234-add-bookmarks

# 2. Reset base branch back to match remote
git checkout develop
git reset --hard origin/develop
```

### Undo Unpushed Commits
```bash
# Soft reset: Retains all changes staged in index
git reset --soft HEAD~1

# Mixed reset: Retains changes unstaged in working directory
git reset HEAD~1
```

### Revert Merged Commits
```bash
# Generate an inverse commit to undo merged changes safely
git revert <commit-hash>
git push origin develop
```

---

## Summary Reference

| Stage | Action | Command / Tool |
| :--- | :--- | :--- |
| **Branch** | Create feature branch | `git checkout -b feature/WI-1234-...` |
| **Develop** | Atomic conventional commit | `git commit -m "feat(scope): message"` |
| **Pre-Push** | Local style, lint, and test pass | `black`, `isort`, `mypy`, `pytest` |
| **Push** | Set upstream tracking | `git push -u origin feature/WI-1234-...` |
| **PR** | Open PR targeting `develop` | GitHub Web UI |
| **CI** | Automated pipeline checks | GitHub Actions |
| **Merge** | Squash / Merge PR | GitHub UI (branch auto-deleted) |
| **Release** | Cut tagged release | `git tag -a v1.2.3 && git push origin v1.2.3` |