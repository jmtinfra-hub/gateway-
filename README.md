# GATEWAY Android Starter

Premium Blue & White Android messaging app starter built with Kotlin and Jetpack Compose.

## Included
- Welcome/sign-in UI with Email and Mobile OTP modes (demo UI only)
- Main navigation: Chats, Groups, Channels, Profile
- Premium blue-and-white visual foundation
- Sample conversation list

## Build the APK
**Android Studio:** open this folder, let Gradle sync, then choose Build > Build Bundle(s) / APK(s) > Build APK(s).
**Command line (JDK 17):** `./gradlew assembleDebug`
**GitHub Actions:** push the project to GitHub; the "Build APK" workflow builds it and attaches `app-debug.apk` as a downloadable artifact on the run page.

The APK is written to `app/build/outputs/apk/debug/app-debug.apk`. A debug APK is signed with a debug key and installs directly on a phone (allow "install unknown apps"). Play Store releases need a signed release build or AAB with your own keystore.

## Important: not production-ready yet
The current Continue button enters a local preview. It does **not** authenticate users or send messages.
Before public release, implement and test:
- Firebase Authentication (Email/Password and Phone OTP)
- Firestore or another backend for conversations, memberships and channel data
- Cloud Storage for media, upload limits and malware/content checks
- FCM push notifications
- Real-time messaging, delivery/read states, blocking and reporting
- Proper end-to-end encryption with a reviewed protocol and secure key management
- Voice/video calling infrastructure
- Account deletion, privacy policy, terms, moderation and abuse-reporting flows
- Play Console testing, signing, Data safety disclosures and policy review

## Firebase setup
Create a Firebase project, register Android package `com.gateway.app`, download `google-services.json` into `app/`, then add the Firebase Gradle plugin and SDK dependencies. Do not commit private service credentials or signing keys.

## App identity
- Name: GATEWAY
- Tagline: CONNECT WITHOUT BOUNDARIES
- Platform: Android
- Theme: Blue & White
