NewestProject/

android/

app/
build.gradle # Android build configuration

src/main/AndroidManifest.xml # Android app manifest

gradle.properties # Gradle properties
gradlew # Gradle wrapper (Linux/macOS)
gradlew.bat # Gradle wrapper (Windows)

ios/
NewestProject.xcodeproj/
project.pbxproj # Xcode project file
NewestProject/
AppDelegate.swift # iOS app entry point
Info.plist # iOS app configuration

node_modules/ # Installed dependencies (auto-generated)

src/ # Source code
components/ # UI components
screens/ # App screens
assets/ # Images, fonts, etc.

App.tsx # Main React Native component

index.js # Entry point that registers the app

package.json # Project configuration (dependencies, scripts)

README.md # Project documentation

- `src/assets/`
- `src/context/`
- `src/hooks/`
- `src/navigation/`
- `src/styles/`
- `src/components/` - Reusable UI components
- `src/screens/` - Screen components
- `src/services/` - API and configuration services
- `src/utils/` - Utility functions
- `src/constants/` - App constants

## Development Scripts

- `npm run dev:android` - Start development for Android
- `npm run lint` - Check code quality
- `npm run format` - Format code

## Environment Configuration

- Development: `.env.development`
- Production: `.env.production`
