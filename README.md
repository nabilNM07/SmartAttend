# SmartAttend — Digital Attendance System

**SmartAttend** is a C++ console-based attendance management system designed for teachers to manage student rosters, record daily attendance, edit past sessions, and generate statistical attendance reports.

---

## Features

* **Teacher Authentication:** Secure login portal with a 3-attempt lockout limit.
* **Student Management:** Register, view section-wise rosters, search by ID, update details, and delete student records with duplicate ID prevention.
* **Section-Wise Attendance:** Record attendance (`Present`, `Absent`, or `Late`) by section and date (`YYYY-MM-DD`) with built-in leap-year date validation and duplicate session checks.
* **Edit Past Records:** Modify a student's attendance status for any previously recorded class session.
* **Comprehensive Reports & Analytics:**
  * **Section Attendance Sheet:** Date-wise grid view (`P`, `A`, `L`, `-`) for an entire section.
  * **Individual Student Report:** Complete attendance history and statistics for a single student.
  * **Late Conversion & Low Attendance Alerts:** Automatically adjusts late arrivals into effective present/absent counts and flags students falling below the **75%** attendance threshold.
* **Persistent Storage:** Automatically saves and loads student and attendance records using pipe-delimited (`|`) text files.

---

## Project Structure

```text
SmartAttend/
├── data/
│   ├── students.txt         # Auto-generated student database
│   └── attendance.txt       # Auto-generated attendance logs
├── screenshots/             # Folder for terminal screenshots
├── Attendance.h
├── Attendance.cpp
├── FileManager.h
├── FileManager.cpp
├── Login.h
├── Login.cpp
├── Student.h
├── Student.cpp
├── main.cpp
└── README.md
```

---

## Compilation & Execution

Open your terminal in the project's root directory and run the following commands to compile and launch the application:

### Windows (PowerShell / Command Prompt)
```bash
g++ -std=c++17 -Wall -Wextra main.cpp Login.cpp Student.cpp Attendance.cpp FileManager.cpp -o SmartAttend.exe
.\SmartAttend.exe
```

---

## Default Login Credentials

Use the following credentials to access the system upon startup:

* **Username:** `admin`
* **Password:** `admin123`

---

## Screenshots

### Teacher Login & Main Menu
![Main Menu](screenshots/main-menu.png)

### Attendance Report & Statistics
![Attendance Report](screenshots/attendance-report.png)
