# Two Screen Flutter App

A simple Flutter application demonstrating navigation between two screens. This app shows basic Flutter concepts including widgets, navigation, and state management.

## 📱 App Overview

This application consists of two screens:
- **Home Screen**: Displays trainee's name and student ID
- **Profile Screen**: Displays a short bio with a back button to return to home

## 🚀 Features

- Clean and modern UI design
- Smooth navigation between screens
- Responsive layout
- Custom styling with Material Design 3

## 📸 Screenshots

### Home Screen
<div align="center">
  <img src="assets/images/Screenshot_20260226_191443.png" alt="Home Screen" width="300"/>
  <p><em>Home Screen displaying trainee name and student ID</em></p>
</div>

### Profile Screen
<div align="center">
  <img src="assets/images/Screenshot_20260226_192153.png" alt="Profile Screen" width="300"/>
  <p><em>Profile Screen with bio and back button</em></p>
</div>

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/two_screen_app.git
   ```

2. **Navigate to project directory**
   ```bash
   cd two_screen_app
   ```

3. **Install dependencies**
   ```bash
   flutter pub get
   ```

4. **Run the app**
   ```bash
   flutter run
   ```

## 📂 Project Structure

```
lib/
├── main.dart           # Main application file with both screens
assets/
├── images/
│   ├── home_screen.png    # Home screen screenshot
│   └── profile_screen.png # Profile screen screenshot
pubspec.yaml           # Project dependencies and assets
README.md              # Project documentation
```

## 🎯 How It Works

### Navigation Flow
1. App starts with **Home Screen**
2. User taps "View Profile" button
3. App navigates to **Profile Screen** using `Navigator.push()`
4. User taps "Back to Home" button
5. App returns to **Home Screen** using `Navigator.pop()`

### Code Structure

```dart
// Navigation from Home to Profile
ElevatedButton(
  onPressed: () {
    Navigator.push(
      context,
      MaterialPageRoute(builder: (context) => const ProfileScreen()),
    );
  },
  child: const Text('Go to Profile'),
)

// Navigation back from Profile to Home
ElevatedButton(
  onPressed: () {
    Navigator.pop(context);
  },
  child: const Text('Back'),
)
```

## 📦 Dependencies

- [flutter](https://flutter.dev/): SDK
- [cupertino_icons](https://pub.dev/packages/cupertino_icons): iOS style icons

## 🎨 Customization

You can easily customize the app by modifying:

1. **Trainee Information**: Update name and ID in HomeScreen
   ```dart
   Text('Your Name')  // Change to your name
   Text('ID: Your ID') // Change to your ID
   ```

2. **Bio Content**: Update the bio text in ProfileScreen
   ```dart
   Text('Your custom bio here')
   ```

3. **Colors**: Change the theme color in MaterialApp
   ```dart
   theme: ThemeData(primarySwatch: Colors.blue) // Change color
   ```

## 📱 Platform Support

- ✅ Android
- ✅ iOS



<div align="center">
  Made with ❤️ using Flutter
</div>