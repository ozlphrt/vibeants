# Git Workflow Guide

## Branching Strategy

### Branch Types

#### 1. **main** (Production)
- **Purpose:** Stable, production-ready code
- **Protection:** Direct pushes not allowed
- **Updates:** Only via merge from `develop` or `hotfix/*`
- **Deployment:** Automatically deployed to GitHub Pages

#### 2. **develop** (Integration)
- **Purpose:** Integration branch for features
- **Protection:** Direct pushes allowed for team members
- **Updates:** Regular merges from feature branches
- **Testing:** Continuous integration testing

#### 3. **feature/*** (Feature Development)
- **Purpose:** Individual feature development
- **Naming:** `feature/description` (e.g., `feature/modular-architecture`)
- **Source:** Always branched from `develop`
- **Destination:** Always merged back to `develop`
- **Lifecycle:** Deleted after merge

#### 4. **hotfix/*** (Critical Fixes)
- **Purpose:** Critical bug fixes for production
- **Naming:** `hotfix/description` (e.g., `hotfix/emergency-fixes`)
- **Source:** Always branched from `main`
- **Destination:** Merged to both `main` and `develop`
- **Lifecycle:** Deleted after merge

## Current Branches

```
main                           # Production branch
├── develop                    # Integration branch
│   ├── feature/modular-architecture
│   ├── feature/performance-optimization
│   ├── feature/ui-redesign
│   └── hotfix/emergency-fixes
└── remotes/origin/main        # Remote production
```

## Workflow Commands

### Starting New Feature
```bash
# 1. Switch to develop and pull latest
git checkout develop
git pull origin develop

# 2. Create feature branch
git checkout -b feature/your-feature-name

# 3. Work on feature
# ... make changes ...

# 4. Commit changes
git add .
git commit -m "feat: add your feature description"

# 5. Push feature branch
git push origin feature/your-feature-name
```

### Merging Feature
```bash
# 1. Switch to develop
git checkout develop
git pull origin develop

# 2. Merge feature branch
git merge feature/your-feature-name

# 3. Push develop
git push origin develop

# 4. Delete feature branch
git branch -d feature/your-feature-name
git push origin --delete feature/your-feature-name
```

### Hotfix Workflow
```bash
# 1. Create hotfix from main
git checkout main
git pull origin main
git checkout -b hotfix/critical-fix

# 2. Make fix and commit
git add .
git commit -m "fix: critical issue description"

# 3. Merge to main
git checkout main
git merge hotfix/critical-fix
git push origin main

# 4. Merge to develop
git checkout develop
git merge hotfix/critical-fix
git push origin develop

# 5. Delete hotfix branch
git branch -d hotfix/critical-fix
git push origin --delete hotfix/critical-fix
```

## Commit Convention

### Format
```
type(scope): description

[optional body]

[optional footer]
```

### Types
- **feat:** New feature
- **fix:** Bug fix
- **docs:** Documentation changes
- **style:** Code formatting (no logic changes)
- **refactor:** Code refactoring
- **test:** Adding or updating tests
- **chore:** Maintenance tasks
- **perf:** Performance improvements
- **ci:** CI/CD changes

### Examples
```bash
git commit -m "feat(architecture): extract Vec class to modular structure"
git commit -m "fix(performance): resolve memory leak in object pooling"
git commit -m "docs(setup): update installation instructions"
git commit -m "refactor(ui): convert sliders to hover-drag controls"
git commit -m "test(entities): add unit tests for Ant class"
```

## Pre-commit Hooks

### Automatic Code Quality
- **ESLint:** Code linting and style checking
- **Prettier:** Code formatting
- **Tests:** Run relevant tests
- **Type Checking:** TypeScript validation (if applicable)

### Configuration
```json
// package.json
{
  "lint-staged": {
    "*.js": [
      "eslint --fix",
      "prettier --write",
      "git add"
    ]
  }
}
```

## Branch Protection Rules

### main Branch
- **Require pull request reviews:** 1 reviewer
- **Dismiss stale reviews:** Yes
- **Require status checks:** Yes
- **Require branches to be up to date:** Yes
- **Restrict pushes:** Yes (only via PR)

### develop Branch
- **Require pull request reviews:** 1 reviewer
- **Dismiss stale reviews:** Yes
- **Require status checks:** Yes
- **Require branches to be up to date:** Yes

## Release Process

### Version 2.0.0 Release
```bash
# 1. Final testing on develop
git checkout develop
npm test
npm run build

# 2. Merge to main
git checkout main
git merge develop
git tag v2.0.0
git push origin main --tags

# 3. Deploy to production
npm run deploy
```

## Emergency Procedures

### Rollback Production
```bash
# 1. Identify last good commit
git log --oneline main

# 2. Create rollback branch
git checkout main
git checkout -b hotfix/rollback-v2.0.0

# 3. Revert to last good commit
git revert <commit-hash>

# 4. Merge to main
git checkout main
git merge hotfix/rollback-v2.0.0
git push origin main
```

### Force Push (Emergency Only)
```bash
# WARNING: Only use in extreme emergencies
git push origin main --force-with-lease
```

## Best Practices

### Do's
- ✅ Always pull latest before starting work
- ✅ Use descriptive commit messages
- ✅ Keep commits atomic and focused
- ✅ Test before committing
- ✅ Use feature branches for all development
- ✅ Delete merged branches
- ✅ Keep develop branch stable

### Don'ts
- ❌ Never commit directly to main
- ❌ Never force push to shared branches
- ❌ Never commit broken code
- ❌ Never commit large binary files
- ❌ Never commit sensitive information
- ❌ Never merge without testing

## Troubleshooting

### Common Issues

#### 1. Merge Conflicts
```bash
# Resolve conflicts manually
git status
# Edit conflicted files
git add .
git commit -m "resolve: merge conflicts in feature"
```

#### 2. Detached HEAD
```bash
# Create branch from detached HEAD
git checkout -b feature/recovery
# Or return to develop
git checkout develop
```

#### 3. Lost Commits
```bash
# Find lost commits
git reflog
# Recover commit
git checkout <commit-hash>
git checkout -b feature/recovery
```

## Integration with CI/CD

### GitHub Actions Workflow
```yaml
# .github/workflows/ci.yml
name: CI/CD Pipeline
on:
  push:
    branches: [develop, main]
  pull_request:
    branches: [develop, main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
      - run: npm install
      - run: npm test
      - run: npm run build
```

## Resources

- **Git Documentation:** https://git-scm.com/doc
- **GitHub Flow:** https://guides.github.com/introduction/flow/
- **Conventional Commits:** https://www.conventionalcommits.org/
- **Husky:** https://typicode.github.io/husky/
- **Lint-staged:** https://github.com/okonet/lint-staged

---

**Last Updated:** January 10, 2025  
**Maintained By:** Development Team  
**Review Cycle:** Monthly
