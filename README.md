# Campingnard — Mobile application

**The connected camper's app**, now on mobile: weather, travel checklist, field tools (compass,
spirit level, altimeter) and battery tracking, right in your pocket.

An [Expo](https://expo.dev) / React Native app that consumes the JSON API of the
[Campingnard web application](../campingnard-app) (Symfony). The same account works on both the
web and mobile apps.

<p align="center">
  <img src="docs/screenshot-meteo.jpg" alt="Weather screen" width="220">
  <img src="docs/screenshot-checklist.jpg" alt="Checklist screen" width="220">
  <img src="docs/screenshot-spiritlevel.jpg" alt="Spirit level screen" width="220">
</p>
<p align="center">
  <img src="docs/screenshot-login.jpg" alt="Login screen" width="220">
  <img src="docs/screenshot-settings.jpg" alt="Settings screen" width="220">
</p>

## Features

The entire app requires users to log in (same account as the website).

- **Gear (checklist)**: full feature parity with the website (create items, generate them from
  presets, set a status on each item, apply bulk actions, reorder, filter and edit).
- **Tools**:
  - **Weather**: pressure + 3-hour trend and 3-day forecast ([Open-Meteo](https://open-meteo.dev),
    requires an internet connection).
  - **Sun & Moon**: sunrise/sunset, solar noon, golden hour and moon phase, calculated on the
    device (works offline).
  - **Altimeter**: GPS altitude.
  - **Compass**: magnetic heading (magnetometer sensor).
  - **Spirit level**: two-axis level (accelerometer + haptic feedback).
- **Maintenance**: battery charging reminder (on/off + frequency in days).
- **Settings**: language (FR/EN, with automatic detection of the device language).

## Tech stack

- **Expo** SDK 56 + **Expo Router** (file-based routing)
- **React Native** 0.85, **React** 19
- **UI**: react-native-paper (4-tab `BottomNavigation`)
- **Auth**: JWT (LexikJWTAuthenticationBundle on the backend), stored with `expo-secure-store`,
  automatically refreshed on 401 (`src/auth/auth-context.tsx`)
- **Sensors**: `expo-sensors` (accelerometer, magnetometer), `expo-location`, `expo-haptics`
- **i18n**: i18next / react-i18next (FR/EN)
- **Backend**: Symfony API from the [web project](../campingnard-app) (`src/Http/Api/Controller/`)

## Getting Started

1. Install the dependencies:

   ```bash
   npm install
   ```

2. Start the app:

   ```bash
   npx expo start
   ```

   Then choose a target in the command output: development build, Android emulator, iOS
   simulator, [Expo Go](https://expo.dev/go), or web browser (`npx expo start --web`).

3. Configure the backend API URL if needed: see `src/constants/config.ts`
   (`EXPO_PUBLIC_API_URL` variable).
   ⚠️ The backend runs behind FrankenPHP/Caddy. React Native doesn't trust the local HTTPS
   certificate, so use HTTP instead (`http://localhost`, Android emulator `http://10.0.2.2`,
   physical device `http://<LAN-IP>`).

## Architecture

```
src/
  app/                 # Expo Router routes (login, register, forgot-password, index)
  auth/                # AuthProvider / useAuth — JWT session
  api/                 # API client (login, register, forgotPassword, refresh, apiFetch)
  components/          # main-tabs.tsx (4-tab BottomNavigation)
  features/            # Screens for each tab: checklist, tools, maintenance, settings
  i18n/                # FR/EN translations
  constants/           # Config (API_BASE_URL, …)
```

All code identifiers (folders, route/tab keys, i18n keys) are in English; only the translation
values shown to users are in French.

## Scripts

| Script            | What it does           |
| ----------------- | ---------------------- |
| `npm run start`   | `expo start`           |
| `npm run android` | `expo start --android` |
| `npm run ios`     | `expo start --ios`     |
| `npm run web`     | `expo start --web`     |
| `npm run lint`    | `expo lint`            |

## Learn more

- [Expo documentation](https://docs.expo.dev/)
- [Expo Router](https://docs.expo.dev/router/introduction)
