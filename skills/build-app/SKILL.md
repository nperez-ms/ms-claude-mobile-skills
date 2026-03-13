---
name: build-app
description: >
  Runs mobile app builds with EAS Build for iOS and/or Android on the specified profile.
  Use when the user says: "build", "compile", "generate build", "upload to stores",
  "production build", "dev build", "eas build".
  Accepts arguments: platform (ios, android, all) and profile (dev, prod).
allowed-tools: Bash(eas *), Bash(npx eas-cli@latest *), Bash(yarn build*), Bash(git status), Bash(git diff --staged --name-only)
---

# Build App - EAS Build

Runs ms-app builds using EAS Build with auto-submit to stores.

## Expected argument

The user passes platform and profile as arguments: `$ARGUMENTS`

Format: `/build-app <platform> <profile>`

- **platform**: `ios`, `android` or `all` (both). Default: `all`
- **profile**: `dev` or `prod`. Default: `dev`

If no arguments were provided, ask:
1. Which platform? (ios / android / all)
2. Which profile? (dev / prod)

## Command mapping

| Platform | Profile | Command |
|----------|---------|---------|
| android | dev | `yarn build:android:dev` → `MODE=development eas build -p android --profile development --auto-submit` |
| ios | dev | `yarn build:ios:dev` → `MODE=development eas build -p ios --profile development --auto-submit` |
| android | prod | `yarn build:android:prod` → `MODE=production eas build -p android --profile production --auto-submit` |
| ios | prod | `yarn build:ios:prod` → `MODE=production eas build -p ios --profile production --auto-submit` |
| all | dev | Run `build:android:dev` and `build:ios:dev` in parallel |
| all | prod | Run `build:android:prod` and `build:ios:prod` in parallel |

## Pre-checks

Before running the build:

1. **Check for uncommitted changes:**

```bash
git status --porcelain
```

If there are changes, warn the user: "There are uncommitted changes. EAS Build uses the latest commit. Do you want to continue anyway?"

2. **Confirm the build before executing:**

Show the user:
- Platform: `<platform>`
- Profile: `<profile>`
- Current branch: output of `git branch --show-current`
- Latest commit: output of `git log --oneline -1`

Ask for confirmation before executing.

## Execution

Run the corresponding command. Builds run on EAS servers, so the command initiates the build and shows progress/link.

## Post-build

Inform the user:
- The build has been initiated on EAS
- Auto-submit is enabled (it will be automatically uploaded to the store)
- They can check the status at https://expo.dev or with `eas build:list`

### Target stores

| Profile | iOS | Android |
|---------|-----|---------|
| dev | App Store Connect (ascAppId: 6754281580) | Google Play - Internal track (draft) |
| prod | App Store Connect (ascAppId: 6752782170) | Google Play - Production track (draft) |
