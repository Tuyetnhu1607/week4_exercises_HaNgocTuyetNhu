# Week 4 Flutter Exercises

This repository contains all exercises for **Week 4** of Flutter development, including ListView, GridView, SharedPreferences, asynchronous programming, and isolate exercises.

---

## 1. List View Exercise

**Objective:** Create a scrollable list of contacts with a placeholder avatar for each contact.

**Implementation:**
- Used `ListView.builder` to create a dynamic, scrollable list.
- Each item includes a `CircleAvatar` with the first letter of the contact name.
- Sample data: 20 contacts (`Contact 1`, `Contact 2`, ..., `Contact 20`).


---

## 2. Grid View Exercise

**Objective:** Display a gallery of 12 items using both GridView types.

### Section 1: GridView.count()
- Columns: 3
- Row spacing: 8
- Column spacing: 8
- Aspect ratio: 1
- Title: "Fixed Column Grid"
- Each grid item:
  - Colored container with rounded corners
  - Centered icon
  - Label text below the icon

### Section 2: GridView.extent()
- Max cross-axis extent: 150
- Row spacing: 10
- Column spacing: 10
- Aspect ratio: 0.8
- Title: "Responsive Grid"
- Each grid item:
  - Colored container with rounded corners
  - Centered icon
  - Label text below the icon


---

## 3. Shared Preferences Exercise

**Objective:** Save and retrieve user data using SharedPreferences.

**Features:**
- TextFields for `name`, `age`, and `email`.
- Buttons:
  - **Save Name**: Saves data to SharedPreferences
  - **Show Name**: Displays saved data
  - **Clear**: Removes saved data
- Proper handling when no data is available.
- Displays last saved timestamp.
---

## 4. Asynchronous Programming Exercise

**Objective:** Demonstrate asynchronous operations in Flutter.

**Implementation:**
- Displays `"Loading user..."` initially.
- Waits for 3 seconds using `Future.delayed`.
- Updates the message to `"User loaded successfully!"` after delay.

---

## 5. Isolate Exercises

### Challenge 1: Factorial Calculation
- Calculates factorial of a large number (example: 10,000!).
- Uses `Isolate.spawn` to perform heavy calculation without blocking UI.
- Shows loading indicator during computation.
- Displays result when done.


### Challenge 2: Background Isolate Console Application
- Spawns a background isolate.
- Sends random numbers every second to main isolate.
- Main isolate continuously sums the numbers.
- Stops the isolate gracefully when sum exceeds 100 using `Isolate.exit()`.


---

## How to Run

1. Make sure you have **Flutter SDK** installed.
2. Navigate to project root and get dependencies:

```bash
flutter pub get
````

3. Run the app on emulator or device:

```bash
flutter run
```



## Project Structure

```
lib/
├── main.dart
├── listview_exercise.dart
├── gridview_exercise.dart
├── sharedprefs_exercise.dart
├── async_exercise.dart
└── isolate_factorial_exercise.dart
```



