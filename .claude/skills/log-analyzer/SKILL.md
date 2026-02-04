---
name: log-analyzer
description: Analyzes CodeBlend logs to find errors and warnings, investigates source code for root causes, and proposes fixes. Triggers on "analyze logs", "check logs", "log issues", "debug errors", or "investigate logs".
---

# Log Analyzer Skill

This skill analyzes CodeBlend logs from the `log-debug/.codeblend/` directory, categorizes errors and warnings, investigates the source code to find root causes, and provides actionable fix suggestions.

## When to Apply This Skill

Apply this skill when the user:

- Asks to "analyze logs" or "check logs"
- Wants to find errors or warnings in logs
- Asks to "debug" or "investigate" issues
- Mentions "log issues" or "log errors"
- Wants to understand why something failed

**Do NOT apply** when:

- User is asking about code changes unrelated to logs
- User explicitly wants to read a specific log file without analysis

## Log Format Reference

CodeBlend uses Winston logging with two sources:

### Extension Logs (vscode/src/libs/logger/)
```
[TIMESTAMP] [Extension] [LEVEL] [Caller @ file:line] message {metadata}
```

### Server Logs (local-server/libs/logger/)
```
[TIMESTAMP] [LEVEL] message {metadata}
```

**Log Levels**: DEBUG, INFO, WARN, ERROR

**Log Locations**:
- `log-debug/.codeblend/vscode/sessions/<session-id>/codeblend-*.log` - Extension logs
- `log-debug/.codeblend/vscode/sessions/<session-id>/codeblend-server-*.log` - Server logs

## Workflow

### Step 1: Discover Log Files

Find all log files in the log-debug directory:

```bash
# Find all log files
find log-debug/.codeblend -name "*.log" -type f 2>/dev/null

# Get log file sizes and line counts
wc -l log-debug/.codeblend/**/*.log 2>/dev/null
```

### Step 2: Extract Errors and Warnings

Search for ERROR and WARN level log entries:

```bash
# Find all errors
grep -r "\[ERROR\]" log-debug/.codeblend --include="*.log"

# Find all warnings
grep -r "\[WARN\]" log-debug/.codeblend --include="*.log"

# Find errors with context (3 lines before/after)
grep -r -B3 -A3 "\[ERROR\]" log-debug/.codeblend --include="*.log"
```

Also look for common error patterns in log messages:
- `failed` / `Failed`
- `error:` / `Error:`
- `exception` / `Exception`
- `timeout` / `Timeout`
- `rejected` / `Rejected`
- `ENOENT` / `EACCES` / `EPERM` (file system errors)
- `ECONNREFUSED` / `ETIMEDOUT` (network errors)

```bash
# Search for error keywords (case-insensitive)
grep -ri "failed\|error:\|exception\|timeout\|rejected\|ENOENT\|EACCES\|EPERM\|ECONNREFUSED\|ETIMEDOUT" log-debug/.codeblend --include="*.log"
```

### Step 3: Categorize Issues

Group discovered issues into categories:

| Category | Patterns | Source Code Location |
|----------|----------|---------------------|
| **Authentication** | auth, token, login, logout, oauth | `vscode/src/core/auth/`, `local-server/controller/auth/` |
| **Server Communication** | RPC, JSON-RPC, stdin, stdout, connection | `vscode/src/libs/local-server/`, `local-server/libs/rpc-server/` |
| **Git Operations** | git, commit, HEAD, refs, branch, checkout | `local-server/libs/git-tracker/` |
| **File Watching** | watcher, parcel, chokidar, file change | `local-server/libs/file-watcher/` |
| **Document Tracking** | document, line state, decoration | `vscode/src/core/codeblend-manager.ts`, `local-server/core/document-state-manager.ts` |
| **Upload/Telemetry** | upload, EventHub, telemetry, Azure | `local-server/libs/eventbus-manager/` |
| **Session Management** | session, restore, start, stop | `local-server/core/session-lifecycle-manager.ts` |
| **File System** | ENOENT, EACCES, EPERM, path, directory | Various |
| **AI Detection** | AI, paste, clipboard, copilot, heuristic | `vscode/src/core/ai-detector.ts` |

### Step 4: Investigate Root Cause

For each error/warning found:

1. **Extract the source location** from the log entry:
   - For extension: `[Caller @ file:line]` pattern
   - For server: Check stack trace or message context

2. **Find the source code**:
   ```bash
   # Search in vscode extension
   grep -rn "error message or pattern" vscode/src/

   # Search in local-server
   grep -rn "error message or pattern" local-server/
   ```

3. **Read the relevant code** around the error location to understand:
   - What condition triggers the error?
   - What are the input parameters?
   - What exception is being caught/thrown?

4. **Trace the call path** if needed:
   - Find callers of the function
   - Understand the data flow

### Step 5: Generate Report

Present findings in a structured format:

```markdown
## Log Analysis Report

**Analyzed**: [timestamp range]
**Sessions**: [list of session IDs]
**Total Issues Found**: X errors, Y warnings

---

### Issue #1: [Brief Description]

**Category**: [Authentication/Git/etc.]
**Severity**: ERROR/WARN
**Occurrences**: N times

**Log Entries**:
```
[paste relevant log entries]
```

**Source Location**: `file:line`

**Root Cause Analysis**:
[Explain what's happening and why]

**Proposed Fix**:
```typescript
// Show code changes if applicable
```

**Impact**: [What happens if not fixed]

---

### Issue #2: ...
```

### Step 6: Summary and Next Steps

Provide:

1. **Priority ranking** of issues by severity and impact
2. **Quick wins** - issues that can be fixed easily
3. **Deeper investigation needed** - issues requiring more context
4. **Pattern observations** - recurring issues that suggest systemic problems

## Examples

### Example: Server Connection Error

**Log Entry**:
```
[2026-01-27 11:18:58] [Extension] [ERROR] [LocalServerManager.start @ local-server-manager.ts:145] Failed to start server {"error":"ENOENT: no such file or directory"}
```

**Analysis**:
1. Category: Server Communication
2. Source: `vscode/src/libs/local-server/local-server-manager.ts:145`
3. Root Cause: Server executable not found in expected path
4. Fix: Ensure server is built with `npm run build:server` before running extension

### Example: Git Watcher Error

**Log Entry**:
```
[2026-01-28 12:45:05] [DEBUG] No matching delete found, deferring create for move detection {"filePath":"..."}
```

**Analysis**:
1. Category: File Watching (not an error, just debug info)
2. Source: `local-server/libs/file-watcher/file-watcher-handler.ts`
3. This is expected behavior for file move detection heuristics

## Key Source Files

### VSCode Extension
- `vscode/src/extension.ts` - Entry point
- `vscode/src/core/codeblend-manager.ts` - Core document tracking
- `vscode/src/core/ai-detector.ts` - AI detection heuristics
- `vscode/src/libs/local-server/local-server-manager.ts` - Server management
- `vscode/src/libs/logger/logger.ts` - Logging implementation

### Local Server
- `local-server/main.ts` - Entry point
- `local-server/core/codeblend-manager.ts` - Core orchestrator
- `local-server/core/document-state-manager.ts` - Document state tracking
- `local-server/libs/git-tracker/git-tracker.ts` - Git monitoring
- `local-server/libs/file-watcher/file-watcher-handler.ts` - File watching
- `local-server/libs/eventbus-manager/eventbus-manager.ts` - Telemetry upload
- `local-server/libs/logger/logger.ts` - Logging implementation

## Guidelines

- **Always check for false positives**: Words like "Exception" in class names (e.g., `BenignException.cs`) are not actual errors
- **Context matters**: A DEBUG message about "failed" may be expected behavior
- **Check timestamps**: Correlate issues with specific user actions or git operations
- **Consider environment**: Some errors only occur in specific conditions (Windows vs Linux, etc.)
- **Privacy**: Log entries may contain file paths but should not contain secrets
