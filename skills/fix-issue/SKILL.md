---
name: fix-issue
description: "Issue ticket → investigate → worktree → TDD → PR (use --investigate-only to stop after investigation)"
argument-hint: "<TICKET_ID> [--investigate-only]"
---

# Fix Ticket

End-to-end workflow: from issue ticket to investigation, implementation, and PR creation.

## Configuration

Edit these values for your project. The rest of the command references this section.

- **Developer prefix**: `your-name` (used in branch names, e.g., `your-name/ABC-123-fix-auth`)
- **Issue prefix pattern**: `ABC` (your Linear project prefix, used to extract ticket IDs from branch names)
- **Package manager**: `npm` (or `pnpm`, `yarn`, etc.)
- **Workspace command**: `npm -w {pkg}` (for monorepos; leave empty for single-package repos)
- **Communication language**: English (language for conversation with the user; code/commits/PR body are always in English)
- **Issue tracker**: Linear (requires a Linear MCP server — any MCP server that provides `get_issue`, `list_comments`, `save_comment` tools)
- **PR template path**: `.github/PULL_REQUEST_TEMPLATE.md`

## Mode Detection

- `<TICKET_ID>` → Full workflow (but if already on a worktree, skip P5 → resume from P6)
- `<TICKET_ID> --investigate-only` → Stop after P3
- No arguments → Extract ticket ID from `git branch --show-current` (pattern: `{developer-prefix}/{issue-prefix}-{number}-*`) and resume from P6

## Conventions

- **Branch**: `{developer-prefix}/{issue-prefix}-{number}-{slug}` (lowercase, hyphenated)
- **PR**: Title `fix|feat|chore({issue-prefix}-{number}): {summary}`, body follows the PR template, includes `Closes {ISSUE-PREFIX}-{NUMBER}`
- **Commits**: Conventional commits, split by logical unit, `--amend` is prohibited
- **Project rules**: Always refer to the target app's `CLAUDE.md` for architecture patterns, libraries, and coding standards
- **Recovery principle**: If problems occur from P5 onward (wrong push target / worktree corruption) → do NOT run destructive operations, report to user instead
- **Critical review severity levels** (shared across P2 and P3 review loops):

| Severity | Criteria |
|----------|----------|
| **CRITICAL** | Proceeding would lead to the wrong direction / unavoidable rework |
| **MEDIUM** | Can proceed but rework risk exists midway |
| **LOW** | Quality improvement suggestion (does not block progress) |

Loop control (shared): CRITICAL / MEDIUM present → fix and proceed to next round. None → converged. Maximum 3 rounds. Phase-specific criteria are defined in each section.

## Complexity and Execution Path

Determined after P1. Criteria:

| Judgment | Condition | Execution Path |
|----------|-----------|----------------|
| **simple** | Impact ≤3 files / ≤100 lines expected / hypothesis converges immediately / non-security | Fast path: P1→P3→P5→P6(direct)→P8→P9 |
| **normal** | Everything else | Full path: P1→P2→P3→P4→P5→P6(subagent)→P7→P8→P9 |
| **complex** | Security-related / high regression risk / impact >5 files | Full path + P4 requires user agreement + P7 review mandatory |

When in doubt, escalate one level up.

---

## P1. Ingest (Parallel Fetch)

In a single message, fetch in parallel:

- Issue tracker MCP: `get_issue` + `list_comments` for the ticket
- `Read MEMORY.md` → related memories
- `git log -n 20 --oneline`
- Conditional: bug → Sentry / regression → git blame / past PRs → `gh pr list --search "{prefix}" --limit 10`

## P2. Ticket Review

Critically review the ticket content before starting investigation. If ticket quality is low, investigation will go in the wrong direction, causing rework.

**Skip conditions** (if any is met, skip → proceed to P3):
- Complexity is **simple** (ticket is clear enough to be judged simple)
- Issue comments contain an existing `## Investigation Results` section (= already reviewed in a past session)

**Review loop**: Maximum 3 rounds. `Agent(general-purpose, model="opus")` reviews against these criteria. Severity follows the shared criteria in the Conventions section.

Review criteria:
- **Goal clarity**: Is the expected outcome specific? (For bugs: "correct behavior"; for features: "acceptance criteria")
- **Reproducibility / Verifiability**: For bugs: are reproduction steps specific? For features: is there a clear definition of done?
- **Scope**: Is it clear what's in/out of scope? Are multiple independent concerns mixed into one ticket?
- **Contradictions / Ambiguity**: Contradictions in the description, multiple interpretations, implicit assumptions?
- **Information sufficiency**: Is all necessary information provided (environment, version, error messages, screenshots, etc.)?

Phase-specific severity:
- CRITICAL: Goal undefined, contradictory requirements, multiple independent concerns in scope
- MEDIUM: Partially unclear reproduction steps, undefined edge case behavior, implicit assumptions
- LOW: Suggestions for more specific wording, additional reference links

**Agent prompt**: Explicitly pass ticket content to the subagent. Include:
- Ticket ID and title
- Full description
- All comments (if any)
- Labels, priority, assignee
- The 5 review criteria above
- Phase-specific severity definitions

**Loop control**:
1. CRITICAL / MEDIUM findings → `AskUserQuestion` to confirm with user (present list of findings + questions) → incorporate answers into next round (re-fetch ticket if updated)
2. No CRITICAL / MEDIUM (LOW only or no findings) → **converged** → proceed to P3 (retain LOW findings as reference notes)
3. After 3 rounds with remaining CRITICAL / MEDIUM → end loop → report remaining findings and ask user via `AskUserQuestion` ("proceed with known risks" / "clean up ticket first")

**P2 deliverables**: After convergence, retain and pass to downstream phases (P3, P6):
- List of user clarifications (question-answer pairs)
- Resolved ambiguities and confirmed assumptions
- Remaining LOW findings (as reference)

**Round handoff**: For round 2+, include in agent prompt:
- Round number (e.g., Round 2/3)
- Previous round findings (with severity)
- User answers and supplementary information
- Updated ticket content if modified
- "Whether previous round's findings were resolved by answers" as an additional review criterion

---

## P3. Investigate

**Handoff check**: If issue comments contain `## Investigation Results` / `### Root Cause`, adopt those findings (latest > description). Otherwise, start new investigation.

**New investigation**:

- Bug → `superpowers:systematic-debugging` (multiple hypotheses → verification → narrowing)
- Feature / ambiguous spec → `superpowers:brainstorming`

**Critical review loop (normal/complex)**: After investigation, before report output, run critical review iteratively. Maximum 3 rounds. User alignment happens in P4, so do NOT ask the user questions here.

Each round: `Agent(general-purpose, model="opus")` reviews against these criteria. Severity follows the shared criteria in the Conventions section.

Review criteria:
- Is the root cause identification correct? (Are there other candidate causes?)
- Is the fix strategy falling into a workaround?
- Are there blind spots in the impact analysis?
- Does the test sketch verify the root cause?

Phase-specific severity:
- CRITICAL: Root cause identified in the wrong location, major blind spot in impact analysis
- MEDIUM: Workaround tendency, insufficient test coverage, unconsidered edge cases
- LOW: Better naming suggestions, additional test scenarios, documentation proposals

**Round handoff**: For round 2+, include in agent prompt:
- Round number (e.g., Round 2/3)
- Previous round findings (with severity)
- How each finding was addressed (what was changed and how)
- "Whether previous round's responses were adequate" as an additional review criterion

**Loop control**:
1. CRITICAL / MEDIUM findings → main agent revises investigation and strategy (re-run `systematic-debugging` / `brainstorming` if needed) → next round
2. No CRITICAL / MEDIUM (LOW only or none) → **converged** → output report → P4
3. After 3 rounds with remaining CRITICAL / MEDIUM → end loop → include remaining findings in report → P4 (for user judgment)

**Root cause resolution principle (MUST)**: Fix strategy must target root cause elimination first. Workarounds are allowed only when:

- Root cause is in an external dependency that cannot be fixed in-house
- Root cause fix would be a breaking change / affect >10 files (→ propose a separate ticket)
- Urgency is high (production incident)

**Workaround detection check**: Verify the proposed strategy does not fall into:
- Adding try-catch to swallow errors / default values on exceptions
- Null checks where the value should never be null
- Value overrides / forced resets / retries that mask symptoms

If detected + acceptable conditions not met → ask user: "This may be a workaround. Should we reconsider fixing the root cause directly?"

**Report output** → save as a comment on the issue (via issue tracker MCP `save_comment`):

```markdown
## Investigation Results: {ID} - {Title}

complexity: simple|normal|complex / investigated_at: {ISO 8601}

### Ticket Review Notes (P2 only)
- User clarifications: (question → answer pairs)
- Confirmed assumptions: (ambiguous points → confirmed content)
### Root Cause (file:line)
### Hypotheses Tested (✅ adopted / ❌ rejected + counter-evidence)
### Impact Analysis
### Fix Strategy
- Recommended: Root cause elimination — affected locations and "why this removes the cause"
- Workaround (if applicable) — justification + follow-up ticket proposal
### Test Sketch
```

**`--investigate-only`**: Stop here. Inform user that `/fix-issue {ID}` can continue.

## P4. Align (normal/complex only)

Present user alignment based on P3 review loop results.

**Content to present**:
- Summary of root cause and fix strategy
- Points revised during review (if any)
- List of remaining LOW findings (if any)
- If review did not converge: remaining CRITICAL / MEDIUM findings with note "could not resolve in 3 rounds"

**Auto-progress conditions (normal only)**: If ALL of the following are met, proceed to P5 without asking:
- Review loop converged (no CRITICAL / MEDIUM)
- No remaining LOW findings
- Root cause identified at file:line / strategy converged to one approach / test strategy is obvious

If the above are not met for normal, and **always for complex**, use `AskUserQuestion` for alignment:
- Options: "Proceed with this strategy" / "Address LOW findings too" / "Change fix strategy" / "Need more investigation"
- complex: Always use `superpowers:brainstorming` for alignment before P5 (auto-progress prohibited)

## P5. Worktree

Check for worktrunk: `which wt`

**worktrunk available**:
- `wt list` to check existing → reuse or `wt switch --create {developer-prefix}/{issue-prefix}-{number}-{slug} --yes`

**worktrunk not available**:
```bash
BRANCH="{developer-prefix}/{issue-prefix}-{number}-{slug}"
WT_PATH="../$(basename $PWD)-worktrees/$BRANCH"
git worktree add -b "$BRANCH" "$WT_PATH"
```

**Setup**: Copy `.env*` files (automatic with worktrunk) → install dependencies → run codegen (if needed).

**Worktree detection**: If `git rev-parse --show-toplevel` returns a worktree path, skip P5 → proceed to P6.

**New session guidance**: After worktree creation and setup, provide the following and end this session:

```
cd {worktree-absolute-path} && claude

# In the new session, run:
/fix-issue {TICKET_ID}
```

Investigation results are saved as an issue comment, so the new session will automatically pick them up via the P3 handoff check.

## P6. Implement + Verify

### Simple path (direct execution)

TDD direct implementation:
1. Reproduction test (Red) → Implementation (Green) → run verify commands
2. Run formatter → commit

Verify command (adapt to your Configuration):
```
{workspace-command} run type-check && {workspace-command} run lint && {package-manager} run format && {workspace-command} test
```

Same test fails 2 consecutive times → run `superpowers:systematic-debugging`. Still unresolved → consult user.

**Simple escalation**: If any of the following occur during implementation → upgrade to normal and restart from P3 critical review loop:
- Affected files grow to 4+
- Changed lines exceed 100
- Unexpected side effects or dependencies discovered

### Normal/Complex path (subagent dispatch)

```
Agent(
  subagent_type="general-purpose",
  model="sonnet",
  description="implement {issue-prefix}-{number}",
  prompt={Implementer Template (see below)}
)
```

**Status handling**:

| Status | Action |
|--------|--------|
| DONE | Proceed to P7 |
| DONE_WITH_CONCERNS | Correctness issue → additional dispatch / Observation → note and proceed to P7 |
| NEEDS_CONTEXT | Build missing info and re-dispatch |
| BLOCKED | `Agent(model="opus")` with systematic-debugging → re-dispatch with results |

**Escalation**: BLOCKED 2 consecutive times → consult user.

## P7. Review (normal/complex only)

1. Run formatter → if diff exists, create new commit
2. `Agent(subagent_type="superpowers:code-reviewer", model="sonnet")` dispatch
3. Security-related changes (auth / user input / secrets / payment / CORS) → additionally run `Skill(security-review)`

**Finding resolution**: CRITICAL/HIGH → fix subagent dispatch (new commit). MEDIUM → address within reason. Existing code issues → out of scope, note for follow-up ticket.

## P8. Push + PR + CI

```bash
git push -u origin {branch}
gh pr create --title "fix({issue-prefix}-{number}): {title}" --body "..."
```

PR body: Follow the PR template, include `Closes {ISSUE-PREFIX}-{NUMBER}` + Test Plan.

**CI monitoring**: `gh pr checks {pr} --watch` (timeout 600s). If exceeded, re-run with `run_in_background` and wait for notification.

**CI failure**: `gh run view --log-failed` → fix subagent dispatch → re-push. Same failure 2 times → consult user.

## P9. Finalize

- `AskUserQuestion`: "Any learnings worth saving to memory?"
- Check `git diff --name-only main...HEAD | cut -d/ -f1-2 | sort -u` for changed apps, provide dev server commands if applicable.

---

## Implementer Prompt Template

The main agent fills `{{placeholder}}` values before dispatching. These are runtime variables, not user configuration.

````
## Task: {{TICKET_ID}} — {{TITLE}}

Issue URL: {{ISSUE_URL}}

### Root Cause
{{ROOT_CAUSE_FILE}}:{{ROOT_CAUSE_LINE}} — {{ROOT_CAUSE_DESCRIPTION}}

### Fix Strategy
{{FIX_STRATEGY}}

### Ticket Clarifications (from P2 review, if applicable)
{{TICKET_CLARIFICATIONS — user clarifications, confirmed assumptions. "N/A" if P2 was not performed.}}

### Affected Files
{{FILE_LIST}}

### Working Directory
{{WORKTREE_ABSOLUTE_PATH}}

### Project Rules
{{RELEVANT_RULES_FROM_APP_CLAUDE_MD}}

### TDD Requirements
1. Bug reproduction test: fails before fix, passes after
2. Root cause regression test: asserts internal state that caused the bug
3. Happy path + edge cases

Workflow: Red → implement → Green.

### Verification
```bash
{{VERIFY_COMMAND}}
```
Run the formatter BEFORE committing.

### Commit Convention
Conventional commits, logical units. Example: `fix({{PREFIX}}-{{NUMBER}}): {what}`

### Retry Policy
- Same test fails 2x → invoke `superpowers:systematic-debugging` internally
- Still failing → return STATUS: BLOCKED with hypothesis and evidence

### Prohibited
- Piping test output through `head` / `tail` / `grep`
- `--no-verify`
- `git commit --amend`

### Output Format
End with: STATUS: DONE | DONE_WITH_CONCERNS | BLOCKED | NEEDS_CONTEXT

Provide: summary of changes, test results, and status-specific details.
````

## Usage

```
/fix-issue ABC-123                    # Full workflow
/fix-issue ABC-123 --investigate-only # Investigation only
/fix-issue                            # Resume on a feature branch
```
