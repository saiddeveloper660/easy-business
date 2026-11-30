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

<h2 align="center">📱 SADI QR — LATEST SCREENSHOTS</h2>
<p align="center">Discover more features and settings of Sadi QR.</p>

<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/59aa6e02-1588-4051-b6e2-023d16a577a1" width="140" alt="Sadi QR Screenshot 10">
      <br><b>10. App Preview</b>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/43320e93-5a16-4032-a68f-f0d83aaf8379" width="140" alt="Sadi QR Screenshot 11">
      <br><b>11. App Preview</b>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/f1fd1b6e-02b8-4db1-a5f4-36d258e7b6f9" width="140" alt="Sadi QR Screenshot 12">
      <br><b>12. App Preview</b>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/f5e45dc5-95f2-48ad-92ae-994472bed47d" width="140" alt="Sadi QR Screenshot 13">
      <br><b>13. App Preview</b>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/e3b18103-a9c0-498b-86a3-2c0fc396642e" width="140" alt="Sadi QR Screenshot 14">
      <br><b>14. App Preview</b>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/f494b4d9-bdfc-455f-a479-c777ccd5828a" width="140" alt="Sadi QR Screenshot 15">
      <br><b>15. App Preview</b>
    </td>
  </tr>
  <tr>
    <td align="center" colspan="3">
      <img src="https://github.com/user-attachments/assets/7a7de0da-4041-432e-aa62-f6ca157ebaaf" width="140" alt="Sadi QR Screenshot 16">
      <br><b>16. App Preview</b>
    </td>
  </tr>
</table>

<p align="center">
  <b>✨ SADI QR — Smart Scanning Experience ✨</b>
</p>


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
