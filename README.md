# Graduation — Rooms & Scheduling App

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white) ![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white) ![BLoC](https://img.shields.io/badge/BLoC-13B9FD?style=flat-square&logo=bloc&logoColor=white)

A Flutter app for rooms, schedules and dashboards, with charts and clean-architecture foundations.

## Features

- Rooms, room properties, schedule, dashboard and notifications screens
- Charts with fl_chart and Syncfusion Flutter Charts
- Authentication flow under `lib/auth/`
- Hive local storage, Dio networking, GetIt injection, go_router

## Tech Stack

- Flutter · Dart · flutter_bloc · go_router
- fl_chart · Syncfusion Charts · Hive · Dio

## Getting Started

```bash
flutter pub get
flutter run
```

Checks:

```bash
flutter analyze
flutter test
```

## Status

Graduation-era project (2024).

![Get started screen asset](assets/images/getstarted.png)

> **Verification note (2026-12-31):** README/link polish only; not re-run in this pass (Flutter SDK unavailable). `pubspec.yaml` still pins Dart `>=2.19.6 <3.0.0`, so a current Flutter SDK will need an SDK/dependency bump before `flutter pub get` succeeds. Image above is the in-repo `assets/images/getstarted.png` asset, not a fresh screenshot.

---

**Author:** [Yahia Omar](https://github.com/yahiaomarab) — Flutter & Applied AI Engineer
