# Git Workflow Guide

This guide provides comprehensive instructions for using Git effectively in the **Blue Archive Sensei no Enjo** project. We follow a structured Git Flow branching strategy with Conventional Commits to maintain code quality and enable smooth collaboration.

## 📋 Table of Contents

- [Branching Strategy](#-branching-strategy)
- [Branch Naming Conventions](#-branch-naming-conventions)
- [Commit Message Guidelines](#-commit-message-guidelines)
- [Development Workflow](#-development-workflow)
- [Pull Request Process](#-pull-request-process)
- [Common Git Scenarios](#-common-git-scenarios)
- [Best Practices](#-best-practices)
- [Git Commands Reference](#-git-commands-reference)

## 🌿 Branching Strategy

We use a **Git Flow** branching model to organize our development process:

```
main (production)
├── develop (integration)
│   ├── feature/*
│   ├── bugfix/*
│   └── refactor/*
├── release/*
└── hotfix/*
```

### Branch Purposes

| Branch | Purpose | Protection Level |
|--------|---------|------------------|
| `main` | Production-ready code. Always stable and deployable. | 🔒 Protected |
| `develop` | Integration branch for features. Latest development changes. | 🔒 Protected |
| `feature/*` | New features and enhancements | Standard |
| `bugfix/*` | Bug fixes for existing functionality | Standard |
| `hotfix/*` | Critical production fixes | Standard |
| `release/*` | Release preparation and testing | Standard |

### Branch Lifecycle

```mermaid
graph TD
    A[main] --> B[develop]
    B --> C[feature/*]
    B --> D[bugfix/*]
    B --> E[refactor/*]
    A --> F[hotfix/*]
    B --> G[release/*]
    G --> A
    F --> A
    C --> B
    D --> B
    E --> B
```

## 🏷️ Branch Naming Conventions

Always use descriptive, lowercase names with hyphens. Follow these patterns:

### Feature Branches
```
feature/add-student-search
feature/team-builder-ui
feature/mobile-responsive-design
feature/dark-mode-toggle
```

### Bug Fix Branches
```
bugfix/stats-calculation-error
bugfix/mobile-layout-overflow
bugfix/search-filter-crash
```

### Hotfix Branches
```
hotfix/critical-login-failure
hotfix/data-corruption-issue
```

### Release Branches
```
release/v1.2.0
release/v2.0.0-beta
```

**Guidelines:**
- Be specific: `feature/add-export-function` not `feature/new-feature`
- Use issue numbers when applicable: `bugfix/PROJ-123-fix-crash`
- Keep names concise but descriptive (max 50 characters)

## 📝 Commit Message Guidelines

We use [Conventional Commits](https://www.conventionalcommits.org/) format for all commit messages:

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

### Commit Types

| Type | Description | Release |
|------|-------------|---------|
| `feat` | A new feature | Minor |
| `fix` | A bug fix | Patch |
| `docs` | Documentation only changes | - |
| `style` | Changes that do not affect code meaning | - |
| `refactor` | Code changes that neither fix bugs nor add features | - |
| `perf` | Performance improvements | Patch |
| `test` | Adding or correcting tests | - |
| `chore` | Changes to build process or auxiliary tools | - |

### Examples

```
feat(students): add filtering by weapon type
fix(team-builder): resolve stats calculation overflow
docs(readme): update installation instructions
style(StudentList): format code with prettier
refactor(StudentCard): extract avatar component
perf(search): optimize filter algorithm for large datasets
test(StudentList): add unit tests for search functionality
chore(deps): update react to v18.2.0
```

### Rules

- Use present tense: "add feature" not "added feature"
- Capitalize first word of description
- Keep subject line under 50 characters
- Use scope for component/feature context: `feat(StudentList): ...`
- Reference issues: `fix: resolve issue #123`

## 🚀 Development Workflow

### Starting New Work

1. **Update your local develop branch:**
```bash
git checkout develop
git pull origin develop
```

2. **Create your feature branch:**
```bash
git checkout -b feature/your-feature-name
```

3. **Make your changes with regular commits:**
```bash
git add .
git commit -m "feat: implement core functionality"
git push origin feature/your-feature-name
```

### Keeping Up to Date

Regularly rebase your feature branch on develop:

```bash
# Switch to develop and update
git checkout develop
git pull origin develop

# Switch back to your branch
git checkout feature/your-feature-name

# Rebase on latest develop
git rebase develop

# Force push if you've already pushed
git push origin feature/your-feature-name --force-with-lease
```

### Before Submitting

1. **Rebase and squash** trivial commits:
```bash
git rebase -i develop
# Use 'squash' for commits like typos, formatting, etc.
```

2. **Run tests and linting:**
```bash
npm run lint
npm run build
```

3. **Update documentation** if needed

## 🔄 Pull Request Process

### Creating a Pull Request

1. **Push your branch to GitHub:**
```bash
git push origin feature/your-feature-name
```

2. **Create PR on GitHub:**
   - Base branch: `develop` (for features) or `main` (for hotfixes)
   - Title: Use conventional commit format
   - Description: Explain what and why, not how
   - Reference issues: "Closes #123"

### PR Template

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix (non-breaking change)
- [ ] New feature (breaking change)
- [ ] Breaking change (fix or feature)
- [ ] Documentation update

## Testing
- [ ] Unit tests added/updated
- [ ] Manual testing completed
- [ ] Cross-browser testing done

## Screenshots (if applicable)
<!-- Add screenshots or GIFs for UI changes -->

## Checklist
- [ ] My code follows the project's style guidelines
- [ ] I have performed a self-review of my own code
- [ ] I have commented my code, particularly in hard-to-understand areas
- [ ] My changes generate no new warnings
- [ ] I have added tests that prove my fix/feature works
```

### Review Process

- **Feature branches**: At least 1 approval required
- **Hotfix branches**: At least 2 approvals required
- Address all review comments before merging
- Use "Squash and merge" for clean history
- Delete branch after merging

## 🛠️ Common Git Scenarios

### I Made a Mistake in My Last Commit

```bash
# Amend the last commit
git commit --amend

# Or amend with new message
git commit --amend -m "fix: corrected commit message"
```

### I Need to Undo Changes

```bash
# Unstage files (keep changes)
git reset HEAD <file>

# Discard all uncommitted changes
git checkout -- .

# Undo last commit (keep changes staged)
git reset --soft HEAD~1

# Undo last commit (discard changes)
git reset --hard HEAD~1
```

### My Branch is Behind and Has Conflicts

```bash
# Fetch latest changes
git fetch origin

# Rebase with conflict resolution
git rebase origin/develop

# During rebase, resolve conflicts, then:
git add <resolved-files>
git rebase --continue

# If rebase fails, abort and try merge
git rebase --abort
git merge origin/develop
```

### I Accidentally Committed to Wrong Branch

```bash
# Create new branch from current state
git branch feature/correct-branch-name

# Reset original branch
git reset --hard origin/develop

# Switch to correct branch
git checkout feature/correct-branch-name
```

### Clean Up Local Branches

```bash
# Delete merged branches
git branch --merged develop | grep -v develop | xargs git branch -d

# Or delete all branches except current and main ones
git branch | grep -v "develop\|main\|*" | xargs git branch -D
```

## ✨ Best Practices

### General Rules

- **Never commit directly to `main` or `develop`**
- **Keep feature branches short-lived** (1-2 weeks max)
- **Use descriptive branch names** that explain the purpose
- **Delete branches after merging** to keep repository clean
- **Rebase frequently** to avoid large merge conflicts
- **Write clear commit messages** that explain the "why" not just "what"

### Commit Hygiene

- **One logical change per commit**
- **Squash trivial commits** before PR submission
- **Use conventional commits** for automated tooling
- **Reference issues** in commit messages when applicable
- **Keep commits atomic** - each should pass tests independently

### Collaboration Tips

- **Communicate** with team before starting large features
- **Review your own code** before requesting reviews
- **Be responsive** to review feedback
- **Test thoroughly** before submitting PRs
- **Document breaking changes** clearly

### Performance Considerations

- **Avoid large binary files** - use Git LFS if necessary
- **Clean history** with interactive rebase before merging
- **Use shallow clones** for faster CI/CD: `git clone --depth 1`
- **Compress repository** periodically: `git gc --aggressive`

## 📚 Git Commands Reference

### Basic Commands
```bash
git status          # Check current status
git add <file>      # Stage file(s)
git commit -m "msg" # Commit staged changes
git log --oneline   # View commit history
git diff            # Show unstaged changes
git diff --staged   # Show staged changes
```

### Branching Commands
```bash
git branch                    # List branches
git branch <name>             # Create branch
git checkout <branch>         # Switch branch
git checkout -b <name>        # Create and switch
git branch -d <name>          # Delete branch
git branch -D <name>          # Force delete
```

### Remote Commands
```bash
git fetch <remote>           # Download remote changes
git pull <remote> <branch>   # Fetch and merge
git push <remote> <branch>   # Upload local commits
git remote -v                # List remotes
git remote add <name> <url>  # Add remote
```

### Advanced Commands
```bash
git rebase <branch>          # Reapply commits on top of another branch
git merge <branch>           # Merge branch into current
git cherry-pick <commit>     # Apply specific commit
git stash                    # Temporarily save changes
git stash pop                # Restore stashed changes
```

### History Commands
```bash
git log --graph --oneline    # Visual history
git blame <file>             # Show who changed each line
git bisect                   # Binary search for bugs
git reflog                   # Show all recent actions
```

## 🔗 Additional Resources

- [Git Flow Documentation](https://nvie.com/posts/a-successful-git-branching-model/)
- [Conventional Commits Specification](https://www.conventionalcommits.org/)
- [Interactive Git Cheatsheet](https://ndpsoftware.com/git-cheatsheet.html)
- [Pro Git Book](https://git-scm.com/book/en/v2)

## 📞 Getting Help

If you're stuck with Git:

1. Check this guide first
2. Ask in our [Discussions](https://github.com/your-username/blue-archive-sensei-no-enjo/discussions) forum
3. Reference the [Contributing Guidelines](../CONTRIBUTING.md)
4. Consult the [Coding Guidelines](CODING_GUIDELINES.md) for project-specific practices

---

**Remember**: Git is a powerful tool. Take it slow, understand each command, and don't be afraid to ask for help! 🎮✨