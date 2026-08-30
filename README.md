# Experiment 3: Master-Detail Fragment Application (exp3)

An Android application built with **Kotlin** and **Android Jetpack Components** demonstrating **Master-Detail Flow using Fragments** and **Inter-Fragment Communication** via interface callbacks.

---

## 👨‍💻 Author Information
- **Author**: faheem269056
- **Repository**: [faheem269056/MAD_EXP_1](https://github.com/faheem269056/MAD_EXP_1)
- **Branch**: [`exp3`](https://github.com/faheem269056/MAD_EXP_1/tree/exp3)

---

## 🎯 Objective
To build a multi-fragment Android application that implements a responsive Master-Detail interface and facilitates decoupled inter-fragment communication using callback interfaces and dynamic `FragmentManager` transactions.

---

## 💡 Concept & Architecture

The application demonstrates key Android UI architecture patterns:

1. **Master-Detail Pattern**: Divides the user interface into two distinct logical sections:
   - **Master View (`ListFragment`)**: Displays a scrollable list of available options (`Android`, `Java`, `Python`, `Kotlin`, `Flutter`).
   - **Detail View (`DetailFragment`)**: Displays detailed information corresponding to the selected list item.

2. **Decoupled Inter-Fragment Communication**:
   - Fragments should never communicate directly with each other to maintain modularity.
   - `ListFragment` defines an interface `OnItemSelectedListener`.
   - `MainActivity` implements `ListFragment.OnItemSelectedListener` to act as the mediator.
   - When an item is clicked in `ListFragment`, it invokes `listener.onItemSelected(item)`. `MainActivity` catches this event and passes the selected item to `DetailFragment`.

3. **Factory Method & Fragment Arguments**:
   - `DetailFragment.newInstance(item: String)` encapsulates creation of `DetailFragment` with a `Bundle` containing the selected item parameter.
   - Preserves state across configuration changes (e.g., screen rotation).

4. **Dynamic Fragment Transactions**:
   - `supportFragmentManager.beginTransaction()` is used to dynamically replace fragment containers (`listContainer` and `detailContainer`) without restarting the parent Activity.

---

## 🛠️ Technologies & Tools Used
- **IDE**: Android Studio
- **Language**: Kotlin
- **Components**: Android Jetpack (`Fragment`, `FragmentManager`, `FragmentTransaction`)
- **Layout Managers**: `LinearLayout` (horizontal orientation with `layout_weight`), `FrameLayout`
- **UI Components**: `ListView`, `TextView`, `ArrayAdapter`
- **Target SDK**: API 34 / 35 (Android 14 / 15)

---

## 📱 Features

- **Side-by-Side Dual Fragment UI**: Simultaneously renders list selection and detailed view panes on screen.
- **Dynamic Content Updates**: Instantly updates the detail pane when any technology in the master list is selected.
- **Loose Coupling Design**: Fragments remain fully independent and reusable, communicating exclusively through interface callbacks.
- **Edge-to-Edge Support**: Integrates `WindowInsetsCompat` for modern Android system bar inset padding.

---

## 📸 Screenshots & Output Execution

Below are the execution screenshots of the app running on Pixel 3a Emulator demonstrating selection of different items:

| 1. Item Selected: "Java" | 2. Item Selected: "Kotlin" | 3. Item Selected: "Python" |
| :----------------------: | :------------------------: | :------------------------: |
| ![Java Selected](screenshots/screenshot1_java.png) | ![Kotlin Selected](screenshots/screenshot2_kotlin.png) | ![Python Selected](screenshots/screenshot3_python.png) |

---

## 🛠️ Project Structure

```text
exp3/
├── app/
│   ├── src/
│   │   └── main/
│   │       ├── java/com/example/exp3/
│   │       │   ├── MainActivity.kt        # Hosts fragment containers & implements OnItemSelectedListener
│   │       │   ├── ListFragment.kt        # Renders ListView & triggers callback on item selection
│   │       │   └── DetailFragment.kt      # Displays details passed via Fragment bundle arguments
│   │       └── res/
│   │           └── layout/
│   │               ├── activity_main.xml    # Master container layout (listContainer & detailContainer)
│   │               ├── fragment_list.xml    # ListView component definition
│   │               └── fragment_detail.xml  # TextView component displaying selected details
├── screenshots/
│   ├── screenshot1_java.png
│   ├── screenshot2_kotlin.png
│   └── screenshot3_python.png
├── README.md
├── build.gradle.kts
└── settings.gradle.kts
```

---

## ⚙️ Detailed Code Components Breakdown

### 1. `MainActivity.kt`
- Serves as the host activity for both fragments.
- Implements `ListFragment.OnItemSelectedListener`.
- On initial launch (`savedInstanceState == null`), replaces `R.id.listContainer` with `ListFragment`.
- Implements `onItemSelected(item: String)` by creating a new `DetailFragment` via `DetailFragment.newInstance(item)` and committing a `FragmentTransaction` to replace `R.id.detailContainer`.

```kotlin
class MainActivity : AppCompatActivity(), ListFragment.OnItemSelectedListener {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContentView(R.layout.activity_main)

        if (savedInstanceState == null) {
            supportFragmentManager.beginTransaction()
                .replace(R.id.listContainer, ListFragment())
                .commit()
        }
    }

    override fun onItemSelected(item: String) {
        val detailFragment = DetailFragment.newInstance(item)
        supportFragmentManager.beginTransaction()
            .replace(R.id.detailContainer, detailFragment)
            .commit()
    }
}
```

### 2. `ListFragment.kt`
- Holds a predefined array of technology strings: `["Android", "Java", "Python", "Kotlin", "Flutter"]`.
- Defines interface `OnItemSelectedListener`.
- Binds listener during `onAttach(context: Context)` by casting context to `OnItemSelectedListener`.
- Sets up an `ArrayAdapter` on `ListView` and calls `listener.onItemSelected(item)` when an item is tapped.

```kotlin
class ListFragment : Fragment() {
    private lateinit var listener: OnItemSelectedListener
    private val items = arrayOf("Android", "Java", "Python", "Kotlin", "Flutter")

    interface OnItemSelectedListener {
        fun onItemSelected(item: String)
    }

    override fun onAttach(context: Context) {
        super.onAttach(context)
        listener = context as OnItemSelectedListener
    }

    override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?): View {
        val view = inflater.inflate(R.layout.fragment_list, container, false)
        val listView = view.findViewById<ListView>(R.id.listView)
        val adapter = ArrayAdapter(requireContext(), android.R.layout.simple_list_item_1, items)
        listView.adapter = adapter
        listView.setOnItemClickListener { _, _, position, _ ->
            listener.onItemSelected(items[position])
        }
        return view
    }
}
```

### 3. `DetailFragment.kt`
- Provides factory method `newInstance(item: String)` to safely bundle parameters into fragment arguments.
- Reads `item` parameter from arguments in `onCreate()`.
- Updates `txtDetails` `TextView` in `onCreateView()` to display `"Selected Item:\n\n$item"`.

```kotlin
class DetailFragment : Fragment() {
    private var item: String? = null

    companion object {
        fun newInstance(item: String): DetailFragment {
            val fragment = DetailFragment()
            val bundle = Bundle()
            bundle.putString("item", item)
            fragment.arguments = bundle
            return fragment
        }
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        item = arguments?.getString("item")
    }

    override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?): View {
        val view = inflater.inflate(R.layout.fragment_detail, container, false)
        val textView = view.findViewById<TextView>(R.id.txtDetails)
        textView.text = "Selected Item:\n\n$item"
        return view
    }
}
```

---

## 🧪 Test Cases & Verification Matrix

| Test Case ID | Test Scenario | Action / Input | Expected Result | Status |
| :---: | :--- | :--- | :--- | :---: |
| **TC01** | Initial Application Launch | Launch App (`savedInstanceState == null`) | `ListFragment` loaded in `listContainer` displaying items (`Android`, `Java`, `Python`, `Kotlin`, `Flutter`) | **PASSED** |
| **TC02** | Select Item "Java" | Click on "Java" list item | Callback `onItemSelected("Java")` fires; `DetailFragment` renders `"Selected Item:\n\nJava"` in detail container | **PASSED** |
| **TC03** | Select Item "Kotlin" | Click on "Kotlin" list item | Callback `onItemSelected("Kotlin")` fires; `DetailFragment` renders `"Selected Item:\n\nKotlin"` in detail container | **PASSED** |
| **TC04** | Select Item "Python" | Click on "Python" list item | Callback `onItemSelected("Python")` fires; `DetailFragment` renders `"Selected Item:\n\nPython"` in detail container | **PASSED** |
| **TC05** | Select Item "Android" | Click on "Android" list item | Callback `onItemSelected("Android")` fires; `DetailFragment` renders `"Selected Item:\n\nAndroid"` in detail container | **PASSED** |

---

## 🚀 How to Run the Project

1. **Clone the Repository**:
   ```bash
   git clone -b exp3 https://github.com/faheem269056/MAD_EXP_1.git
   cd MAD_EXP_1
   ```

2. **Open in Android Studio**:
   - Open Android Studio, click **File > Open**, and select the project directory.

3. **Build & Run**:
   - Connect an Android device or start an emulator (e.g. Pixel 3a API 34).
   - Press **Run** (`Shift + F10` / `Control + R`).

---

## 🎯 Conclusion
Experiment 3 was successfully implemented using Kotlin, Android Jetpack Fragments, dynamic Fragment transactions, and decoupled interface callbacks to deliver a robust Master-Detail user interface.
