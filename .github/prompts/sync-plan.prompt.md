---
name: "sync-plan"
description: "Two-way sync plan with conflict detection and human approval"
---

# Generate Sync Plan (Two-Way Sync)

## Objective

Create a detailed sync plan that:
1. Detects changes in both local markdown AND remote (Jira/Confluence)
2. Identifies conflicts requiring human decision
3. Proposes merge strategy
4. Waits for approval before execution

## Instructions

### 1. Discover All Files with Sync Info

**Find files with:**
- `sync.jira` section (Jira-synced files)
- `sync.confluence` section (Confluence-synced files)

### 2. For Each File, Check Both Directions

**Local State:**
- Read file content
- Check last modified timestamp
- Compare to `synced_at` in frontmatter

**Remote State:**
- Fetch current content from Jira/Confluence
- Check remote last updated timestamp
- Compare to `synced_at` in frontmatter

### 3. Determine Sync Direction

**Scenario A: Local Changed, Remote Unchanged**
- Direction: Local → Remote (UPDATE)
- Conflict: No
- Action: Push local changes to remote

**Scenario B: Remote Changed, Local Unchanged**
- Direction: Remote → Local (PULL)
- Conflict: No
- Action: Pull remote changes to local

**Scenario C: Both Changed**
- Direction: Both (CONFLICT)
- Conflict: YES
- Action: Show diff, ask user to resolve

**Scenario D: Neither Changed**
- Direction: None (IN SYNC)
- Conflict: No
- Action: Skip

### 4. Generate Sync Plan

**For each file, show:**

```markdown
## File: [filename]

**Sync Target:** [Jira issue or Confluence page]
**Last Synced:** [synced_at timestamp]

**Local Status:**
- Modified: [timestamp]
- Changes: [list of changes]

**Remote Status:**
- Modified: [timestamp]
- Changes: [list of changes]

**Conflict Detected:** [YES/NO]

**Proposed Action:**
[numbered list of merge actions]

**User Decision Required:**
- Accept proposed merge? (yes/no)
- Or: Choose version (local/remote)
- Or: Skip this file
```

### 5. Handle Conflicts

**For conflicting files:**

**Option 1: Three-way merge**
- Identify common ancestor (last synced version)
- Apply non-conflicting changes from both sides
- Flag truly conflicting sections for user

**Option 2: Manual choice**
- Show local version
- Show remote version
- Ask user: "Which version do you want to keep?"

**Option 3: Skip**
- Leave file unchanged
- Mark as requiring manual resolution

### 6. Preview Full Plan

**Summary:**
```
Sync Plan Summary
─────────────────────────────────────────────
Files Analyzed: [total]

IN SYNC (no action needed):
- [list]
Total: [count]

LOCAL → REMOTE (push changes):
- [list with descriptions]
Total: [count]

REMOTE → LOCAL (pull changes):
- [list with descriptions]
Total: [count]

CONFLICTS (both changed):
- [list with descriptions]
Total: [count]

SKIPPED (manual resolution required):
- [list with reasons]
Total: [count]
─────────────────────────────────────────────

Next Steps:
1. Review conflict resolutions above
2. Confirm plan (type 'approve' to proceed)
3. I'll execute the sync actions
```

### 7. Wait for Approval

**Ask user:**
```
Do you approve this sync plan?
- Type 'approve' to execute
- Type 'skip [filename]' to exclude specific files
- Type 'cancel' to abort
```

### 8. Execute Approved Plan

**For each approved action:**
1. Execute sync (push/pull/merge)
2. Update frontmatter with new `synced_at`
3. Report success or failure

### 9. Final Report

```
Sync Plan Execution Complete
─────────────────────────────────────────────
✅ Successfully synced: [count] files
❌ Failed: [count] files
⏭️ Skipped: [count] files

Updated Files:
- [list of synced files with actions]

Skipped Files (require manual review):
- [list with reasons]
─────────────────────────────────────────────
```

## Edge Cases

### Remote Deleted Since Last Sync
- If `sync.jira.issue_key` exists but issue deleted
- Action: Warn user, ask if should remove sync info or recreate

### Local Deleted Since Last Sync
- If file exists in Jira/Confluence but not locally
- Action: Ask if should pull back or delete remote

### Frontmatter-Only Changes
- If only `status`, `assignee` fields changed (not description)
- Action: Auto-merge (low risk)

### Description Conflicts
- If both local and remote description changed
- Action: Show diff, require user decision

## Configuration

**Conflict Strategy:** Three-way merge (default)
**Auto-Merge:** Frontmatter fields only
**Require Approval:** Always (safety gate)
