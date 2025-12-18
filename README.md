# Reminders, Events, and Goals Tracker Application

## 📌 Project Overview
The **Reminders, Events, and Goals Tracker** is a JavaFX desktop application designed to help users organize their personal life. It provides a centralized interface to manage three distinct categories of tasks: **Reminders**, **Events**, and **Goals**. The application features a persistent storage system using text files, allowing users to save, group, and retrieve their data across sessions.

## 🚀 Key Features

### 1. Task Management
The application supports three specific item types, each with unique attributes:
* **Reminders**: Track tasks with a Title, Due Date, and Description.
* **Events**: Track occurrences with a Title, Location, Date, and Description.
* **Goals**: Track objectives with a Title, Due Date, and Description.

### 2. Grouping System
Users can organize items into custom groups (e.g., "School", "Work", "Personal") to keep related tasks together.
* **Create Groups**: Functionality to generate new named groups for Reminders, Events, or Goals.
* **Add to Group**: Items can be saved directly into specific groups.
* **View Groups**: Users can filter the list view by selecting a specific group.

### 3. Data Persistence
The application uses a file-based storage system to ensure data is preserved:
* **Main Records**: Data is stored in `reminderInfo.txt`, `eventInfo.txt`, and `goalInfo.txt`.
* **Group Records**: Custom groups (e.g., `School.txt`, `Family.txt`) are created dynamically to store grouped items separately.
* **Group Indices**: Files like `reminderGroups.txt` track the list of existing groups.

## 🛠️ Technical Stack
* **Language**: Java
* **GUI Framework**: JavaFX (FXML)
* **Testing**: JUnit (for Unit Testing)
* **IDE Support**: IntelliJ IDEA (suggested by `.iml` file)

## 📂 Project Structure

| File | Description |
| :--- | :--- |
| `Main.java` | Application entry point; sets up the JavaFX Stage and Scene. |
| `Controller.java` | Handles all UI logic, event handling, file I/O operations, and interaction between the View and Models. |
| `Reminder.java` | Model class for Reminder objects. |
| `Event.java` | Model class for Event objects. |
| `Goal.java` | Model class for Goal objects. |
| `ControllerTest.java` | Unit tests ensuring the integrity of getters and setters for the model classes. |

## ✅ Testing
The project includes a JUnit test suite, `ControllerTest.java`, which verifies the data integrity of the model classes.
* **Tests Covered**: Constructor initialization, Getters, and Setters for Reminders, Events, and Goals.

## 📖 How to Run
1.  Ensure you have the Java Development Kit (JDK) and JavaFX SDK installed.
2.  Open the project in an IDE (like IntelliJ IDEA).
3.  Navigate to `src/sample/Main.java`.
4.  Run the `main` method to launch the GUI.
5.  Text files for storage will be automatically created or updated in the project root directory as you add items.
