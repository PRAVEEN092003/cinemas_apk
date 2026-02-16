# Cinema App

A premium Flutter Android application for a single cinema, featuring a dark cinematic UI, role-based access (Admin/User), and QR code ticket generation.

## Features

- **Movies**: Browse Now Running and Upcoming movies.
- **Booking**: Select screens, seats, and generate tickets.
- **Admin Panel**: Manage movies, shows, and bookings.
- **Authentication**: First registered user becomes Admin.
- **Design**: Premium dark theme with Red/Purple accents.

## Architecture & Folder Structure

The app follows a Clean Architecture approach with separation of concerns:

- **lib/core/**: Constants, Themes, Utilities.
- **lib/models/**: Data models (Movie, ShowTime, Booking, User).
- **lib/providers/**: State management (Auth, Booking).
- **lib/screens/**: UI Screens divided by feature (Auth, User, Admin).
- **lib/services/**: Firebase interactions (Auth, DB, Storage).
- **lib/widgets/**: Reusable UI components.

## Setup & Run Instructions

### Prerequisites
- Flutter SDK installed
- Android Emulator or Device
- Firebase Acccount

### Steps

1. **Firebase Setup**:
   - Create a project in Firebase Console.
   - Enable **Authentication** (Email/Password).
   - Enable **Firestore Database**.
   - Enable **Storage**.
   - Install Firebase CLI and run:
     ```bash
     flutterfire configure
     ```
     (Select 'android' platform).

2. **Dependencies**:
   - Run `flutter pub get` to install packages.

3. **Android Config**:
   - Ensure `minSdkVersion` is at least 19 or 21 in `android/app/build.gradle`.

4. **Run**:
   - `flutter run`

## Admin Logic

- The **first user** to sign up is automatically assigned the **ADMIN** role.
- Subsequent users are **USER**.
- Admin can access the Dashboard to manage data.
