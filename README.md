# Experiment 5: Android User Authentication & Dialog Navigation App

An Android application built with **Kotlin** and **Android Studio** demonstrating multi-activity user authentication flow, input validation, custom `AlertDialog` confirmation popups, dynamic intent extra passing, and seamless dashboard navigation.

---

## 📱 Features

- 🔐 **User Login (`MainActivity`)**: Allows users to enter credentials (Username & Password). Includes validation checks and displays an `AlertDialog` upon successful verification before navigating to the home dashboard.
- 💬 **Interactive Confirmation (`AlertDialog`)**: Displays a modal alert dialog confirming successful authentication (`Login Successful - Welcome, <username>! You logged in successfully.`) with an OK action to proceed.
- 📝 **User Registration (`RegisterActivity`)**: Enables new users to create accounts with validation toasts.
- 🏠 **Personalized Dashboard (`HomeActivity`)**: Receives user parameters dynamically via Android `Intent` extras and displays a customized welcome screen.
- 🎨 **Clean UI Design**: Built using `LinearLayout`, standard input fields, styled material buttons, and dialog notifications.

---

## 📸 Screenshots

| 1. Notification Permission Prompt | 2. Login Confirmation Alert (`faheem`) |
| :---: | :---: |
| ![Notification Prompt](screenshots/01_notification_dialog.png) | ![Login Dialog faheem](screenshots/02_login_success_dialog_user1.png) |
| *Permission request on home initialization* | *AlertDialog confirmation for user `faheem`* |

| 3. Home Dashboard (`faheem`) | 4. Login Confirmation Alert (`25MCAR0157`) |
| :---: | :---: |
| ![Home Dashboard faheem](screenshots/03_home_dashboard_user1.png) | ![Login Dialog 25MCAR0157](screenshots/04_login_success_dialog_user2.png) |
| *Personalized home screen for `faheem`* | *AlertDialog confirmation for user `25MCAR0157`* |

| 5. Home Dashboard (`25MCAR0157`) |
| :---: |
| ![Home Dashboard 25MCAR0157](screenshots/05_home_dashboard_user2.png) |
| *Personalized home screen for `25MCAR0157`* |

---

## 🛠️ App Architecture & Navigation Flow

```mermaid
graph TD
    A[MainActivity / Login Screen] -->|Click REGISTER| B[RegisterActivity]
    A -->|Enter Credentials & Click LOGIN| C[AlertDialog: Login Successful]
    C -->|Click OK| D[HomeActivity Dashboard]
    B -->|Fill Details & Click REGISTER| A
```

### Activity Components:

1. **`MainActivity.kt`**:
   - Binds `username` and `password` input fields.
   - Validates user input with Toast feedback if fields are blank.
   - Launches an `AlertDialog` upon successful entry, passing `USERNAME` extra to `HomeActivity` when confirmed.
   - Redirects to `RegisterActivity` when "Don't have an account? Register" is clicked.

2. **`RegisterActivity.kt`**:
   - Registration screen for new accounts.
   - Binds input fields (`registerName`, `registerUsername`, `registerPassword`).
   - Validates fields before triggering a success notification and navigating back to login.

3. **`HomeActivity.kt`**:
   - Reads intent extras (`intent.getStringExtra("USERNAME")`).
   - Dynamically updates `welcomeText` (`Welcome, <username>!`).

---

## 📁 Project Structure

```
exp5/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/exp4/
│   │   │   │   ├── MainActivity.kt        # Login Activity with AlertDialog Logic
│   │   │   │   ├── RegisterActivity.kt    # Registration Activity Logic
│   │   │   │   └── HomeActivity.kt        # Personalized Dashboard Logic
│   │   │   ├── res/
│   │   │   │   ├── layout/
│   │   │   │   │   ├── activity_main.xml     # Login Screen Layout
│   │   │   │   │   ├── activity_register.xml # Register Screen Layout
│   │   │   │   │   └── activity_home.xml     # Home Screen Layout
│   │   │   │   └── values/
│   │   │   └── AndroidManifest.xml
│   └── build.gradle.kts
├── screenshots/
│   ├── 01_notification_dialog.png
│   ├── 02_login_success_dialog_user1.png
│   ├── 03_home_dashboard_user1.png
│   ├── 04_login_success_dialog_user2.png
│   └── 05_home_dashboard_user2.png
├── build.gradle.kts
├── settings.gradle.kts
└── README.md
```

---

## 💻 Tech Stack & Requirements

- **Language**: Kotlin
- **Min SDK**: API Level 24 (Android 7.0)
- **Target SDK**: API Level 36 / 37
- **UI Components**: `AppCompatActivity`, `AlertDialog`, `LinearLayout`, `EditText`, `Button`, `TextView`, `Toast`
- **IDE**: Android Studio

---

## 🚀 How to Run the Project

1. Clone the repository and checkout the `exp5` branch:
   ```bash
   git clone https://github.com/faheem269056/MAD_EXP_1.git -b exp5
   ```
2. Open **Android Studio**.
3. Select **Open an Existing Project** and open the project directory.
4. Allow Gradle to sync dependencies automatically.
5. Select an Emulator (e.g., Pixel 3a API 34) or connect a physical Android device.
6. Click **Run** (`Shift + F10`) to build and execute the application.

---

## 👤 Author
Developed by **faheem269056**
