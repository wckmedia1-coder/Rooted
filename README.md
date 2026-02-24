# 🌱 Rooted — Habit Accountability App

> Grow a virtual plant through daily consistency. Miss too many days and it dies.

---

## Overview

**Rooted** is a React Native (Expo) mobile app for iOS and Android that uses emotional plant attachment to drive daily habit formation.

**Core Loop:**
- User selects one habit
- Daily check-in → plant grows
- Miss 1 day → plant wilts
- Miss 3 consecutive days → plant dies and resets
- Streak counter visible at all times

---

## Tech Stack

| Layer | Tech |
|---|---|
| Framework | React Native + Expo (SDK 52) |
| Language | TypeScript |
| Navigation | React Navigation v7 |
| Storage | AsyncStorage |
| Notifications | expo-notifications |
| Animations | React Native Animated API |
| Graphics | react-native-svg (custom SVG plants) |
| Build | EAS Build |

---

## Project Structure

```
rooted/
├── src/
│   ├── screens/
│   │   ├── OnboardingScreen.tsx    # 4-step onboarding wizard
│   │   ├── HomeScreen.tsx          # Main plant + check-in screen
│   │   ├── StatsScreen.tsx         # Streak stats + heatmap + milestones
│   │   └── SettingsScreen.tsx      # Habit edit, notifications, premium
│   ├── components/
│   │   ├── PlantDisplay.tsx        # SVG plant with animations
│   │   ├── CheckInButton.tsx       # Animated check-in CTA
│   │   ├── ProgressBar.tsx         # Animated growth progress bar
│   │   └── StatCard.tsx            # Metric card component
│   ├── context/
│   │   └── AppContext.tsx          # Global state via useReducer
│   ├── navigation/
│   │   └── AppNavigator.tsx        # Stack + Tab navigation
│   ├── utils/
│   │   ├── plant.ts                # Plant growth logic
│   │   ├── storage.ts              # AsyncStorage helpers
│   │   └── notifications.ts        # Push notification helpers
│   ├── constants/
│   │   └── index.ts                # Colors, typography, plant config
│   └── types/
│       └── index.ts                # TypeScript types
├── App.tsx                         # Entry point
├── app.json                        # Expo config
├── eas.json                        # EAS Build config
└── babel.config.js
```

---

## Plant Growth System

| Stage | Points Required | Visual |
|---|---|---|
| Seed | 0 | 🌰 Tiny seed cracking open |
| Sprout | 3 | 🌱 Two leaves emerging |
| Sapling | 9 | 🪴 Branching plant |
| Flowering Plant | 18 | 🌸 Full plant with bloom |
| Mature Tree | 30 | 🌳 Full tree with canopy |

### Health States
- **Healthy** — gentle floating animation
- **Wilting** (1 miss) — slight SVG droop + opacity pulse
- **Major Wilt** (2 misses) — heavy droop + warning color
- **Dead** (3 misses) — bare branches, gray tones, shake animation → full reset

---

## Monetization

**Freemium — $4.99/month Premium:**
- Free: 1 habit, 1 plant type, basic growth stages
- Premium: Multiple habits, rare plant species, custom pots, seasonal themes, advanced animations, monthly plant revive

**IAP Integration:**
- Product ID: `com.yourcompany.rooted.premium.monthly`
- Integrate with `expo-iap` or `react-native-purchases` (RevenueCat)

---

## Setup & Running

```bash
# Install dependencies
npm install

# Start Expo dev server
npx expo start

# Run on iOS simulator
npx expo run:ios

# Run on Android emulator
npx expo run:android
```

## Building for Production

```bash
# Install EAS CLI
npm install -g eas-cli

# Login to Expo
eas login

# Configure project
eas build:configure

# Build for production
eas build --platform ios --profile production
eas build --platform android --profile production

# Submit to stores
eas submit --platform ios
eas submit --platform android
```

---

## Firebase Integration (Recommended)

The app uses AsyncStorage for MVP. For production, add Firebase:

```bash
npm install @react-native-firebase/app @react-native-firebase/auth @react-native-firebase/firestore
```

Replace `storage.ts` with Firestore reads/writes for:
- Cross-device sync
- User authentication
- Analytics (DAU, 7-day retention)

---

## Push Notifications

Managed via `expo-notifications`. The app:
1. Requests permission during onboarding
2. Schedules a daily trigger at user-specified time
3. Rotates through `NOTIFICATION_MESSAGES` (gentle or strict tone)
4. Cancels/reschedules when settings change

For production, use **Expo Push Service** or **FCM/APNs** directly.

---

## Key Metrics to Track

| Metric | Goal |
|---|---|
| Daily Active Users | Primary |
| 7-day streak retention | Secondary |
| Premium conversion rate | Monetization |
| Average session length | Engagement |

---

## Future Expansion (Architecture-Ready)

- `Friends` tab — social leaderboard
- `Penalty pool` — stake money on habits (Stripe integration)
- `Real-world rewards` — partner with plant shops
- `Widget` — iOS/Android home screen widget
- `Multiple habits` — already unlocked behind premium flag

---

## Design System

| Token | Value |
|---|---|
| Primary Green | `#22C55E` |
| Background | `#E8F5E9 → #FFFFFF` gradient |
| Typography | System font, bold headings |
| Border Radius | 12–24px, fully rounded |
| Shadows | Soft, low-opacity |
| Animations | Floating (healthy), droop (wilt), shake (death) |
