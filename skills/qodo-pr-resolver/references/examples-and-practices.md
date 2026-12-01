# Examples and Best Practices

Worked runs and the per-phase habits behind [SKILL.md](../SKILL.md). The workflow, gates and "never" rules live in SKILL.md; this file only illustrates them.

## Key Features

- 🎯 **Severity-based prioritization** (CRITICAL → HIGH → MEDIUM → LOW)
- 🧪 **Automatic test integration** and CI check fixing
- 📦 **Smart commit strategy** (functional vs cosmetic separation)
- 💬 **Standardized reply templates**
- 🧾 **Structured findings** from Qodo's own record (`qodo read pr-review-session findings`), not scraped HTML
- 🎯 **Head-SHA freshness**: works only on a review of the code that is actually on the PR
- ✅ **Outcomes recorded in Qodo** (`mark-implemented` / `dismiss`), which also resolves the PR threads and clears the merge block
- 🔍 **Multi-issue detection** and verification
- 🔄 **Fresh data verification** for completion
- ⏳ **Auto-wait for Qodo review** via cron polling when review is still generating

## Quick Examples

**Example 1: Review already ready (structured path)**
```
/qodo-pr-resolver

→ Pre-check: All code pushed ✓, checkout matches PR head ✓
→ Phase 0: qodo CLI 2.1.0, logged in → structured path
→ Phase 0: review_session completed at head a1b2c3d ✓

→ Phase 1: 2 open findings (1 action_required, 1 remediation_recommended)
→ Phase 1: Launching 2 sub-agents in parallel to analyze each finding...
→ Phase 1: All sub-agents complete. Findings annotated with severity.

→ Phase 2: AskUserQuestion (multi-select): "Which Qodo findings should I fix?"
   User: selects HIGH service.py:42; MEDIUM utils.py:18 stays "defer"

→ Phase 3: Fix #1 (HIGH) → commit ✓
→ Phase 3: Running tests ✓
→ Phase 3: Pushing all commits...
→ Phase 3: Approved: qodo pr-review-session dismiss --reason deferred (1 finding) ✓
→ Phase 3: Posted /agentic_review, polling for a review at the new head...
→ Summary: 1 HIGH fixed (awaiting Qodo re-attribution), 1 MEDIUM deferred
→ PR: https://github.com/owner/repo/pull/123
```

**Example 2: Review still generating (polling)**
```
/qodo-pr-resolver

→ Checking Qodo review status... review_session.status = started
→ Setting up polling every 2 minutes...
→ Cron job created. You can keep working; I'll notify you when the review is ready.

  [2 minutes later - cron fires]
→ Polling... Qodo review still generating.

  [2 more minutes - cron fires]
→ Polling... Review is ready! Deleting cron job.
→ Running /qodo-pr-resolver...
→ [Proceeds with Phase 1: Analyze → Confirm → Execute]
```

## Best Practices

### Analysis Phase
- **One sub-agent per issue**: Each Qodo issue gets its own Agent(subagent_type="general-purpose") call; never analyze issues inline in the parent process
- **Launch all at once**: Put all Agent tool calls in a single response so they run concurrently
- **Pass full context**: Each sub-agent needs the file path, line range, and the finding ID with its description and evidence (fallback path: raw HTML body and comment IDs)
- **Severity first**: Classify before recommending action
- **Detect multi-issue**: Look for "AND", "also", "additionally"
- **Include CI checks**: Analyze failing checks alongside comments

### Confirmation Phase
- **Always use AskUserQuestion**: Never skip confirmation: this is a hard gate before Phase 3 (only a valid caller's go answers it)
- **One multi-select question**: findings in Qodo's order, nothing pre-selected, recommendation in each description
- **Smart defaults**: If user says "go ahead" → CRITICAL/HIGH=fix, MEDIUM=defer, LOW=fix(batch)

### Execution Phase
- **One commit per fix**: Apply → commit for each issue before moving to the next
- **Preserve Qodo's order**: Process issues in Qodo's original order, not re-sorted by severity
- **Verify multi-issue**: Confirm ALL sub-issues addressed
- **Test before push**: NEVER push failing tests
- **Use templates**: Consistent professional replies
- **Record outcomes in Qodo**: `dismiss` / `mark-implemented` only after the user approves the exact command (or a valid caller's go, for `mark-implemented` only)
- **Show PR URL**: Print the PR link at the end
- **Fresh verification**: Always re-fetch to confirm completion
