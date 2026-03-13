---
name: cmg
description: >
  Generates professional commit messages with the corporate format [AMS-TICKET]: Title + detailed description.
  Use whenever the user mentions: commits, commit messages, PR, pull request, git commit,
  or when they ask for help describing what they did in their code.
  This skill is specific to mobile repos: ms-app (AMS prefix).
disable-model-invocation: true
allowed-tools: Bash(git *)
---

# Commit Message Generator (Mobile)

Generates commit messages following the team's corporate standard for mobile projects.

## Automatic repository context

Information gathered automatically when the skill is invoked:

- Current repository: !`git rev-parse --show-toplevel`
- Current branch: !`git branch --show-current`
- Modified files: !`git diff --staged --name-only`
- Full diff: !`git diff --staged`

## Expected argument

The user passes the ticket number as argument: `$ARGUMENTS`

If no ticket was provided, try to extract it from the branch name (pattern: `feat/AMS-123-description`, `fix/AMS-456-something`).
If it cannot be detected, ask before continuing.

## Prefix rules

For mobile projects the prefix is always **AMS**.

| Prefix | Repositories |
|--------|-------------|
| `AMS`  | `ms-app`, `ms-web`, `ms-web-auth`, `ms-toolkit` |

## Process

### 1. Analyze the diff automatically

With the diff obtained above:
- Identify the **main purpose** of the change (don't list every file)
- Understand the **impact** on the system
- Detect if it's: new feature, fix, refactor, config, dependencies, tests, etc.

### 2. Generate the message

**Title (first line):**
- Format: `[AMS-NUMBER]: Title`
- Clear, use infinitive or noun form (e.g., "Add OAuth2 support")
- Maximum ~72 characters total
- Do not end with a period

**Description (body):**
- Separated from the title by a blank line
- Explain **what was done and why**, not how
- Precise technical language
- Mention affected components or modules at a high level (e.g., `modules/auth`, `shared/components/ui`)
- 2-5 sentences

### 3. Present the result

Show the message in a code block ready to copy:

```
[AMS-150]: Update Android adaptive icon

Replaced the Android adaptive icon in app.config.ts and updated the
corresponding asset. Also added bottom sheet modal dismiss in the
login form to improve UX.
```

Then ask if they want to adjust anything (tone, level of detail, wording).

## Reference examples

### Example 1 — Feature in ms-app
```
[AMS-122]: Implement Login v2 with new design

Replaced the login screen with the new v2 design that includes
support for social login (Google, Apple) and email OTP. Created
components in modules/auth and integrated with Auth0.
```

### Example 2 — Fix in ms-app
```
[AMS-124]: Fix authentication flow in Login v2

Fixed issues with authentication state handling and post-login
redirect. Adjusted NavigationGuard to properly handle edge cases
for expired sessions.
```

### Example 3 — UI Component
```
[AMS-148]: Create HelpButton component with gluestack Fab

Implemented the floating help button using the gluestack-ui Fab
component. Placed in the bottom-right corner following the design
pattern defined by the UX team.
```
