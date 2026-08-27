# Privacy Policy for iPodcast

Last updated: August 27, 2026

## Introduction

iPodcast ("we", "our", or "the app") is a podcast listening application that allows users to discover, subscribe to, stream, and download podcast episodes. We respect your privacy and are committed to protecting your personal information. This Privacy Policy explains what information we collect, how we use it, and the choices you have.

## Information We Collect

### 1. Information You Provide

- **Podcast subscription data**: When you subscribe to a podcast, the podcast feed URL and related metadata (title, description, cover image URL) are stored locally on your device.
- **User preferences**: Settings such as continuous playback preference, playback speed, and auto-cache limit are stored locally on your device using Android SharedPreferences.

### 2. Information Collected Automatically

- **Playback progress**: The app records your playback position, duration, and completion status for each episode you listen to. This data is stored locally in the app's database on your device.
- **Download records**: Information about downloaded episodes (file paths, download status, progress) is stored locally on your device.
- **App usage data via Firebase Analytics**: The app includes Firebase Analytics, which may automatically collect anonymous usage data such as app sessions, crash reports, and general engagement metrics. This data is aggregated and does not personally identify you.

### 3. Information We Do NOT Collect

- We do **not** collect or store personally identifiable information such as your name, email address, phone number, or physical location.
- We do **not** collect device identifiers such as IMEI, serial number, MAC address, or advertising ID.
- We do **not** collect contacts, photos, or media files from your device.
- We do **not** use any advertising SDKs.

## How We Use Your Information

- **To provide core functionality**: Stream and play podcast episodes, manage subscriptions, track playback progress, and download episodes for offline listening.
- **To improve app stability**: Firebase Analytics helps us understand app performance, identify crashes, and improve user experience.
- **To personalize your experience**: Save your playback preferences and settings locally on your device.

## How Your Information Is Stored

- **Local storage**: All podcast subscriptions, playback progress, download records, and user preferences are stored locally on your device using Android's Room database and SharedPreferences. This data remains on your device and is not transmitted to our servers.
- **Downloaded content**: Downloaded podcast audio files and images are stored in the app's external files directory (`Android/data/com.btconfig.podcastapp/files/`). These files are automatically removed when you uninstall the app.
- **Firebase Analytics**: Anonymous usage data is transmitted to Google Firebase servers as described in [Google's Privacy Policy](https://policies.google.com/privacy).

## Permissions Used by the App

| Permission | Purpose |
|---|---|
| INTERNET | Stream and download podcast episodes; fetch RSS feeds |
| ACCESS_NETWORK_STATE | Check network connectivity before streaming or downloading |
| BLUETOOTH / BLUETOOTH_CONNECT | Support Bluetooth audio playback |
| FOREGROUND_SERVICE / FOREGROUND_SERVICE_MEDIA_PLAYBACK | Keep music playing in the background |
| WAKE_LOCK | Prevent device sleep during playback |
| POST_NOTIFICATIONS | Show media playback notifications (Android 13+) |

## Third-Party Services

### Firebase Analytics

The app uses Firebase Analytics to collect anonymous, aggregated usage statistics and crash reports. Firebase may collect:
- App session duration and frequency
- Device model, OS version, and language
- Crash and performance data

Firebase does not receive your podcast subscriptions, playback history, or any personally identifiable information from our app. You can review Firebase's privacy practices at [Google Firebase Privacy](https://firebase.google.com/support/privacy).

### Podcast RSS Feeds

When you subscribe to or stream a podcast, the app connects directly to the podcast's RSS feed server. These servers may log your IP address and requests according to their own privacy policies. We do not control these third-party servers.

## Data Sharing

We do **not** sell, rent, or share your data with any third parties. The only data transmitted outside your device is anonymous Firebase Analytics data, which is handled by Google under their privacy policy.

## Data Security

All local data is stored using Android's built-in storage mechanisms (Room database, SharedPreferences, app-private external storage). No sensitive user data is transmitted over the network without encryption.

## Your Rights and Choices

- **Access and manage your data**: All your data (subscriptions, playback progress, downloads, settings) is stored locally on your device. You can view and manage this data within the app.
- **Delete your data**: Uninstalling the app will remove all local data including downloads, playback history, and preferences. You can also manually delete downloaded episodes within the app.
- **Opt out of Firebase Analytics**: You can limit Firebase data collection by disabling "Usage data access" in your Android Settings > Google > Ads > Opt out of Ads Personalization. Note that our app does not use Firebase for advertising purposes.

## Children's Privacy

The app is not directed at children under 13 years of age. We do not knowingly collect personal information from children. If you believe we have collected information from a child, please contact us so we can take appropriate action.

## Changes to This Privacy Policy

We may update this Privacy Policy from time to time. Any changes will be posted within the app or on this page with an updated revision date. We encourage you to review this page periodically.

## Contact Us

If you have any questions, concerns, or suggestions about this Privacy Policy, please contact us at: **btconfig@gmail.com**

---

By using iPodcast, you agree to the terms of this Privacy Policy.
