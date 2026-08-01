# Android Activity Lifecycle Demo (Experiment 2)

An Android application demonstrating the complete **Android Activity Lifecycle** using Kotlin. This project displays toast notifications at each lifecycle callback event to help developers observe state transitions during app interactions (e.g., launching, pausing, resuming, stopping, restarting, and destroying the activity).

---

## 📹 Video Demo

<video src="media/demo.mp4" controls width="100%" style="max-height: 500px; border-radius: 8px;">
  Your browser does not support the video tag. You can <a href="media/demo.mp4">download the video file here</a>.
</video>

*If the video preview doesn't play directly in your browser, you can view or download [media/demo.mp4](media/demo.mp4) directly.*

---

## 🚀 Features

- **Lifecycle Event Notifications:** Triggers explicit `Toast` messages for all major lifecycle methods:
  - `onCreate()`
  - `onStart()`
  - `onResume()`
  - `onPause()`
  - `onStop()`
  - `onRestart()`
  - `onDestroy()`
- **State Transition Tracking:** Observe real-time state changes when navigating home, switching apps, rotating screen, or closing the app.
- **Clean Architecture:** Written in Kotlin following Android best practices.

---

## 🔄 Android Activity Lifecycle Breakdown

```mermaid
stateDiagram-v2
    [*] --> onCreate: App Launched
    onCreate --> onStart
    onStart --> onResume
    onResume --> ActivityRunning: Activity in Foreground

    ActivityRunning --> onPause: Another activity comes into focus
    onPause --> onResume: User returns to activity
    onPause --> onStop: Activity no longer visible

    onStop --> onRestart: User navigates back to activity
    onRestart --> onStart

    onStop --> onDestroy: Activity is finishing or destroyed by system
    onDestroy --> [*]
```

### Callback Descriptions

| Lifecycle Method | Triggered When | Action in App |
| --- | --- | --- |
| **`onCreate()`** | Activity is first created. | Initializes activity and sets content view (`R.layout.activity_main`). Displays toast. |
| **`onStart()`** | Activity becomes visible to user. | Prepares activity to enter foreground. Displays toast. |
| **`onResume()`** | Activity comes to the foreground and receives user input. | App is ready for user interaction. Displays toast. |
| **`onPause()`** | Activity loses focus (e.g., dialog appears, navigating away). | Pauses ongoing actions. Displays toast. |
| **`onStop()`** | Activity is completely hidden. | Releases heavy resources. Displays toast. |
| **`onRestart()`** | Activity restarts after being stopped. | Called prior to `onStart()` when user returns. Displays toast. |
| **`onDestroy()`** | Activity is being destroyed (closed or killed). | Final cleanup before activity removal. Displays toast. |

---

## 📁 Project Structure

```text
activity_lifecycle/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/activity_lifecycle/
│   │   │   │   └── MainActivity.kt       # Activity lifecycle logic & Toast callbacks
│   │   │   ├── res/
│   │   │   │   ├── layout/
│   │   │   │   │   └── activity_main.xml  # Layout interface
│   │   │   │   └── values/                # Styles, colors, strings
│   │   │   └── AndroidManifest.xml
├── media/
│   └── demo.mp4                            # Video recording of app execution
├── build.gradle.kts                        # Root build configuration
└── settings.gradle.kts                     # Gradle settings
```

---

## 💻 Tech Stack & Requirements

- **Language:** Kotlin
- **IDE:** Android Studio
- **Min SDK:** API 24 (Android 7.0)
- **Target SDK:** API 34 / 35
- **Build System:** Gradle (Kotlin DSL)

---

## 🛠️ How to Run

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/joylynprincita-ai/Android-studio-exp-2.git
   cd Android-studio-exp-2
   ```

2. **Open in Android Studio:**
   - Launch Android Studio.
   - Select **Open** and select the cloned directory.

3. **Build & Run:**
   - Connect an Android device or launch an Emulator.
   - Click the **Run** button (or `Shift + F10`) in Android Studio.

---

## 📝 Author

Created by [joylynprincita-ai](https://github.com/joylynprincita-ai).
