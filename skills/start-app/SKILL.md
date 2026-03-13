---
name: start-app
description: >
  Starts the local development environment for the mobile app (ms-app) with Expo.
  Use when the user says: "start the app", "start app", "launch expo", "init dev",
  "expo start", "run the app", "spin up the mobile env".
  Checks dependencies, clears cache if needed, and launches the dev server.
allowed-tools: Bash(yarn *), Bash(npx expo *), Bash(expo *), Bash(ls *), Bash(cat .env)
---

# Start App - Local development environment

Starts the ms-app (React Native / Expo) development environment.

## Pre-checks

Run these verifications before starting:

1. **Verify we are in the correct directory:**

```bash
basename $(git rev-parse --show-toplevel)
```

Must be `ms-app`. If not, inform the user.

2. **Verify node_modules exists:**

```bash
ls node_modules/.package-lock.json 2>/dev/null && echo "OK" || echo "MISSING"
```

If missing, run:
```bash
yarn install
```

3. **Verify .env exists:**

```bash
ls .env 2>/dev/null && echo "OK" || echo "MISSING"
```

If missing, warn the user that they need to create the `.env` file with the required environment variables (Auth0, API base URL, Complif).

## Start

### Default option: Expo Go / Dev Client

```bash
yarn start
```

### If the user asks to clear cache:

```bash
npx expo start --clear
```

### If the user wants to run on a specific device/simulator:

- **iOS Simulator:** `yarn ios`
- **Android Emulator:** `yarn android`
- **Storybook:** `yarn storybook`

## Verification

Inform the user:
- The dev server is running
- They can scan the QR code with Expo Go or press `i` for iOS / `a` for Android
- If there are compilation errors, show them and suggest solutions

## Troubleshooting

If the user reports issues:

1. **Metro bundler won't start:** `npx expo start --clear`
2. **Native dependency errors:** `npx expo install --check` to verify compatibility
3. **Pod issues (iOS):** `cd ios && pod install && cd ..`
4. **Cache problems:** `yarn start --reset-cache`
