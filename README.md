# DriveGuard

DriveGuard is a privacy-first Android application that records driving trips, detects risky driving patterns from phone sensors, calculates a safety score, and stores trip history locally on the device.

The project demonstrates modern Android development with Kotlin, Jetpack Compose, Room, foreground services, GPS, accelerometer and gyroscope data, reactive state, and unit-tested business rules.

## Features

- Start and stop monitored driving trips
- Track GPS speed, route points, distance and maximum speed
- Detect speeding, harsh braking, sudden acceleration and sharp turns
- Apply cooldown and movement checks to reduce duplicate or stationary-phone detections
- Calculate a weighted driver score from 0 to 100
- Review trip history, incident details and route information
- Persist trips, incidents and route points with Room
- Keep all trip data on-device with no cloud upload
- Maintain monitoring through an Android foreground service

## Technology

- Kotlin
- Jetpack Compose and Material 3
- Android location, accelerometer and gyroscope APIs
- Room database with Kotlin Symbol Processing (KSP)
- ViewModel, StateFlow and Kotlin Coroutines
- Gradle Kotlin DSL
- JUnit 4

## Architecture

```text
Compose screens
      |
TripViewModel / StateFlow
      |
Business rules + trip orchestration
      |
Room database (trips, incidents, route points)

Android GPS and motion sensors feed the active trip screen.
A foreground service keeps an ongoing trip visible to the user.
```

The scoring and detection rules are isolated in `ScoringCalculator` and `DetectionRules`, allowing them to be tested without the Android framework.

## Detection rules

The current prototype uses configurable, rule-based thresholds:

| Event | Rule |
| --- | --- |
| Speeding | GPS speed above 30 mph |
| Harsh braking | Y-axis acceleration below -12 m/s² |
| Sudden acceleration | Y-axis acceleration above 12 m/s² |
| Sharp turn | Absolute Z-axis rotation above 3 rad/s |

Sensor incidents are recorded only when the device has a valid GPS location and the vehicle is moving at least 5 mph. Cooldown windows reduce repeated detections from a single manoeuvre.

## Requirements

- Android Studio with a compatible JDK
- Android SDK 36
- Android device or emulator running Android 8.0 (API 26) or later
- A physical device is recommended because GPS and motion sensors are central to the application

## Run locally

1. Clone the repository.
2. Open the project in Android Studio.
3. Allow Gradle to sync and install any requested SDK components.
4. Connect an Android device with developer mode enabled, or start an emulator.
5. Run the `app` configuration.
6. Grant location and notification permissions when prompted.

From a terminal with the Android SDK and JDK configured:

```bash
./gradlew assembleDebug
./gradlew testDebugUnitTest
```

## Testing

The local unit-test suite covers:

- Speeding and movement thresholds
- Harsh-braking, acceleration and turning boundaries
- Valid-location checks
- Weighted event penalties
- Fallback incident scoring
- Score clamping between 0 and 100

Real-world trip behaviour should be tested on a physical Android device in a safe and controlled environment. Do not interact with the application while driving.

## Privacy and safety

DriveGuard stores trip, incident and route data locally in a Room database. The current version does not upload data to a cloud service.

This is an educational prototype, not a calibrated safety, navigation, insurance or emergency system. Sensor readings vary by phone placement and device hardware. Do not rely on the application for safety-critical decisions.

## Roadmap

- Move sensor and location collection fully into the foreground service
- Add configurable speed limits
- Improve battery efficiency and background-service resilience
- Add broader device and instrumentation testing
- Explore on-device computer vision only after suitable model validation

## License

Released under the [MIT License](LICENSE).
