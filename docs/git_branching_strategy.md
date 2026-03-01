# 📘 Developer Handbook for Git Strategy

### Next.js Fullstack Project (GitHub + Vercel)

This is the process explaining how we write code, collaborate, review, merge, and deploy.  
Everyone on the team **must follow this**.

---

## 🎯 Core Rules

- `main` is always **production-ready**
- No direct pushes to `main`
- Every change goes through a Pull Request (PR)
- CI must pass before merge
- All merges use **Squash & Merge**

---

## 🌳 Git Branching Strategy (Trunk-Based)

### Allowed branches

- `main` → production
- `feature/*` → new features
- `fix/*` → bug fixes
- `hotfix/*` → urgent production fixes

### Not allowed

- `develop`
- `release/*`
- long-living branches

---

## 🧑‍💻 Starting New Work

Always branch from `main`.

```bash
git checkout main
git pull origin main
git checkout -b feature/short-name
```

### Branch naming examples

```bash
feature/login-page
feature/user-settings
fix/navbar-crash
hotfix/auth-bug
```

---

## ✍️ Commit Message Rules

### Format

```
<type>: <short description>
```

### Allowed types

- `feat` – new feature
- `fix` – bug fix
- `refactor` – internal change
- `chore` – tooling/config
- `docs` – documentation

### Examples

```
feat: add login page
fix: handle empty form submit
refactor: simplify auth middleware
```

---

## 🔁 Daily Development Flow

1. Create branch from `main`
2. Write code
3. Test locally
4. Commit changes
5. Push branch
6. Open Pull Request
7. Get review
8. Squash & Merge into `main`
9. Delete branch

---

## 🔍 Pull Request Rules

### Mandatory

- Base branch: `main`
- Minimum 1 approval
- CI must pass
- PR should be reviewable in < 5 minutes

### PR Size Rule

- ❌ No PRs larger than ~400 lines
- ❌ Do not mix refactor + feature

---

## 🧾 Pull Request Title Format (MANDATORY)

```
<type>: <short action>
```

### Examples

```
feat: add login page
fix: prevent crash on empty session
```

---

## 📝 Pull Request Description Template

```markdown
## What does this PR do?
- 

## Why is this needed?
- 

## How to test?
1. 

## Screenshots (if UI)
- 

## Checklist
- [ ] Code builds successfully
- [ ] Tested locally
- [ ] No console errors
```

---

## 👀 Code Review Guidelines

### Reviewer checks

- Code clarity
- Edge cases
- Performance
- Security
- Naming

### Approve comment

```
Looks good 👍
Tested locally. Safe to squash & merge.
```

### Request changes comment

```
Please handle empty input edge case.
Re-request review after fix.
```

---

## Merge Rules (VERY IMPORTANT)

### Use Squash & Merge ONLY

- ❌ No merge commits
- ❌ No rebase merge from GitHub UI

### After merge

- Delete the feature branch

---

## Summary

This handbook ensures our codebase stays clean, our history stays linear, and our team stays aligned. Follow these rules consistently, and we'll ship quality code faster.

**Questions?** Ask in the team chat before breaking the rules.
