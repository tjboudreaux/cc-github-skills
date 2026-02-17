# cc-github-skills

5 GitHub & Git Skills for Claude Code. Consolidated from 13 granular skills into focused, comprehensive guides.

## Skills

| Skill | Description | Consolidated From |
|-------|-------------|-------------------|
| `tools-gh-search` | Unified GitHub search across code, commits, issues, PRs, and repos | 5 separate search skills |
| `tools-github-workflow` | Full workflow orchestration: branches, commits, issues, PRs, worktrees | 5 micro-skills |
| `tools-git-advanced` | Advanced git: rebase, cherry-pick, bisect, reflog, stash, reset | standalone |
| `tools-github-actions` | CI/CD workflow authoring, matrix builds, secrets, reusable workflows | standalone |
| `tools-github-integration` | Multi-branch integration preview with conflict detection | standalone |

## Installation

### Claude Code Plugin

```bash
/plugin install tjboudreaux/cc-github-skills
```

### Factory Plugin

Add to `.factory/settings.json`:

```json
{
  "enabledPlugins": {
    "github-skills@cc-github-skills": true
  }
}
```

## Usage

```
> Search GitHub for how others implement rate limiting
> Create a PR with reviewers and labels
> Use git bisect to find which commit broke the tests
> Set up a GitHub Actions matrix build for Python 3.10-3.12
> Run an integration preview across all active branches
```

## License

MIT
