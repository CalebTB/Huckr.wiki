# Getting Started

This guide will help you set up Ultimate Hub for local development.

## Prerequisites

### Required Software
- **Flutter SDK**: 3.0 or higher ([Installation Guide](https://docs.flutter.dev/get-started/install))
- **Dart SDK**: Comes bundled with Flutter
- **Git**: For version control
- **IDE**: VS Code or Android Studio recommended

### Platform-Specific Requirements

#### iOS Development (macOS only)
- Xcode 14 or higher
- CocoaPods (`sudo gem install cocoapods`)
- iOS Simulator or physical iOS device

#### Android Development
- Android Studio
- Android SDK (API level 21+)
- Android Emulator or physical Android device

### Accounts & Services
- **Supabase Account**: For backend services (free tier available)
- **GitHub Account**: For contributing

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/CalebTB/Huckr.git
cd Huckr
```

### 2. Navigate to Flutter Project

```bash
cd ultimate_hub
```

### 3. Install Dependencies

```bash
flutter pub get
```

### 4. Run Code Generation

Ultimate Hub uses code generation for models, state management, and serialization:

```bash
dart run build_runner build --delete-conflicting-outputs
```

You'll need to run this command whenever you modify files with:
- `@freezed` annotations
- `@JsonSerializable()` annotations
- Riverpod providers with code generation
- Hive type adapters

### 5. iOS Setup (macOS only)

```bash
cd ios
pod install
cd ..
```

### 6. Configure Supabase (Optional for Phase 1)

Phase 1 works entirely offline, but for Phase 2+ features:

1. Create a Supabase project at [supabase.com](https://supabase.com)
2. Copy your project URL and anon key
3. Create `lib/core/config/supabase_config.dart`:

```dart
class SupabaseConfig {
  static const String supabaseUrl = 'YOUR_SUPABASE_URL';
  static const String supabaseAnonKey = 'YOUR_SUPABASE_ANON_KEY';
}
```

Note: Add this file to `.gitignore` to avoid committing credentials.

## Running the App

### Start the App

```bash
flutter run
```

This will:
1. Detect available devices (simulators/emulators/physical devices)
2. Prompt you to select a device if multiple are available
3. Build and launch the app

### Select a Specific Device

```bash
# List available devices
flutter devices

# Run on a specific device
flutter run -d <device-id>

# Examples:
flutter run -d chrome          # Web (for development only)
flutter run -d iPhone          # iOS Simulator
flutter run -d emulator-5554   # Android Emulator
```

### Hot Reload

While the app is running:
- Press `r` to hot reload (fast, preserves state)
- Press `R` to hot restart (slower, resets state)
- Press `q` to quit

## Running Tests

### All Tests

```bash
flutter test
```

### Specific Test File

```bash
flutter test test/features/live_game/domain/entities/game_test.dart
```

### With Coverage

```bash
flutter test --coverage
```

## Code Quality Checks

### Analyze Code

```bash
flutter analyze
```

Fix all issues before committing.

### Format Code

```bash
dart format lib/ test/
```

## Development Workflow

### Daily Workflow

1. Pull latest changes: `git pull origin main`
2. Create feature branch: `git checkout -b feat/123-your-feature`
3. Make changes
4. Run code generation if needed: `dart run build_runner build --delete-conflicting-outputs`
5. Test your changes: `flutter test`
6. Analyze code: `flutter analyze`
7. Commit with conventional commits: `git commit -m "feat(scope): description (#123)"`

### Before Every Commit

Run these quality gates:

```bash
# 1. Code generation (if you modified generated files)
dart run build_runner build --delete-conflicting-outputs

# 2. Tests must pass
flutter test

# 3. No lint errors
flutter analyze

# 4. Code is formatted
dart format lib/ test/
```

## Common Issues

### "Waiting for another flutter command to release the startup lock"

```bash
rm -rf $FLUTTER_ROOT/bin/cache/lockfile
```

### CocoaPods Issues (iOS)

```bash
cd ios
pod deintegrate
pod install
cd ..
```

### Build Runner Conflicts

```bash
# Clean and rebuild generated files
dart run build_runner clean
dart run build_runner build --delete-conflicting-outputs
```

### Gradle Issues (Android)

```bash
cd android
./gradlew clean
cd ..
flutter clean
flutter pub get
```

## Next Steps

- Read the [Architecture](Architecture) guide to understand the codebase
- Check the [Development Guide](Development-Guide) for conventions
- Explore the [Features](Features) to see what's implemented
- Review [Contributing](Contributing) guidelines before submitting PRs

## Getting Help

- Check existing [GitHub Issues](https://github.com/CalebTB/Huckr/issues)
- Review documentation in the `/docs` directory
- Ask questions in [Discussions](https://github.com/CalebTB/Huckr/discussions)
