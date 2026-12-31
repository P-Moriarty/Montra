# Montra

Montra is a cross-border fintech mobile app built with **Expo (React Native)**. It lets users manage multi-currency wallets, send money, swap currencies, pay bills (airtime, data, cable TV, electricity), save toward goals, and earn rewards — all behind a security layer that includes PIN, biometrics (FaceID / Fingerprint) and device verification.

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| Runtime | React Native 0.81 + React 19.1 (New Architecture enabled) |
| Framework | Expo SDK 54 |
| Navigation | expo-router (file-based routing) |
| Language | TypeScript (strict mode) |
| Styling | NativeWind v4 (Tailwind CSS for React Native) + gluestack-ui |
| State / Server state | TanStack React Query v5 |
| HTTP client | Axios (interceptor-driven, token + refresh auth) |
| Validation | Zod v4 (schemas + auth switchboard) |
| Animations | react-native-reanimated, react-native-worklets, @legendapp/motion |
| Secure storage | expo-secure-store (session tokens, PIN, biometric opt-in) |

## Key Dependencies

**Expo modules**
- `expo-router` — file-based navigation with typed routes
- `expo-secure-store` — keychain / Keystore-backed secrets
- `expo-local-authentication` — FaceID / fingerprint prompts
- `expo-notifications` — push notifications (with Expo Go fallback guard)
- `expo-image`, `expo-image-picker` — media handling
- `expo-blur`, `expo-linear-gradient` — UI effects
- `expo-haptics`, `expo-clipboard`, `expo-location`, `expo-web-browser`
- `expo-system-ui`, `expo-splash-screen`, `expo-status-bar`, `expo-constants`, `expo-device`, `expo-application`

**Core libraries**
- `@tanstack/react-query` — data fetching / cache / mutations
- `axios` — API client with request/response interceptors
- `zod` — input validation
- `nativewind` + `tailwindcss` — utility-first styling
- `@react-navigation/native` + `bottom-tabs` — underlying navigation primitives
- `react-native-svg`, `react-native-gesture-handler`, `react-native-screens`, `react-native-safe-area-context`
- `@react-native-community/datetimepicker`
- `@gluestack-ui/core` — component primitives

## Project Structure

```
app/                    File-based routes (expo-router)
  (auth)/               Login, signup, verification, password reset
  (tabs)/               Home, swap, card, account tabs
  account/              Profile, security (PIN / biometrics / 2FA), devices, notifications
  pay-bills/            Airtime, data, cable TV, electricity flows
  transfer/             Bank / internal transfers, deposits, requests
  request/              Money request authorization
  savings/              Savings goals
  rewards/              Rewards & referral redemption
  transaction/          Transaction history & details
components/             Reusable UI (AuthInput, CustomKeypad, BiometricGate, Toast, ...)
services/
  api/                  Axios client, endpoint registry, validation schemas
  modules/              Feature services (auth, wallet, transfer, vas, savings, ...)
  biometric.ts          Biometric availability / auth helpers
context/                Auth, Theme, Wallet providers
constants/              Colors, currencies, provider logos, Config (env-aware)
hooks/                  useApiQuery / useApiMutation wrappers, color scheme hooks
```

## Getting Started

```bash
# 1. Install dependencies
npm install

# 2. Configure environment
# Create a .env.development (or set the variable in your shell) with:
#   EXPO_PUBLIC_API_URL=https://your-api-host/api/v1

# 3. Start the dev server
npm start
```

Open the app with:
- Expo Go (limited sandbox)
- iOS Simulator (`npm run ios`)
- Android Emulator (`npm run android`)
- Web (`npm run web`)

> Some modules (e.g. `expo-notifications`, biometrics) require a development build / real device for full functionality.

## Scripts

| Script | Description |
| --- | --- |
| `npm start` | Start the Expo dev server |
| `npm run android` | Run on Android emulator/device |
| `npm run ios` | Run on iOS simulator/device |
| `npm run web` | Run in the browser |
| `npm run lint` | ESLint (expo-config flat config) |
| `npm run reset-project` | Reset to a blank Expo template |
| `npx tsc --noEmit` | TypeScript type check |

## Environment Variables

| Variable | Purpose |
| --- | --- |
| `EXPO_PUBLIC_API_URL` | Backend API base URL (e.g. `https://host/api/v1`) |

## Configuration Files

| File | Purpose |
| --- | --- |
| `app.json` | Expo app config, plugins, splash screen, package ids |
| `eas.json` | EAS Build profiles (development / preview / production) |
| `tailwind.config.js` | Tailwind theme + gluestack-ui color presets |
| `babel.config.js` | Babel presets + `@/` module alias + worklets plugin |
| `metro.config.js` | Metro + NativeWind CSS input |
| `tsconfig.json` | Strict TypeScript with `@/*` path alias |

## API Layer

- `services/api/client.ts` — Axios instance wired to `Config.api.baseUrl` with token/refresh interceptors.
- `services/api/endpoints.ts` — central registry of all endpoint paths (auth, wallet, transfers, VAS, savings, devices, rewards, referrals, notifications).
- `services/modules/*` — one service per domain, all calls funneled through the client.
- `hooks/api/use-api.ts` — `useApiQuery` / `useApiMutation` wrappers around TanStack Query.

## Security

- **Session tokens** stored in `expo-secure-store`; refresh-token flow via interceptors.
- **Transaction PIN** stored in the device keychain after set/change/use.
- **Biometrics**: `expo-local-authentication` powers login and transaction authorization; opt-in persisted alongside the session.
- **Device verification** flow for new logins (`services/api/auth-switchboard.ts`).

## Theming

- `context/ThemeContext.tsx` — app-wide light/dark mode with `constants/colors.ts` palette.
- Screens read colors via `useTheme()`; `useColorScheme()` drives the system preference.

---

## Frontend Developer — Role & Contributions

**Role:** Frontend Developer (React Native / Expo)

Responsible for building and maintaining the Montra mobile app end-to-end — from auth flows and biometric security to bill-payment UX and dark mode support. Work covers feature implementation, production bug fixing, API integration, and dev-experience improvements.

---

### Features Delivered

#### Dark Mode
- Built a full light/dark theming system (`ThemeContext`, `colors.ts` palette) and migrated ~47 screens from hardcoded hex values to `useTheme()` + `style` props.
- Added a dark-mode toggle in the Account tab with persistent preference.
- Fixed hardcoded background, icon, disabled, PIN-dot, and `placeholderTextColor` styles across set-pin, change-pin, and forgot-pin screens.

#### Push Notifications
- Added `expo-notifications` with a dynamic import guard that gracefully degrades on Expo Go for Android (where the module was removed in SDK 53).

#### Forgot PIN Flow
- Added a required password field to the forgot-pin screen (backend now requires `{ email, password }`).
- Fixed the API payload and wired button enablement to email + password validity.

#### Biometric Authentication (FaceID / Fingerprint)
- Installed and configured `expo-local-authentication`; registered as a plugin in `app.json` (grants Android `USE_BIOMETRIC` permission).
- Built `services/biometric.ts` — runtime availability checks, Android label resolution (`Fingerprint` not `TouchID`), and diagnostic logging.
- Built `components/biometric-gate.tsx` — a full-screen lock overlay shown on app launch that prompts biometrics before any content renders.
- Extended `AuthContext` with `isBiometricEnabled`, `setBiometricEnabled()`, and `loginWithBiometric()` while preserving the session token across `signOut()`.
- Added biometric login button to the login screen (shown only when biometric is available, enabled, and a stored session exists).
- Added a biometric toggle on the Security Hub screen (enables locally first, then fires the API as fire-and-forget to prevent the switch from reverting).
- Added biometric authorize buttons to all transaction confirmation screens (transfer, pay-bills, request) with dynamic labels (`Use {biometricLabel}`).

#### Transaction PIN Storage & Biometric-to-PIN Bridge
- After set-pin / change-pin / first keypad entry, the transaction PIN is persisted to the device keychain (`expo-secure-store`).
- On biometric confirmation the real PIN is read from storage and submitted to the backend — replacing the previous hardcoded `'0000'` placeholder.
- First PIN entry on a transaction keypad also updates `isPinSet` in `AuthContext` so the "Set Transaction PIN" option disables immediately.

#### Confirm & Pay Loading State
- The "Confirm & Pay" button on the pay-bills confirmation screen now shows a spinner and "Processing..." text while the transaction is in-flight.

---

### Problems Solved

| Problem | Fix |
| --- | --- |
| **Biometric toggle snapped back on every app restart** — the UI enabled locally then awaited the API, which could fail and reset the flag | Local-first persistence: `setBiometricEnabled(true)` writes to SecureStore and AuthContext before the API call; the API is fire-and-forget. |
| **Biometric login button never appeared** — after `signOut()`, the token was deleted so the gate check `!!token` always failed | `signOut()` now keeps the session token and biometric opt-in in SecureStore; the button shows only when a stored token is present. |
| **Biometric transaction handler read stale `pin` state** — React closures captured the variable at mount time; by the time the handler ran, `pin` was still `''` | Refactored `handleConfirm(submittedPin?)` and `handleDone(submittedPin?)` with `typeof` guard so the value can be passed explicitly by the keypad and biometric paths. |
| **Set-pin / Change-pin screens had hardcoded colors** — backgrounds, icon backgrounds, disabled states, PIN dots, and input placeholders ignored the theme | Replaced all hardcoded hex values with `useTheme()` tokens; added `placeholderTextColor={colors.textTertiary}` to all inputs. |
| **Transaction biometric auth sent `'0000'` instead of the real PIN** — the backend rejected the placeholder | PIN is now stored in SecureStore at set/change/first-use time; biometric handlers read it back and submit the actual value. |
| **Data-purchase API returned `400`: network must be `mtn/glo/airtel/9mobile`** — data provider ids (`mtn-data`, `glo-data`, etc.) were sent verbatim as the `network` field | Stripped the `-data` suffix before submitting to the backend (`providerId.replace('-data', '')`). |
| **"Set Transaction PIN" stayed enabled after a PIN already existed** — `isPinSet` was only updated via a full page refresh after login | `updatePinStatus(true)` is called immediately in set-pin, change-pin, and first-time keypad entry so the UI reflects the change without a refresh. |
| **Push notifications crashed on Expo Go Android** — `expo-notifications` removed from Expo Go SDK 53 | Wrapped the registration call behind `Constants.executionEnvironment === "storeClient"` with a dynamic import and try/catch fallback. |
| **Confirm & Pay button gave no feedback during processing** — in the biometric path the modal closed and the button sat idle | Button now shows `ActivityIndicator` + "Processing..." text and is disabled while `isProcessing` is true. |

---

### Results Achieved

- **Full dark mode support** across every screen — light and dark palettes follow system preference with a manual override toggle.
- **Biometric login + transaction auth** — users can unlock the app and authorize transfers/payments with FaceID or fingerprint instead of typing their PIN.
- **Secure PIN handling** — transaction PIN is stored in the device keychain (hardware-backed encryption) and only unlocked behind biometric or the user's own PIN entry.
- **Faster, safer payment flow** — biometric auth replaces the full PIN entry step; the button reflects real-time processing state.
- **Consistent visual language** — no hardcoded colors remain across themed screens; all UI components pull from the same palette.
- **Clean TypeScript** — zero compilation errors (`npx tsc --noEmit` passes) with strict mode enabled.
- **Backward-compatible API integration** — all new features (biometrics, PIN storage) work gracefully against the existing backend; failures are surfaced inline and never block the user from falling back to manual PIN entry.
