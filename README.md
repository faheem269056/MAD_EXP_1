# Mobile Application Development Lab - Android Studio Hello World 📱

An Android application developed as part of the **Mobile Application Development Lab** course. Built using **Kotlin** and **Android Studio**, this project demonstrates modern Android layout design using `ConstraintLayout`, dynamic XML UI customization, and running builds on an Android Virtual Device (Pixel 3a API 34).

---

## 📌 Project Overview

This project showcases a fundamental Android application layout configured with Kotlin. It demonstrates updating text elements dynamically inside `activity_main.xml` and executing build tasks on an Android Emulator.

### Key Features
- **Kotlin & AndroidX Integration**: Built with `AppCompatActivity`, `ConstraintLayout`, and `ViewCompat` for modern Android architecture.
- **Edge-to-Edge Layout**: Configured with window insets for seamless modern Android screen display.
- **UI Customization**: XML layout (`activity_main.xml`) utilizing `ConstraintLayout` constraints for precise view positioning.
- **Gradle Build System**: Managed with Kotlin DSL (`build.gradle.kts`) and Version Catalogs (`libs.versions.toml`).

---

## 📸 Screenshots & Output Demonstrations

| Hello World Output | Customized Text: `Faheem Pasha Guled!` | Customized Text: `25MCAR0157!` |
| :---: | :---: | :---: |
| ![Hello World](screenshots/screenshot_hello_world.png) | ![Faheem Pasha Guled](screenshots/screenshot_faheem_pasha_guled.png) | ![25MCAR0157](screenshots/screenshot_25mcar0157.png) |

---

## 🛠️ Repository & Project Structure

```text
Mobile-Application-Development-Lab/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/hello/
│   │   │   │   └── MainActivity.kt       # Main Activity logic
│   │   │   ├── res/
│   │   │   │   ├── layout/
│   │   │   │   │   └── activity_main.xml # Main layout XML file
│   │   │   │   ├── values/
│   │   │   │   └── mipmap/
│   │   │   └── AndroidManifest.xml       # App Manifest
│   └── build.gradle.kts                  # App module build configuration
├── screenshots/                            # Application screenshot images
│   ├── screenshot_hello_world.png
│   ├── screenshot_faheem_pasha_guled.png
│   └── screenshot_25mcar0157.png
├── .gitignore                              # Git ignore rules for Android project
├── build.gradle.kts                        # Root project build configuration
├── settings.gradle.kts                     # Project settings
└── README.md                               # Project documentation
```

---

## 🚀 Getting Started & Setup

### Prerequisites
- **Android Studio** (Koala / Ladybug or newer)
- **JDK 17** or higher
- **Android SDK** API Level 34

### How to Run

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/faheem269056/Mobile-Application-Development-Lab.git
   cd Mobile-Application-Development-Lab
   ```

2. **Open in Android Studio:**
   - Launch Android Studio.
   - Click **Open** and select the cloned project folder.

3. **Sync & Run:**
   - Allow Gradle to sync dependencies automatically.
   - Select an emulator (e.g., Pixel 3a API 34) or connected device.
   - Click **Run (Shift + F10)**.

---

## 📄 License
This project is open-source and available under the [MIT License](LICENSE).
