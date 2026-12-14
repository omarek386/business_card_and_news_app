<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:21384A,55:396685,100:79ADAD&height=210&section=header&text=Business%20Card%20%26%20News%20App&fontSize=38&fontColor=FFFFFF&fontAlignY=38&desc=Flutter%20UI%20App%20%E2%80%A2%20Digital%20Business%20Card%20%26%20News%20Article%20Showcase&descSize=16&descAlignY=58&animation=fadeIn" alt="Business Card & News App Banner" width="100%" />

  <p>
    <img src="https://img.shields.io/badge/Flutter-Cross--Platform-396685?style=for-the-badge&logo=flutter&logoColor=79ADAD&labelColor=21384A" alt="Flutter" />
    <img src="https://img.shields.io/badge/Dart-%3E%3D3.4.1-396685?style=for-the-badge&logo=dart&logoColor=79ADAD&labelColor=21384A" alt="Dart >= 3.4.1" />
    <img src="https://img.shields.io/badge/Material_3-Enabled-396685?style=for-the-badge&logo=materialdesign&logoColor=79ADAD&labelColor=21384A" alt="Material 3" />
    <img src="https://img.shields.io/badge/Targets-Android%20%7C%20iOS%20%7C%20Web%20%7C%20Desktop-396685?style=for-the-badge&labelColor=21384A" alt="Supported Targets" />
  </p>
</div>

---

## Overview

**Business Card & News App** is a multi-screen Flutter application that brings together two UI showcases behind a central navigation hub: a stylized **Digital Business Card** featuring bundled custom fonts and contact display cards, and a **Flutter News** article showcase page with a featured story layout and social icons. Navigation between screens is handled through a centralized `onGenerateRoute` router using named route constants.

---

## Screenshots

<div align="center">
  <table>
    <tr>
      <th align="center">Home Page</th>
      <th align="center">Business Card</th>
      <th align="center">Flutter News</th>
    </tr>
    <tr>
      <td align="center">
        <img src="https://github.com/user-attachments/assets/28a11116-e682-4429-9879-5269ed2276d7" alt="Home Page Screenshot" width="260" />
      </td>
      <td align="center">
        <img src="https://github.com/user-attachments/assets/4564e116-6437-4462-836d-a32876077082" alt="Business Card Screen Screenshot" width="260" />
      </td>
      <td align="center">
        <img src="https://github.com/user-attachments/assets/74bb6a72-f11f-40b4-8f4f-c10f0aa7263e" alt="Flutter News Page Screenshot" width="260" />
      </td>
    </tr>
  </table>
</div>

---

## Features

- **Home Navigation Hub (`MyHomePage`)** — Dark-themed landing screen (`Colors.grey[900]`) with a transparent centered app bar and width-responsive `ElevatedButton` controls to launch either screen.
- **Digital Business Card (`BusinessCardScreen`)** — Navy-themed profile layout (`#274460`) displaying a framed circular network avatar, bundled custom typography (`BungeeSpice` for the name and `DancingScript` for the title), a horizontal divider, and rounded white contact cards for phone and email details.
- **Flutter News Article Layout (`FlutterNewsPage`)** — Sky-blue screen (`#6CAEC9`) with a two-tone `RichText` app bar (`Flutter News`), a rounded hero network image container, a two-line ellipsized headline and article summary backed by static constants (`MyText` and `Images`), and a row of Facebook, Instagram, and Flutter icon graphics.
- **Centralized Named Routing (`MyAppRouter`)** — Dedicated `onGenerateRoute` router mapping `/` (`Routes.home`), `/business_card` (`Routes.businessCard`), and `/flutter_news` (`Routes.flutterNews`), with a fallback screen for undefined routes.
- **Material 3 Configuration** — Built with `ThemeData(useMaterial3: true)` and scaffolded across Flutter's Android, iOS, Web, Linux, macOS, and Windows targets.

---

## Tech Stack

| Category | Technology | Details |
| :--- | :--- | :--- |
| **Framework** | Flutter | Material 3 (`useMaterial3: true`) |
| **Language** | Dart | SDK constraint `>=3.4.1 <4.0.0` |
| **Routing** | Flutter Navigator | Centralized `onGenerateRoute` with named route constants |
| **Icons** | Material Icons & `cupertino_icons` | `cupertino_icons: ^1.0.6` |
| **Custom Fonts** | Local TTF Assets | `BungeeSpice` & `DancingScript` bundled in `assets/` |
| **Linting** | `flutter_lints` | `^3.0.0` via `analysis_options.yaml` |
| **Testing** | `flutter_test` | Flutter SDK test framework |

---

## Project Structure

```text
business_card_and_news_app/
├── assets/
│   ├── BungeeSpice-Regular.ttf
│   └── DancingScript-VariableFont_wght.ttf
├── lib/
│   ├── constants/
│   │   ├── images.dart                         # Remote image URLs for the News screen
│   │   ├── routes.dart                         # Named route path constants
│   │   └── text.dart                           # Static headline & description for the News screen
│   ├── presentation/
│   │   └── screens/
│   │       ├── business_card_screen.dart       # Digital business card UI
│   │       ├── flutter_news_page.dart          # Static news article & social icons UI
│   │       └── home_page.dart                  # Landing screen with navigation buttons
│   ├── main.dart                               # App entrypoint & MaterialApp configuration
│   └── router.dart                             # MyAppRouter (onGenerateRoute)
├── test/
│   └── widget_test.dart                        # Widget test file
├── android/                                    # Android platform configuration
├── ios/                                        # iOS platform configuration
├── linux/                                      # Linux desktop platform configuration
├── macos/                                      # macOS desktop platform configuration
├── web/                                        # Web platform configuration
├── windows/                                    # Windows desktop platform configuration
├── analysis_options.yaml                       # Dart analyzer & flutter_lints config
└── pubspec.yaml                                # Package metadata, dependencies & fonts
```

---

## Getting Started

### Prerequisites

- **Flutter SDK** installed and on your `PATH` (with **Dart SDK `>=3.4.1 <4.0.0`**)
- **Android Studio**, **Xcode**, or **VS Code** with the Flutter and Dart extensions
- A connected device, emulator/simulator, or desktop/web target
- **Internet access at runtime** — the Business Card avatar and News Page images are loaded from external URLs via `NetworkImage` and `Image.network`

### Installation & Running

1. **Clone the repository:**

   ```bash
   git clone https://github.com/omarek386/business_card_and_news_app.git
   cd business_card_and_news_app
   ```

2. **Install dependencies:**

   ```bash
   flutter pub get
   ```

3. **Run the application:**

   ```bash
   flutter run
   ```

4. *(Optional)* **Run static analysis:**

   ```bash
   flutter analyze
   ```

---

## Author

<div align="center">
  <h3>Omar Khalifa</h3>
  <p><strong>Mobile &amp; Full-Stack Developer</strong> • Alexandria, Egypt</p>
  <p>
    <a href="https://omarkhalifa.me">
      <img src="https://img.shields.io/badge/Portfolio-omarkhalifa.me-396685?style=for-the-badge&logo=googlechrome&logoColor=79ADAD&labelColor=21384A" alt="Portfolio" />
    </a>
    <a href="https://linkedin.omarkhalifa.me">
      <img src="https://img.shields.io/badge/LinkedIn-Omar_Khalifa-396685?style=for-the-badge&logo=linkedin&logoColor=79ADAD&labelColor=21384A" alt="LinkedIn" />
    </a>
    <a href="mailto:omar@omarkhalifa.me">
      <img src="https://img.shields.io/badge/Email-omar%40omarkhalifa.me-396685?style=for-the-badge&logo=gmail&logoColor=79ADAD&labelColor=21384A" alt="Email" />
    </a>
  </p>
</div>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:79ADAD,45:396685,100:21384A&height=120&section=footer" alt="Footer Banner" width="100%" />
</div>
