---
name: review-pr
description: "Review a PR against its issue ticket requirements and code quality standards"
argument-hint: "<PR_NUMBER>"
---

# Review PR

Review a pull request by verifying it achieves the linked issue ticket's requirements, then run a code quality review.

## Configuration

Edit these values for your project.

- **Issue prefix pattern**: `ABC` (your Linear project prefix, used to extract ticket IDs from branch names/PR titles via regex `({prefix})-(\d+)`)
- **Issue tracker**: Linear (requires a Linear MCP server — any MCP server that provides `get_issue` tools)
- **Worktree tool**: worktrunk preferred (`wt`), falls back to `git worktree` if not installed

## Instructions

### Step 1: PR Metadata & Issue Ticket Fetch

1. Get PR info:
   ```bash
   gh pr view $ARGUMENTS --json headRefName,baseRefName,title,body,additions,deletions,changedFiles,author
   ```

2. Extract the issue identifier from the branch name or PR title using your configured issue prefix pattern (e.g., `(ABC)-(\d+)`). Convert to the issue tracker identifier format (e.g., `ABC-109`).

3. If an identifier is found, use the issue tracker MCP tool (`get_issue`) with the identifier to fetch: title, description, acceptance criteria, priority, and status.

4. If no identifier is found, ask the user for the issue ticket ID. Do not proceed without ticket context.

5. Report the PR title, branch, and issue ticket summary to the user before proceeding.

### Step 2: Ticket Verification (in worktree)

Create a worktree for the PR branch and run a subagent inside it.

1. **Create worktree**:

   Check for worktrunk: `which wt`
   - **worktrunk available**: `wt switch pr:{PR_NUMBER} --no-cd -y`, then `wt list` to get the worktree path.
   - **worktrunk not available**:
     ```bash
     PR_BRANCH=$(gh pr view $ARGUMENTS --json headRefName -q '.headRefName')
     WT_PATH="../$(basename $PWD)-worktrees/pr-$ARGUMENTS"
     git fetch origin "$PR_BRANCH"
     git worktree add "$WT_PATH" "origin/$PR_BRANCH"
     ```

2. Get the worktree path from the output above.

3. **Spawn an Agent**. Since the subagent cannot access MCP tools, embed ALL context into the prompt.

**Context to embed in the subagent prompt:**
- PR number, title, author, PR body
- Issue ticket: title, description, acceptance criteria (full text verbatim)
- Worktree path (for `cd`)

**Subagent tasks:**

> **Setup:**
> 1. Move to the worktree directory:
>    ```bash
>    cd {WORKTREE_PATH}
>    ```
>
> 2. Get diff stats to understand scope:
>    ```bash
>    git diff --stat origin/{BASE_BRANCH}...HEAD
>    ```
>
> 3. Get the full diff (if under 50 files; otherwise review file-by-file):
>    ```bash
>    git diff origin/{BASE_BRANCH}...HEAD
>    ```
>
> **Phase 1: Ticket Understanding**
>
> Extract concrete requirements from the issue ticket:
> - Goal (what problem does it solve?)
> - Acceptance criteria (list as individual requirements)
> - Preconditions and constraints
>
> **Phase 2: Achievement Verification**
>
> For each requirement from Phase 1, read the diff and implementation code to determine:
> - ✅ Achieved: Code satisfies the requirement (cite evidence: file:line)
> - ❌ Not achieved: Requirement is not reflected in the code
> - ⚠️ Partial: Partially achieved but gaps remain (specify what's missing)
>
> For each requirement, provide one-sentence justification for the judgment.
>
> **Phase 3: Out-of-Scope Change Detection**
>
> Identify changes in the diff that are not directly related to the ticket requirements:
> - File name and summary of changes
> - If relevance is unclear, report as "judgment pending"
> - Include refactoring, formatting fixes, dependency updates, etc.
>
> **Output format:**
>
> ```
> ## Ticket Requirements
> 1. [Requirement 1 description]
> 2. [Requirement 2 description]
> ...
>
> ## Achievement Status
> 1. ✅/❌/⚠️ [Requirement 1] — evidence (file:line)
> 2. ✅/❌/⚠️ [Requirement 2] — evidence (file:line)
> ...
>
> ## Out-of-Scope Changes
> - [file name]: [summary of changes]
> (or "None")
> ```

4. After review completes, inform the user of the worktree path (so they can run tests manually). If the user says it's no longer needed, remove the worktree:
   - worktrunk: `wt remove {BRANCH}`
   - git worktree: `git worktree remove {WT_PATH}`

### Step 3: Code Quality Review (superpowers skill)

Invoke the `superpowers:requesting-code-review` skill for code quality review.

Pass the following to the skill's placeholders:
- **DESCRIPTION**: PR title + PR body summary
- **PLAN_OR_REQUIREMENTS**: Issue ticket acceptance criteria (fetched in Step 1)
- **BASE_SHA**: `origin/{BASE_BRANCH}`
- **HEAD_SHA**: `origin/{HEAD_BRANCH}`

### Step 4: Consolidate and Present Results

Consolidate results from Step 2 (ticket verification) and Step 3 (code quality review) and present to the user.

If the user wants to post comments on the PR, submit them via `gh pr review`.
