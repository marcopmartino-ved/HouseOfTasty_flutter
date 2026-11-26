<div align="center">

<img src="./assets/images/logo_big.png" alt="House of Tasty Logo" width="220">

# 🍳 House of Tasty (Flutter Edition)

**Cross-Platform Social Recipe Book & Smart Pantry Tracker with Expiry Notifications**

![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3.1+-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Auth_%7C_Firestore_%7C_Storage-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)

</div>

---

## 📖 Overview

**House of Tasty (Flutter)** is a cross-platform mobile application designed to help home cooks organize personal recipes, discover dishes shared by the community, and prevent food waste by tracking pantry ingredients and their expiration dates.

> 🔗 **Related Repository:**  
> Looking for the native Android implementation? Check out [**HouseOfTasty_android**](https://github.com/marcopmartino-ved/HouseOfTasty_android), the original native Kotlin/XML Android version of *House of Tasty* built on the same **Firebase** backend architecture.

---

## 📱 App Screenshots

<div align="center">
  <img src="./docs/screenshots/app-overview.png" alt="House of Tasty Flutter Screens" width="96%">
</div>

---

## ✨ Key Features

- **Personal Cookbook & Custom Collections**: Create rich recipes with cover photos (from camera or gallery via `image_picker`), ingredients, preparation steps, prep time, and servings. Group recipes into custom themed collections (*Raccolte*) or save favorites from other users.
- **Community Explore Feed**: Browse public recipes sorted by **Most Popular** (*Popolari*), **Newest** (*Più recenti*), or keyword **Search** (*Cerca*). Like recipes, leave comments, and visit other creators' profiles.
- **Smart Pantry & Expiry Alerts**: Log groceries and kitchen ingredients with quantities (`g`, `Kg`, `cl`, `L`) and expiration dates. Background periodic tasks (`android_alarm_manager_plus` + `flutter_isolate`) check your pantry daily and trigger local push notifications (`flutter_local_notifications`) when items are expiring within 48 hours.
- **Zero-Friction Guest Mode & Firebase Auth**: Start using personal cookbook and pantry features right away without registering (linked automatically via `device_info_plus`), or sign up with email and password to unlock community publishing, likes, and comments.

---

## 🗂️ Project Structure

```text
lib/
├── main.dart                  # App entry point, routes & background expiry isolate
├── firebase_options.dart      # FlutterFire platform configuration
├── model/                     # Data models (Recipe, RecipeCollection, Product, Comment, Profile)
├── network/                   # Firebase Auth, Cloud Firestore & Storage repositories
├── utility/                   # Theme colors, validators, notifications & scheduled checks
└── view/
    ├── page/                  # Screens (Home, Cookbook, Products, Explore, Profile, Auth...)
    ├── item/                  # Reusable list/card item views
    └── widget/                # Custom scaffold, navigation drawer, buttons & typography
```

---

## 🛠️ Tech Stack

- **UI Framework**: Flutter (`Dart >=3.1.3 <4.0.0`), Material Design with custom warm palette (`BalooBhai` / `BalooBhai2` typography)
- **Backend-as-a-Service**: Firebase Authentication, Cloud Firestore (real-time streams via `StreamBuilder`), and Firebase Cloud Storage
- **Background Jobs & Notifications**: `android_alarm_manager_plus`, `flutter_isolate`, `flutter_local_notifications`
- **State & Device Utilities**: `provider`, `device_info_plus`, `image_picker`, `intl`

---

## 🚀 Getting Started

### Prerequisites

- **Flutter SDK** `3.13+` (`Dart >=3.1.3 <4.0.0`)
- **Android Studio** (Android SDK / Emulator) or **Xcode** (for iOS/macOS)
- A **Firebase Project** with **Authentication** (Email/Password), **Cloud Firestore**, and **Cloud Storage** enabled

### 1. Clone the Repository

```bash
git clone https://github.com/marcopmartino-ved/HouseOfTasty_flutter.git
cd HouseOfTasty_flutter
```

### 2. Configure Firebase (Recommended)

To connect the app to your own Firebase instance (or populate missing platform API keys in `lib/firebase_options.dart`), run the [FlutterFire CLI](https://firebase.flutter.dev/docs/cli/):

```bash
dart pub global activate flutterfire_cli
flutterfire configure
```

*(Ensure `android/app/google-services.json` and `ios/Runner/GoogleService-Info.plist` match your Firebase project.)*

### 3. Install Packages & Run

```bash
flutter pub get
flutter run
```

> 💡 **Note:** Periodic background expiry alarms (`android_alarm_manager_plus`) are designed for **Android** devices/emulators; run on an Android target for the full background notification experience.

---

## 🔗 Related Repositories

- [**HouseOfTasty_android**](https://github.com/marcopmartino-ved/HouseOfTasty_android) — Native Android (Kotlin, MVVM, Jetpack Navigation & WorkManager) counterpart of *House of Tasty*.
