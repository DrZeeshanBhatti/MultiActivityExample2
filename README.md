# MultiActivityExample2

Developed by Dr. Zeeshan Bhatti

## Overview
`MultiActivityExample2` (package: `com.myweb.multiactivityexample2`) is an Android Studio Java classroom example demonstrating explicit `Intent` navigation between two activities (`MainActivity` and `ExampleActivity2`).

## Learning Objectives
- Creating and declaring multiple activities in `AndroidManifest.xml`.
- Launching another activity using explicit `Intent` and `startActivity()`.
- Binding button click listeners to switch screens in both directions.

## Technologies Used
- **Language:** Java (Java 11)
- **UI & Layouts:** XML, `ConstraintLayout`, `CardView`, `Button`
- **AndroidX Libraries:** `appcompat` (1.7.1), `activity` (1.11.0), `constraintlayout` (2.2.1), `cardview` (1.0.0)
- **Design:** Material Components (`com.google.android.material:material` 1.13.0)
- **Build System:** Gradle 8.13 (Kotlin DSL) with Android Gradle Plugin 8.11.2
- **Testing Dependencies:** JUnit 4, AndroidX JUnit, Espresso

## Project Features
- **`MainActivity`:** Clicking `btnHome` opens `ExampleActivity2` using an explicit `Intent`.
- **`ExampleActivity2`:** Includes button navigation via an explicit `Intent` back to `MainActivity`.

## Project Structure
```text
MultiActivityExample2/
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/myweb/multiactivityexample2/
│       │   ├── MainActivity.java
│       │   └── ExampleActivity2.java
│       └── res/layout/
│           ├── activity_main.xml
│           └── activity_example2.xml
├── gradle/
│   ├── libs.versions.toml
│   └── wrapper/
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── gradlew
└── gradlew.bat
```

## Requirements
- **Android Studio:** Compatible with AGP 8.11.2 (exact version Not specified in project files)
- **JDK:** Java 11
- **Gradle:** 8.13 (configured via Gradle Wrapper)
- **Android SDK:** `minSdk 24`, `compileSdk 36`, `targetSdk 36`

## How to Run
1. Clone or download this repository.
2. Open **Android Studio** and select **Open**.
3. Choose the `MultiActivityExample2` folder.
4. Wait for Gradle Sync to finish and run on an emulator or device (API 24+).

## Educational Purpose
This project is an educational example for teaching multi-activity Android navigation with explicit `Intent`s.

## Author
Dr. Zeeshan Bhatti

GitHub:
https://github.com/DrZeeshanBhatti
