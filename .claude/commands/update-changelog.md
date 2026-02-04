Update the CHANGELOG.md file by analyzing git history.

## Instructions

1. **Identify version changes** - Search git history for version bumps in package.json:
   ```
   git log -p -- <package-path>/package.json | grep -E "(\"version\":|^commit )"
   ```

2. **Map commits to versions** - For each version range, get the commits:
   ```
   git log --oneline <start-commit>..<end-commit> -- <folder-paths>
   ```

3. **Categorize changes** using [Keep a Changelog](https://keepachangelog.com/) format:
   - **Added** - New features
   - **Changed** - Changes in existing functionality
   - **Deprecated** - Soon-to-be removed features
   - **Removed** - Removed features
   - **Fixed** - Bug fixes
   - **Security** - Vulnerability fixes

4. **Write changelog entries** - Group related commits, use clear descriptions, include approximate dates

## Parameters

- **Changelog path**: $ARGUMENTS (e.g., `vscode/CHANGELOG.md`)
- **Folders to analyze**: Extract from changelog path context

## Example Usage

```
/update-changelog vscode/CHANGELOG.md
```
