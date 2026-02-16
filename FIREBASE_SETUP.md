# Firebase Setup Guide for Cinema App (Realtime Database)

Follow these strict steps to connect your Flutter app to Firebase using Realtime Database.

## Prerequisites
1. **Google Account**
2. **Node.js** installed (for Firebase CLI)
3. **Flutter SDK** installed

---

## Phase 1: Create Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com/).
2. Click **"Add project"**.
3. Name it `cinema-app` (or similar).
4. Disable Google Analytics.
5. Click **"Create project"**.

---

## Phase 2: Enable Services

### 1. Authentication
1. On the left sidebar, click **Build > Authentication**.
2. Click **"Get started"**.
3. Select **Email/Password** provider and **Enable** it. Click **Save**.
4. Click **"Add new provider"** > **Phone**. **Enable** it.
   - *Note:* Add your SHA-1 fingerprint (Phase 4) for Phone Auth to work.

### 2. Realtime Database (IMPORTANT)
1. Click **Build > Realtime Database**.
2. Click **"Create Database"**.
3. Choose a location (e.g., `us-central1`).
4. Select **Start in Test mode** (for easier development).
5. Click **Enable**.

### 3. Storage (Images)
1. Click **Build > Storage**.
2. Click **"Get started"**.
3. Choose **Start in Test mode**.
4. Click **Done**.

---

## Phase 3: Connect to Flutter App

We will use the **FlutterFire CLI**.

### 1. Install Tools
```bash
npm install -g firebase-tools
dart pub global activate flutterfire_cli
```

### 2. Login & Configure
```bash
firebase login
cd "d:\Projects\cinemas app"
flutterfire configure
```

1. Select your project.
2. Select **android**.
3. This creates `firebase_options.dart`.

---

## Phase 4: Android Specific Setup

### 1. Update Min SDK
Open `android/app/build.gradle` and set `minSdkVersion` to **21**.

### 2. SHA-1 Fingerprint (Required for Phone Auth)
1. Run:
   ```bash
   cd android
   ./gradlew signingReport
   ```
2. Copy the **SHA1** key.
3. Go to Firebase Console > **Project Settings**.
4. Add the SHA1 fingerprint to your Android app.

---

## Phase 5: Realtime Database Rules

Go to **Realtime Database > Rules**.

**Copy this rule:**
```json
{
  "rules": {
    ".read": true,
    ".write": true
  }
}
```
*Warning: This is for development only.*

---

## Phase 6: Run
```bash
flutter run
```
