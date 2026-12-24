# EcoPatrol

### Environmental Monitoring & Reporting Application

[![Flutter](https://img.shields.io/badge/Flutter-Framework-02569B?logo=flutter)](https://flutter.dev/)
[![Dart](https://img.shields.io/badge/Dart-Language-0175C2?logo=dart)](https://dart.dev/)
[![Riverpod](https://img.shields.io/badge/State%20Management-Riverpod-2196F3)](https://riverpod.dev/)
[![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?logo=sqlite)](https://sqlite.org/)
[![Platform](https://img.shields.io/badge/Platform-Cross--Platform-success)](https://flutter.dev/multi-platform)

**EcoPatrol** is a cross-platform environmental monitoring and reporting application built with Flutter and Dart.

The application is designed to support environmental reporting and monitoring through a mobile-friendly interface, allowing users to manage authentication sessions, store application data locally, and submit environmental reports.

EcoPatrol combines local database management, state management, device capabilities, and cross-platform development into one application.

---

## Project Overview

Environmental monitoring requires an accessible way for users to document and report environmental conditions.

EcoPatrol provides an application foundation for environmental reporting through features such as authentication, session management, local data persistence, and report submission.

The project focuses on building a maintainable Flutter application with local storage capabilities and device integration.

## Key Features

- **User Authentication:** Provides an authentication flow for application access.
- **Session Management:** Manages user session information using local preferences.
- **Environmental Reporting:** Provides functionality for adding environmental reports.
- **Local Database:** Uses SQLite to support local application data storage.
- **Image Capture & Selection:** Integrates image picker functionality for selecting report images.
- **Location Integration:** Uses device geolocation capabilities to obtain location information.
- **State Management:** Uses Riverpod to organize application state.
- **Cross-Platform Development:** Includes platform-specific project configurations for multiple environments.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Flutter | Cross-platform application framework |
| Dart | Main programming language |
| Riverpod | Application state management |
| SQLite (`sqflite`) | Local relational database |
| SharedPreferences | Local key-value storage |
| image_picker | Image selection from device |
| geolocator | Device location services |
| path | File and path management |
| flutter_lints | Code quality and linting |
| flutter_test | Flutter testing framework |

---

## Application Architecture

EcoPatrol uses Flutter as its application framework, with Riverpod for state management and local storage technologies for data persistence.

```text
              ECOPATROL APPLICATION
                        |
                        v
              +-------------------+
              |   Flutter UI      |
              |   Presentation   |
              +-------------------+
                        |
                        v
              +-------------------+
              |   Riverpod        |
              |   State Management|
              +-------------------+
                        |
          +-------------+-------------+
          |             |             |
          v             v             v
    +-----------+ +-----------+ +------------+
    | SQLite    | | Shared    | | Device     |
    | Database  | | Preferences| | Services   |
    +-----------+ +-----------+ +------------+
                                      |
                              +-------+-------+
                              |               |
                              v               v
                         Image Picker    Geolocation
```

*Conceptual application architecture based on the project's declared dependencies and documented features.*

---

## Core Features

### 1. Authentication & Session Management

Provides an authentication flow and session management functionality to support user access to the application.

Session preferences are managed using `SharedPreferences`.

### 2. Environmental Reporting

Provides functionality for users to add environmental reports.

The reporting functionality is designed to support environmental monitoring activities through the application.

### 3. Local Database Management

Uses SQLite through the `sqflite` package for local data persistence.

This allows the application to manage structured data directly on the device.

### 4. Image Integration

Uses `image_picker` to access image selection capabilities from the device.

This functionality supports image-related operations within the reporting workflow.

### 5. Geolocation Integration

Uses `geolocator` to access device location services.

Location capabilities can support location-based environmental reporting.

### 6. State Management

Uses Riverpod to manage application state and organize interactions between application components.

---

## Supported Platforms

The repository includes Flutter platform-specific project directories for:

| Platform | Project Directory |
|---|---|
| Android | `android/` |
| iOS | `ios/` |
| Windows | `windows/` |
| Linux | `linux/` |
| macOS | `macos/` |
| Web | `web/` |

Platform directories are included in the repository. Actual execution and deployment may require platform-specific configuration.

---

## Project Structure

```text
eco-patrol/
│
├── android/
│   └── Android platform configuration
│
├── ios/
│   └── iOS platform configuration
│
├── lib/
│   └── Main Flutter application source code
│
├── linux/
│   └── Linux platform configuration
│
├── macos/
│   └── macOS platform configuration
│
├── test/
│   └── Application test files
│
├── web/
│   └── Web platform configuration
│
├── windows/
│   └── Windows platform configuration
│
├── .gitignore
├── .metadata
├── analysis_options.yaml
├── pubspec.yaml
├── pubspec.lock
└── README.md
```

---

## Getting Started

Follow these steps to run EcoPatrol locally.

### Prerequisites

Make sure you have installed:

- Flutter SDK
- Dart SDK (included with Flutter)
- Android Studio or Visual Studio Code
- Android Emulator or a supported device

### 1. Clone Repository

```bash
git clone https://github.com/izzah-oss/eco-patrol.git
```

### 2. Navigate to Project Directory

```bash
cd eco-patrol
```

### 3. Install Dependencies

```bash
flutter pub get
```

### 4. Check Flutter Environment

```bash
flutter doctor
```

### 5. Run the Application

```bash
flutter run
```

To see available devices:

```bash
flutter devices
```

### 6. Run Tests

```bash
flutter test
```

---

## Dependencies

The main dependencies are defined in `pubspec.yaml`.

```yaml
dependencies:
  flutter:
    sdk: flutter

  cupertino_icons: ^1.0.8
  sqflite: ^2.4.2
  path: ^1.9.1
  flutter_riverpod: ^3.0.3
  shared_preferences: ^2.5.3
  image_picker: ^1.2.1
  geolocator: ^14.0.2

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^5.0.0
```

---

## Engineering Highlights

This project demonstrates practical implementation of:

- **Cross-Platform Development:** Building applications with Flutter and Dart.
- **State Management:** Managing application state using Riverpod.
- **Local Data Persistence:** Implementing SQLite and SharedPreferences.
- **Device Integration:** Utilizing image picker and geolocation plugins.
- **Application Architecture:** Organizing application components and responsibilities.
- **Mobile Development:** Implementing application functionality for mobile environments.
- **Code Quality:** Applying Flutter linting and testing tools.

---

## Project Information

| Attribute | Details |
|---|---|
| Project Name | EcoPatrol |
| Project Category | Mobile Application Development |
| Domain | Environmental Monitoring |
| Programming Language | Dart |
| Framework | Flutter |
| State Management | Riverpod |
| Local Database | SQLite |
| Local Preferences | SharedPreferences |
| Device Integration | image_picker, geolocator |
| Version | 1.0.0+1 |

---

## Author & Contributors

**Project Repository:** [izzah-oss/eco-patrol](https://github.com/izzah-oss/eco-patrol)

**Contributors:**
- [izzah-oss](https://github.com/izzah-oss)
- [dwianggiana412-design](https://github.com/dwianggiana412-design)

---

*EcoPatrol — Building technology for environmental awareness, reporting, and monitoring.*

