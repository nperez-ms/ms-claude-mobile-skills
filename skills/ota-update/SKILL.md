---
name: ota-update
description: >
  Publishes an OTA (Over-The-Air) update for the mobile app using EAS Update.
  Use when the user says: "publish update", "OTA", "ota update", "update",
  "push update", "eas update", "canary", "rollout".
  Supports full updates and canary (progressive rollout).
allowed-tools: Bash(yarn update*), Bash(yarn canary*), Bash(npx eas-cli@latest *), Bash(git status), Bash(git log *)
---

# OTA Update - EAS Update

Publishes Over-The-Air updates using EAS Update for ms-app.

## Expected argument

The user passes the update type as argument: `$ARGUMENTS`

Format: `/ota-update <channel> [canary]`

- **channel**: `dev` or `prod`. Default: `dev`
- **canary** (optional): if included, performs a progressive rollout at 15%

If no arguments were provided, ask:
1. Which channel? (dev / prod)
2. Full update or canary (progressive rollout)?

## Update types

### 1. Full update (100% of users)

| Channel | Command |
|---------|---------|
| dev | `yarn update:dev` → `MODE=development npx eas-cli@latest update --channel development --message "dev update"` |
| prod | `yarn update:prod` → `MODE=production npx eas-cli@latest update --channel production --message "prod update"` |

### 2. Canary (progressive rollout at 15%)

| Channel | Command |
|---------|---------|
| dev | `yarn canary:dev:start "<message>"` |
| prod | `yarn canary:start "<message>"` |

For canary, ask the user for a descriptive update message.

### 3. Canary operations

| Action | Dev | Prod |
|--------|-----|------|
| Edit rollout % | `yarn canary:dev:edit` | `yarn canary:edit` |
| Revert canary | `yarn canary:dev:revert` | `yarn canary:revert` |
| List updates | `yarn canary:dev:list` | `yarn canary:list` |
| View detail | — | `yarn canary:view` |
| View channel | — | `yarn canary:channel` |

## Pre-checks

1. **Check for uncommitted changes:**

```bash
git status --porcelain
```

EAS Update packages local code (doesn't require a commit like EAS Build), but it's good practice to have everything committed.

2. **Show summary before publishing:**

- Channel: `<channel>`
- Type: full / canary
- Branch: output of `git branch --show-current`
- Latest commit: output of `git log --oneline -1`
- Modified files vs latest commit: `git diff --name-only HEAD`

Ask for confirmation before executing, especially for **prod**.

## Post-update

Inform the user:
- The update was published successfully
- Users will receive it when they reopen the app
- If canary: only 15% of users will receive it initially
- They can verify with `eas update:list` or at https://expo.dev
