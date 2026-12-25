<div align="center">

# NewzBy: All Ads

**An ad management dashboard screen for NewzBy, built with Flutter.**

![Framework](https://img.shields.io/badge/Framework-Flutter-02569B?logo=flutter&logoColor=white)
![Language](https://img.shields.io/badge/Language-Dart-0175C2?logo=dart&logoColor=white)

</div>

## About

This is the interface for viewing and organising ads in NewzBy. It brings ad counts, search, filters and an ad table together on one screen, using sample data.

## Features

- **Ad overview** with totals for all ads and running ads
- **Search bar** and an "Add Ads" button in the page layout
- **Filter menus** for sort order, category, company and location
- **Ad table** with ad number, title, company, category, location, total days and reach
- **Bulk actions** control in the layout

## Tech stack

| Area | Used |
|---|---|
| App | Flutter, Dart |
| Interface | Material `DataTable`, popup menus, `CheckboxListTile` |
| Layout | `MediaQuery` |

## Getting started

**You need:** a Flutter SDK that matches the version range in `pubspec.yaml`, and a device, emulator or browser to run on.

```bash
git clone https://github.com/jaypadmani/All_Ads_NewzBy.git
cd All_Ads_NewzBy
flutter pub get
flutter run
```

## Project structure

```text
lib/
├── HomeScreen.dart            Dashboard and ad table
├── HomeScreenRowContainer/    Filter buttons and menus
├── filterAllAds/              Sort, category, company and location filters
└── main.dart
```

## Related projects

- [Add Ad](https://github.com/jaypadmani/Add_Ad_NewzBy): ad creation screens
- [Login Page](https://github.com/jaypadmani/LoginPage_NewzBy_Responsive): sign-in page

## Author

**Jay Padmani** · [GitHub](https://github.com/jaypadmani)
