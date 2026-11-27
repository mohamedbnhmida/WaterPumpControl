<img src="docs/banner.png" alt="Water Pump Control" width="100%">

# Water Pump Control

A Flutter app and ESP32 firmware to monitor and control a water pump: live temperature and current readings,
manual and automatic control, schedules, history charts and push alerts.

**Live demo:** [mohamedbenhmida-waterpump.web.app](https://mohamedbenhmida-waterpump.web.app)

> The web demo shows the interface only. Sign-in, push alerts and pump control need the Android app and the hardware.

<p align="center">
  <img src="docs/screenshots/waterpump_desktop.png" alt="Water Pump Control on desktop" width="70%">
  <img src="docs/screenshots/waterpump_mobile.png" alt="Water Pump Control on mobile" width="24%">
</p>

## Features

**App**

- Turn the pump on and off, or let it run automatically from temperature and current thresholds.
- Schedule pump runs on a calendar.
- Live temperature and current readings.
- History charts of past readings.
- Push alerts through OneSignal and Firebase Cloud Messaging.
- Sign-in with Firebase Authentication.

**Firmware**

- Reads water temperature from a DS18B20 sensor and pump current from an ACS712 sensor.
- Drives the pump through a relay.
- Publishes readings to the Firebase Realtime Database and follows commands from the app over Wi-Fi.
- Runs on ESP32, with ESP8266 support.

## Repository

| Path | Contents |
|---|---|
| `flutter/` | Flutter app |
| `arduino/pump.ino` | ESP32 / ESP8266 firmware |
| `arduino/src/` | OneSignal client used by the firmware |

## Hardware

| Part | Connection |
|---|---|
| ESP32 (or ESP8266) | Wi-Fi |
| DS18B20 temperature sensor | OneWire |
| ACS712 current sensor | GPIO 34 |
| Relay module | GPIO 5 |

## Setup

**App**

```sh
git clone https://github.com/mohamedbnhmida/WaterPumpControl.git
cd WaterPumpControl/flutter
flutter pub get
flutter run
```

Use your own Firebase project: replace `google-services.json` (Android) and `GoogleService-Info.plist` (iOS), and
enable Authentication, Cloud Firestore and the Realtime Database.

**Firmware**

1. Open `arduino/pump.ino` in the Arduino IDE with the ESP32 board package installed.
2. Install `Firebase ESP Client`, `OneWire`, `DallasTemperature` and `ArduinoJson`.
3. Set your Wi-Fi credentials and Firebase project details in the sketch, then upload.

## Tech stack

Flutter · Firebase Authentication, Cloud Firestore, Realtime Database, Cloud Messaging · OneSignal · `fl_chart` ·
`table_calendar` · ESP32 · Arduino.
