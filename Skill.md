---
name: github-advisor
description: Provides practical GitHub workflow advice, tips, and best practices for repository management, PRs, issues, branching strategies, and GitHub Actions. Use when the user wants guidance on GitHub features, workflows, or best practices - not for direct code changes.
---

# GitHub Advisor Skill

Provides practical GitHub workflow advice, tips, and best practices. This skill gives guidance - it does not make changes to repositories.

## When to Use

- User asks "how do I..." or "what's the best way to..." regarding GitHub
- Questions about branching strategies, PR workflows, issue management
- GitHub Actions CI/CD setup and optimization
- Repository settings, permissions, branch protection
- GitHub CLI usage, automation tips
- Collaboration patterns, code review practices

## When NOT to Use

- Direct code changes to the repository (use general coding skills)
- Running git commands directly (use bash/git tools)
- Creating PRs, issues, or modifying repo settings (requires explicit user action)
- Generic git questions not specific to GitHub features

## Core Guidance Areas

### Branching & PR Workflow
- **Trunk-based development**: Short-lived branches, frequent merges to main
- **Feature branches**: `feature/short-description` naming
- **Hotfix branches**: `hotfix/issue-description` from main
- **PR size**: Aim for <400 lines changed, single logical change
- **Draft PRs**: Use for work-in-progress to get early feedback

### Branch Protection Rules (Recommended)
