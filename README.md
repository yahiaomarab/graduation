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

> **Verification note (2026-12-31):** On Flutter 3.50.4 `flutter pub get` succeeds and `flutter analyze` reports 0 errors (18 warnings, 350 info-level issues), but `flutter build web` fails in old dependencies (`font_awesome_flutter`, `google_fonts`, transitive `qr_code_scanner` vs current Flutter). A trial major-version upgrade did not yet produce a verified web build, so it was not pushed. Image above is the in-repo `assets/images/getstarted.png` asset, not a fresh screenshot.

---

**Author:** [Yahia Omar](https://github.com/yahiaomarab) — Flutter & Applied AI Engineer · [LinkedIn](https://www.linkedin.com/in/yahia-omar-019b70238/)
