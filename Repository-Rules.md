# Repository Rules

## 1. Branching Strategy

### Main Branch

* `main` = production-ready code
* Always stable
* Protected branch (no direct pushes)
* Only updated via Pull Requests

### Feature / Issue Branches

Each issue must have its own branch.

**Naming convention:**

```
feature/<issue-number>-short-description
fix/<issue-number>-short-description
chore/<issue-number>-short-description
hotfix/<issue-number>-short-description
```

**Examples:**

```
feature/42-add-user-auth
fix/108-login-validation
chore/15-update-dependencies
hotfix/210-critical-payment-bug
```

Branches must be created from `main`.

---

## 2. Git Flow Process

### Starting Work

1. Pull latest `main`
2. Create branch from `main`
3. Work only in your issue branch

```
git checkout main
git pull origin main
git checkout -b feature/42-add-user-auth
```

### While Working

* Commit frequently
* Follow Conventional Commits format
* Keep commits small and focused

### Finishing Work

1. Merge latest `main`
2. Ensure tests pass
3. Open Pull Request
4. Require at least 1 review
5. Squash merge into `main`

---

## 3. Commit Message Rules (Conventional Commits)

We follow:
[https://www.conventionalcommits.org/](https://www.conventionalcommits.org/)

### Format

```
type(scope): short description
```

### Allowed Types

* `feat` → new feature
* `fix` → bug fix
* `docs` → documentation
* `style` → formatting (no logic change)
* `refactor` → code improvement (no feature change)
* `test` → tests
* `chore` → maintenance
* `perf` → performance improvement
* `ci` → CI/CD changes

### Examples

```
feat: add JWT login
fix: handle null user response
refactor: simplify validation logic
docs: update installation steps
chore: upgrade express to v5
```

### Breaking Changes

Add `!` after type:

```
feat!: change authentication flow
```

Or include:

```
BREAKING CHANGE: explain what changed
```

---

## 4. Pull Request Rules

Every PR must:

* Reference the issue number
* Explain what was done
* Pass all CI checks
* Be reviewed before merging

### PR Title Format

Use same format as commits:

```
feat: implement OAuth2 login
```

---

## 5. Versioning

We follow Semantic Versioning (SemVer):

```
MAJOR.MINOR.PATCH
```

* `MAJOR` → Breaking change
* `MINOR` → New feature
* `PATCH` → Bug fix

Version bumps are handled through Conventional Commits.

---

## 6. Branch Protection Rules

For `main`:

* No direct pushes
* PR required
* At least 1 approval
* CI must pass
* No force push

---

## 7. Code Quality Rules

* Write tests for new features
* No commented-out code
* No console logs in production
* Keep functions small and focused
* Follow project linting rules

---

# Simple Workflow Summary

1. Create issue
2. Create branch from `main`
3. Commit using Conventional Commits
4. Open PR
5. Review
6. Merge (squash)
7. Delete branch
