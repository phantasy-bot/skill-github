---
name: github
version: 1.0.0
description: "GitHub CLI — Manage GitHub issues, PRs, repos, and more from the command line."
metadata:
  workspace: operations
  extensionKind: integration
  openclaw:
    category: development
    requires:
      bins:
        - gh
    install:
      - kind: brew
        formula: gh
        label: Install GitHub CLI (macOS/Linux)
      - kind: node
        package: github-cli
        label: Install via npm
  agent:
    triggers:
      - "github"
      - "github issue"
      - "create pr"
      - "pull request"
      - "gh issue"
---

# GitHub CLI (gh)

Manage GitHub issues, pull requests, repositories, and more from the command line.

## Installation

```bash
# macOS
brew install gh

# Linux
curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
sudo apt update
sudo apt install gh

# Windows
winget install GitHub.cli
```

## Authentication

```bash
gh auth login
```

## Issues

```bash
# List issues
gh issue list

# Create issue
gh issue create --title "Bug: Login fails" --body "Steps to reproduce..."

# View issue
gh issue view 123

# Close issue
gh issue close 123
```

## Pull Requests

```bash
# Create PR
gh pr create --title "Fix login bug" --body "This PR fixes..."

# List PRs
gh pr list
gh pr status

# View PR
gh pr view 45

# Checkout PR locally
gh pr checkout 45

# Merge PR
gh pr merge 45 --admin --squash
```

## Repositories

```bash
# Clone repo
gh repo clone owner/repo

# View repo info
gh repo view

# Create repo
gh repo create my-new-repo --public
```

## Gists

```bash
# Create gist
echo "hello world" | gh gist create

# List gists
gh gist list
```

## Tips

- Use `gh help` for full documentation
- Use `--jq` for JSON output parsing
- Use `--web` to open in browser
