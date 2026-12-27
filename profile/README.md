<p align="center">
  <img src="https://raw.githubusercontent.com/appy-to/.github/main/profile/assets/appy-banner.svg" alt="Appy — From the first click to the right app experience" width="100%" />
</p>

<p align="center">
  <a href="https://appy.to">Website</a> ·
  <a href="https://appy.to/docs">Documentation</a> ·
  <a href="mailto:support@appy.to">Contact</a>
</p>

Appy connects campaign links to the right app experience, and helps teams measure the installs, in-app events and revenue that follow. Build with smart links, dynamic QR codes and mobile SDKs.

### Appy SDK 1.1.0

The native SDKs add advertising consent controls and improve first-launch measurement. See the [iOS release notes](https://github.com/appy-to/appy-ios-sdk/releases/tag/1.1.0) and [Android release notes](https://github.com/appy-to/appy-android-sdk/releases/tag/1.1.0).

### Choose your SDK

| Platform | Repository | Start here | Availability |
| --- | --- | --- | --- |
| iOS · Swift | [appy-ios-sdk](https://github.com/appy-to/appy-ios-sdk) | [Quickstart](https://github.com/appy-to/appy-ios-sdk/blob/main/QUICKSTART.md) | 1.1.0 · Swift Package Manager |
| Android · Kotlin / Java | [appy-android-sdk](https://github.com/appy-to/appy-android-sdk) | [Quickstart](https://github.com/appy-to/appy-android-sdk/blob/main/QUICKSTART.md) | 1.1.0 · [Download AAR](https://github.com/appy-to/appy-android-sdk/releases/tag/1.1.0) · Maven Central syncing |
| Flutter · Dart | [appy-flutter](https://github.com/appy-to/appy-flutter) | [Quickstart](https://github.com/appy-to/appy-flutter/blob/main/QUICKSTART.md) | [pub.dev](https://pub.dev/packages/appy_sdk) |
| React Native · Expo | [react-native-appy](https://github.com/appy-to/react-native-appy) | [Quickstart](https://github.com/appy-to/react-native-appy/blob/main/QUICKSTART.md) | [npm](https://www.npmjs.com/package/react-native-appy) |

### Install

**iOS / Swift Package Manager:** in Xcode, choose **File → Add Package Dependencies…**, enter `https://github.com/appy-to/appy-ios-sdk.git` and select **Up to Next Major Version** from `1.1.0`.

**Android / Gradle:** while Maven Central syncs, download the [1.1.0 AAR and SHA256SUMS](https://github.com/appy-to/appy-android-sdk/releases/tag/1.1.0), verify the checksum and copy the AAR into `app/libs`. Include `google()` in your repositories and add both dependencies to your app module.

```kotlin
implementation(files("libs/appy-sdk-1.1.0.aar"))
implementation("com.android.installreferrer:installreferrer:2.2")
```

**Flutter:**

```sh
flutter pub add appy_sdk
```

**React Native / Expo:**

```sh
npx expo install react-native-appy
```

The Flutter and React Native packages resolve the public native SDKs automatically. React Native apps require Expo modules and a development build. Follow your platform's quickstart to configure app links and initialize the SDK.

### Get started

1. Open **Apps & SDK** in the Appy dashboard and register your own app.
2. Copy its **Publishable key** and **Link domain** from **SDK setup**.
3. Follow your SDK's quickstart above, then test a link on your device.

Your app keeps its own name and identifiers; Appy is the library you add to it. [Understand the example values](https://github.com/appy-to/appy-ios-sdk/blob/main/SETUP.md).

### What you can build

- Open the right screen from campaigns, QR codes, email and social links.
- Recover link context after installation where a supported match is available.
- Connect installs, in-app events and revenue to acquisition campaigns.
- Integrate backend workflows through the [REST API](https://api.appy.to/docs) or [use the link API without an SDK](https://appy.to/docs/sdk/http).

### Support and availability

SDK source is MIT-licensed. Hosted SDK features require an Appy Enterprise plan. Follow the quickstart for your platform.

For integration questions, read the selected SDK guide, open an issue in its repository, or email [support@appy.to](mailto:support@appy.to).
