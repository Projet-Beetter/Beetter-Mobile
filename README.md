# Beetter Mobile

Cross-platform mobile application for beehive monitoring, built with Flutter. Available on Android and iOS.

## Features

- Dashboard with real-time sensor readings for all hives
- Per-hive detail view with historical charts
- Alert feed with push notifications for threshold breaches
- Background polling for alerts every 15 minutes (even when the app is closed)
- JWT authentication with secure local token storage
- Configurable server URL (connect to your own Beetter-Server instance)

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Flutter 3.19+ · Dart SDK 3.3+ |
| State management | Riverpod 2 |
| HTTP | Dio 5 (automatic Bearer token injection) |
| Charts | fl_chart |
| Navigation | go_router |
| Background tasks | workmanager |
| Notifications | flutter_local_notifications |
| Secure storage | flutter_secure_storage |

## Getting Started

**Prerequisites:** Flutter SDK ≥ 3.19, Android Studio or Xcode.

```bash
# Install dependencies
flutter pub get

# Run on a connected device or emulator
flutter run

# Build release APK (Android)
flutter build apk --release

# Build release IPA (iOS — macOS + Xcode required)
flutter build ios --release
```

On first launch, enter the URL of your Beetter-Server instance and your credentials. The JWT token is stored securely and used automatically for all API calls.

## Project Structure

```
lib/
  main.dart
  models/         # Beehive, Alert data classes
  providers/      # Riverpod providers (auth, beehives)
  screens/        # Dashboard, hive detail, alerts, login, settings
  services/       # API client, notifications, secure storage
  theme/          # App-wide theme
  widgets/        # Reusable components (BeehiveCard, LineChartCard, ...)
```

## License

[CC BY-NC 4.0](LICENSE) — Projet Beetter, ESIEE Paris
