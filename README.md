# SearchRunningRoute

SearchRunningRoute is a native Android application project written in Kotlin.

## Overview

This repository currently contains a minimal Android app foundation.

The first screen displays a simple placeholder UI for a running route search app.
From here, the app can be extended with features such as:

- Running route search
- Map display
- Current location handling
- Route distance and time calculation
- Saved running route management

## Tech stack

- Android
- Kotlin
- Gradle Kotlin DSL

## Project structure

```text
SearchRunningRoute/
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/shiaki/searchrunningroute/MainActivity.kt
│       └── res/
│           ├── layout/activity_main.xml
│           └── values/
│               ├── colors.xml
│               ├── strings.xml
│               └── themes.xml
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
└── .gitignore
```

## How to open

1. Clone this repository.
2. Open the repository root directory with Android Studio.
3. Let Android Studio sync Gradle.
4. Run the `app` configuration on an emulator or Android device.
