# App Logo Usage Guide

The app logo has been successfully integrated into your R.N.P.S Cinemas application! 🎬

## Setup Complete ✅

### 1. App Icon (Launcher Icon)
- The logo is now set as your Android app icon
- It will appear on the home screen and app drawer
- Generated in multiple resolutions for different screen densities
- Uses adaptive icons for Android 8.0+

### 2. In-App Logo Widget
Three logo widgets are available for use in your app:

## Usage Examples

### Basic Logo
```dart
import 'package:rnps_cinemas/widgets/app_logo.dart';

// Simple logo with default size (120x120)
AppLogo()

// Custom size
AppLogo(size: 80)

// With app name text
AppLogo(
  size: 150,
  showAppName: true,
)
```

### Circular Logo (for Profile/Avatar)
```dart
// Default circular logo
CircularAppLogo()

// Custom radius and background
CircularAppLogo(
  radius: 50,
  backgroundColor: Colors.red.shade900,
)
```

### Animated Logo (for Splash Screen)
```dart
// Animated entrance effect
AnimatedAppLogo(
  size: 200,
  showAppName: true,
  duration: Duration(milliseconds: 1000),
)
```

## Common Use Cases

### 1. Splash Screen
Replace or add to your splash screen:
```dart
class SplashScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: Colors.black,
      body: Center(
        child: AnimatedAppLogo(
          size: 200,
          showAppName: true,
        ),
      ),
    );
  }
}
```

### 2. App Bar Logo
Add logo to your app bar:
```dart
AppBar(
  title: Row(
    mainAxisSize: MainAxisSize.min,
    children: [
      AppLogo(size: 40),
      SizedBox(width: 12),
      Text('R.N.P.S Cinemas'),
    ],
  ),
)
```

### 3. Login/Welcome Screen
```dart
Column(
  children: [
    AnimatedAppLogo(
      size: 180,
      showAppName: true,
    ),
    SizedBox(height: 40),
    // Your login form here
  ],
)
```

### 4. Drawer Header
```dart
DrawerHeader(
  decoration: BoxDecoration(
    color: Colors.black87,
  ),
  child: Column(
    mainAxisAlignment: MainAxisAlignment.center,
    children: [
      CircularAppLogo(radius: 50),
      SizedBox(height: 12),
      Text('R.N.P.S Cinemas'),
    ],
  ),
)
```

## Asset Location
- Original logo: `assets/images/app_logo.png`
- App icons: `android/app/src/main/res/mipmap-*/launcher_icon.png`

## Next Steps
1. Use `AppLogo` widgets throughout your app for consistent branding
2. The app icon will automatically appear when you run the app
3. Consider adding the logo to:
   - Splash screen
   - Login screen
   - About page
   - Navigation drawer
   - Admin panel header

## Testing
Run your app to see the new icon:
```bash
flutter run
```

The logo will appear as your app icon on the Android device/emulator! 🎉
