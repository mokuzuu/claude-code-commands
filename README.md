# Claude Code Commands

A [Claude Code plugin](https://docs.anthropic.com/en/docs/claude-code/plugins) that adds structured workflows for issue-driven development.

## Commands

### `/fix-issue` — Issue Ticket → Investigation → TDD → PR

A 9-phase workflow that takes a Linear issue ticket from investigation to a merged PR:

1. **Ingest** — Parallel fetch of ticket, comments, git history, and memory
2. **Ticket Review** — Critical review of ticket quality before investigation (skip for simple tickets)
3. **Investigate** — Root cause analysis with multi-round critical review loop
4. **Align** — User alignment on fix strategy (auto-progress for clear-cut cases)
5. **Worktree** — Isolated workspace via [worktrunk](https://github.com/max-sixty/worktrunk) or `git worktree`
6. **Implement + Verify** — TDD with subagent dispatch and automatic retry/escalation
7. **Review** — Code review via subagent + security review for sensitive changes
8. **Push + PR + CI** — Create PR, monitor CI, auto-fix failures
9. **Finalize** — Save learnings, provide dev server commands

Key features:
- Complexity-based routing (simple/normal/complex) with automatic escalation
- Multi-round critical review loops at investigation and ticket review stages
- Root cause resolution principle — workarounds only when justified
- Subagent orchestration for implementation, review, and debugging

### `/review-pr` — PR Review Against Issue Requirements

Reviews a pull request in two dimensions:

1. **Ticket verification** — Checks each acceptance criterion against the actual diff, reports achieved/not-achieved/partial with file:line evidence
2. **Code quality review** — Invokes the [superpowers](https://github.com/anthropics/claude-plugins-official) code review skill

## Installation

### As a plugin (recommended)

Add this marketplace to your Claude Code settings, then install the plugin:

1. Add the marketplace to `~/.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "claude-code-commands": {
      "source": {
        "source": "github",
        "repo": "mokuzuu/claude-code-commands"
      }
    }
  }
}
```

2. Install the plugin:

```
/plugin install claude-code-commands@claude-code-commands
```

### Manual copy

Alternatively, copy the skill files directly:

```bash
# User-level (available in all projects)
mkdir -p ~/.claude/skills/fix-issue ~/.claude/skills/review-pr
cp skills/fix-issue/SKILL.md ~/.claude/skills/fix-issue/
cp skills/review-pr/SKILL.md ~/.claude/skills/review-pr/

# Or project-level (this project only)
mkdir -p .claude/skills/fix-issue .claude/skills/review-pr
cp skills/fix-issue/SKILL.md .claude/skills/fix-issue/
cp skills/review-pr/SKILL.md .claude/skills/review-pr/
```

## Configuration

Each command has a `## Configuration` section at the top. Edit these values once — the rest of the command references them. Example for `fix-issue`:

```markdown
## Configuration
- **Developer prefix**: `jane` (used in branch names)
- **Issue prefix pattern**: `PROJ` (your Linear project prefix)
- **Package manager**: `pnpm`
- **Workspace command**: `pnpm --filter {pkg}`
- **Communication language**: English
- **Issue tracker**: Linear
- **PR template path**: `.github/PULL_REQUEST_TEMPLATE.md`
```

If installed as a plugin, edit the Configuration section in the cached skill file at `~/.claude/plugins/cache/claude-code-commands/*/skills/*/SKILL.md`.

## Dependencies

### Required

| Dependency | Purpose |
|------------|---------|
| [Claude Code](https://docs.anthropic.com/en/docs/claude-code/overview) | CLI that runs these commands |
| [GitHub CLI (`gh`)](https://cli.github.com/) | PR creation, CI monitoring |
| `git` | Version control, worktree management |

### Optional

| Dependency | Used by | Purpose | Fallback |
|------------|---------|---------|----------|
| [superpowers plugin](https://github.com/anthropics/claude-plugins-official) | Both | TDD, brainstorming, systematic debugging, code review skills | Commands still work but skip skill invocations |
| [worktrunk](https://github.com/max-sixty/worktrunk) | Both | Git worktree management | Falls back to `git worktree` |
| Linear MCP server | Both | Fetch/update issue tickets | Manual ticket context required |

## Notes

- The `{{PLACEHOLDER}}` variables inside the **Implementer Prompt Template** section of `fix-issue` are runtime substitutions filled by the orchestrating agent during execution. Do **not** edit these — they are not user configuration.
- These commands are designed for issue-driven development with Linear as the issue tracker. To adapt for GitHub Issues, Jira, or other trackers, replace the Linear MCP tool references with your tracker's equivalents.
- The legacy `commands/` directory is kept for backward compatibility with manual copy installation.

## License

MIT
