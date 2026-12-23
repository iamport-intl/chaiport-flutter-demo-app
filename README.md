# chai_flutter_demo_app

This is a Demo App consumes Flutter Package

## Setup: demo keys

The app reads its PortOne values at build time from a local file that is never committed.

1. Copy the example: `cp dart_defines.example.json dart_defines.json` (`dart_defines.json` is gitignored).
2. Fill in the values for a **test** merchant on the PortOne dev environment:
   - `PORTONE_CLIENT_KEY`: the merchant's client key.
   - `PORTONE_JWT_TOKEN`: a short-lived JWT signed with the merchant's secret key, without the `Bearer ` prefix. Create it on your server or with a local script; the secret key never goes into this app.
   - `PORTONE_SIGNATURE_HASH`: the signature hash for the demo order in `lib/home.dart`, also created with the secret key outside the app.
3. Run with the file: `flutter run --dart-define-from-file=dart_defines.json` (Flutter 3.7 or later). On older Flutter, pass each value with `--dart-define=PORTONE_CLIENT_KEY=...`.

The app sets up the SDK with `ChaiPortImpl(context, "sandbox")` and the `"dev"` env value, but the checkout request in `lib/home.dart` sends `environment: "live"`. Check that value matches the keys you use before you run a payment.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://flutter.dev/docs/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://flutter.dev/docs/cookbook)

For help getting started with Flutter, view our
[online documentation](https://flutter.dev/docs), which offers tutorials,
samples, guidance on mobile development, and a full API reference.
