# Student Portal & Registration - Android App (Experiment 6)

A comprehensive Android application built using **Kotlin** and **Android Studio**, demonstrating multi-activity navigation, Explicit Intents, parameter passing between activities, form validations, dynamic UI controls (`EditText`, `Button`, `RadioGroup`, `Spinner`, `CheckBox`), and interactive feedback dialogs (`AlertDialog`, `Toast`).

---

## 📱 Application Screenshots

<div align="center">

| Student Login | Home Dashboard | Student Profile |
|:---:|:---:|:---:|
| <img src="screenshots/login_screen.png" width="260" alt="Login Screen"/> | <img src="screenshots/home_screen.png" width="260" alt="Home Screen"/> | <img src="screenshots/profile_screen.png" width="260" alt="Profile Screen"/> |

| Registration Form | Registration Confirmation |
|:---:|:---:|
| <img src="screenshots/registration_screen.png" width="260" alt="Registration Screen"/> | <img src="screenshots/registration_success.png" width="260" alt="Registration Success"/> |

</div>

---

## ✨ Features & Functionality

### 1. 🔑 Student Login (`MainActivity.kt`)
* **User Authentication Interface**: Allows students to enter their username and password to log in.
* **Input Validation**: Displays a `Toast` notification if username or password fields are left blank.
* **Explicit Intent & Data Passing**: Upon successful login, triggers an `AlertDialog` ("Login Successful") and navigates to `HomeActivity`, passing the `USERNAME` string extra.
* **Registration Shortcut**: Provides a direct "REGISTER" button to launch `RegisterActivity`.

### 2. 🏠 Home Dashboard (`HomeActivity.kt`)
* **Personalized Greeting**: Receives the username passed from `MainActivity` and displays a custom welcome message ("Welcome, faheem! 👋").
* **Profile Navigation**: Includes a **"VIEW PROFILE"** button to open the `ProfileActivity`.
* **Logout Mechanism**: Features a **"LOGOUT"** button using `Intent.FLAG_ACTIVITY_CLEAR_TOP` to finish the activity and return to the login screen.

### 3. 👤 Student Profile (`ProfileActivity.kt`)
* **Profile Summary**: Displays structured student details including Name, USN (University Seat Number), Course, and Email address.

### 4. 📝 Student Registration (`RegisterActivity.kt`)
* **Interactive Registration Form**:
  * **Text Input Fields (`EditText`)**: Captures Full Name, USN, Email, and Password.
  * **Gender Selection (`RadioGroup` / `RadioButton`)**: Provides single-choice selection for Gender.
  * **Course Selection (`Spinner`)**: Dropdown selection populated with courses (e.g., MCA, MBA, BCA, B.Tech).
  * **Skills Selection (`CheckBox`)**: Multi-choice selection for skills (Java, Python, Web Development).
* **Form Validation**: Ensures all mandatory text fields are completed before submission.
* **Confirmation Dialog (`AlertDialog`)**: Displays a summary popup ("Registration Successful") showing the submitted details (Name, USN, Course, Skills) before navigating back.

---

## 🛠️ Project Structure & Architecture

```text
app/src/main/
├── java/com/example/experiment6/
│   ├── MainActivity.kt        # Login screen & app entry point
│   ├── HomeActivity.kt        # Dashboard screen with greeting & options
│   ├── ProfileActivity.kt     # Displays student profile details
│   └── RegisterActivity.kt    # Registration form with Spinners, CheckBoxes & RadioButtons
└── res/
    ├── layout/
    │   ├── activity_main.xml       # UI layout for Login screen
    │   ├── activity_home.xml       # UI layout for Home Dashboard
    │   ├── activity_profile.xml    # UI layout for Profile screen
    │   └── activity_register.xml   # UI layout for Registration form
    ├── values/
    │   ├── colors.xml              # Color palette definition
    │   └── strings.xml             # String resources
    └── drawable/                   # Custom UI drawables and assets
```

---

## 🚀 How to Run the Project

1. **Clone the Repository**:
   ```bash
   git clone -b exp6 https://github.com/faheem269056/MAD_EXP_1.git
   ```
2. **Open in Android Studio**:
   - Launch **Android Studio**.
   - Select **Open an existing project** and select the cloned `MAD_EXP_1` project folder.
3. **Gradle Sync & Build**:
   - Allow Android Studio to complete the Gradle sync and project build.
4. **Run Application**:
   - Connect a physical Android device or start an Android Virtual Device (AVD).
   - Click **Run (▶)** or press `Shift + F10`.

---

## 💻 Tech Stack & Tools

* **Language**: Kotlin
* **IDE**: Android Studio
* **UI Components**: Material Components, XML Layouts (`ConstraintLayout`, `EditText`, `Spinner`, `RadioGroup`, `CheckBox`, `AlertDialog`, `Toast`)
* **Build Tool**: Gradle (Kotlin DSL)
