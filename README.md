# Easy Business

An offline-first Android business management app built with Kotlin, Jetpack Compose, Room, and DataStore. It is designed to be customizable for shops, service providers, freelancers, agencies, and other small businesses.

## Project structure

- `app/src/main/java/` — application source code
- `app/src/main/res/` — app resources, fonts, and launcher assets
- `app/src/test/` — unit and UI-related tests
- `app/src/androidTest/` — Android instrumented tests
- `gradle/` — Gradle version catalog and wrapper configuration

## Open the project

1. Install [Android Studio](https://developer.android.com/studio).
2. Open this project folder in Android Studio.
3. Allow Gradle to sync and install the required Android SDK components.
4. Build and run the `app` configuration on an emulator or Android device.

> This source archive contains the Gradle wrapper configuration but may not include the wrapper launcher/JAR. If Android Studio asks for a Gradle wrapper, use the Gradle version configured by the Android Gradle Plugin or regenerate the wrapper from a locally installed compatible Gradle version.

## Configuration and secrets

- Never commit `.env`, signing keystores, passwords, access tokens, or private keys.
- `.env.example` contains placeholders only; copy it to `.env` only if you intentionally configure a supported API integration.
- If Firebase is configured for your own build, keep any environment-specific configuration out of public commits unless you have reviewed its contents and access restrictions.
- Android client API keys are not made secret merely by putting them in `BuildConfig` or an APK. Restrict keys in the provider console and use a trusted backend for sensitive operations.

## Data and privacy

The app is designed for local, on-device business data. Before publishing, review the app's privacy text, backup behavior, exported PDF files, and Android backup settings to ensure they match the actual implementation.

## Before publishing

- Set a final, owned Android `applicationId` before the first public release. Changing it later creates a different app identity.
- Configure your own release signing key securely; do not upload the keystore to GitHub.
- Run unit tests and build a release APK/AAB in Android Studio.
- Review permissions, privacy disclosures, and third-party dependency licenses.

## License

No license has been added yet. Add a license before inviting others to reuse, modify, or redistribute this project.
