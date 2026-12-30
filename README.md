# 🎓 Student Management System
### Python Course Design Project | V10.0

---

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Type](https://img.shields.io/badge/Project-Student%20Management-green)
![Level](https://img.shields.io/badge/Level-Beginner-orange)

## 📌 01. Project Overview

The Student Management System is a simple, menu-driven application developed using Python.

This project demonstrates how Python can be used to manage student records efficiently. Users can add, delete, modify, and display student information through an interactive command-line interface.

The system is designed to practice fundamental Python programming concepts and data structures.

---

## ✨ 02. Main Features

| No. | Feature | Description |
|:---:|---|---|
| 01 | ➕ Add Student | Add a student's name, gender, and phone number. |
| 02 | 🗑️ Delete Student | Delete a student using their ID number. |
| 03 | ✏️ Edit Student | Update existing student information. |
| 04 | 📋 Display Students | View all stored student records. |
| 05 | 🚪 Exit System | Exit the program with confirmation. |

---

## 🛠️ 03. Technologies Used

| Technology | Purpose |
|---|---|
| Python 3 | Main programming language |
| VS Code | Code editor |
| GitHub | Project hosting and version control |
| List | Store student records |
| Dictionary | Store individual student information |

**Additional libraries:** Not required.

---

## 📂 04. Project Structure

```text
python-course-design/
│
├── README.md
│   └── Project documentation
│
└── student_management_information.py
    └── Python source code
```

---

## ⚙️ 05. System Functions

The program is divided into six main functions to make the code organized and easy to understand.

| Function | Responsibility |
|---|---|
| `print_menu()` | Displays the system menu. |
| `add_stu_info()` | Adds new student information. |
| `del_stu_info()` | Deletes a selected student. |
| `modify_stu_info()` | Updates student information. |
| `show_stu_info()` | Displays all student records. |
| `main()` | Controls the main program and menu. |

---

## 🗃️ 06. Data Structure

The system uses a list to store all student records and dictionaries to store individual information.

### Example of a student record

```python
student = {
    "name": "Song Yi Ran",
    "sex": "F",
    "phone": "123456789"
}
```

Each student record contains:

- **Name:** Student's name
- **Sex:** Student's gender
- **Phone:** Student's phone number

---

## 🖥️ 07. System Interface

### Main Menu

```text
==============================
Student Management System V10.0
1. Add Student Information
2. Delete Student Information
3. Edit Student Information
4. Query all student information
0. Exit the system
==============================
Please enter the number corresponding to the function:
```

### Example: Adding a Student

```text
Please enter the number corresponding to the function: 1

Please enter the new students name: Song Yi Ran
Please enter the new students gender: F
Please enter the new student phone number: 123456789

Added successfully!
```

### Example: Displaying Students

```text
Student information is as follows:
==============================
No.   Name          Gender   Phone Number
1     Song Yi Ran   F        123456789
```

---

## 🚀 08. How to Run the Project

### Requirements

- Python 3
- A code editor or terminal

### Steps

**Step 1:** Download or clone this repository.

**Step 2:** Open the project folder.

**Step 3:** Open the terminal and enter:

```bash
python3 student_management_information.py
```

**Step 4:** Select a number from the menu.

| Input | Operation |
|:---:|---|
| `1` | Add student |
| `2` | Delete student |
| `3` | Modify student |
| `4` | Display students |
| `0` | Exit |

---

## 📚 09. Python Knowledge Applied

This project combines the following Python concepts:

- Variables
- Lists and dictionaries
- Functions
- Conditional statements (`if`, `elif`, `else`)
- Loops (`while` and `for`)
- User input (`input()`)
- String formatting
- List operations
- Function calls
- Basic program control

---

## 💡 10. Project Limitations

The current version stores information temporarily while the program is running.

Possible future improvements include:

- Permanent data storage
- Student ID validation
- Duplicate record checking
- Search functionality
- Improved error handling

---

## 👩‍💻 11. Author Information

| Information | Details |
|---|---|
| Chinese Name | 宋伊热 |
| English Name | Bamlak tadese|
| Major | Computer Science and Technology |
| University | Xinyu University |
| Project | Python Course Design |
| Programming Language | Python |

---

## 📝 12. Conclusion

This Student Management System demonstrates the practical application of basic Python programming knowledge.

Through this project, I practiced using functions, loops, conditional statements, lists and dictionaries to develop a simple interactive management system.

---

<div align="center">

**Student Management System V10.0**

Python Course Design Project

*Designed and developed for educational purposes.*

</div>
---

# 🐷 Peppa Pig Drawing

## Python Turtle Graphics

This project uses Python Turtle Graphics to draw Peppa Pig.

### Source Code

[View Peppa Pig Python Code](draw-peppa-pig.py)

### Drawing Result

![Peppa Pig Drawing](Screenshot%202026-12-30%20at%2005.48.13.png)

### How to Run

```bash
python3 draw-peppa-pig.py
---

# Peppa Pig Python Design

![Python](https://img.shields.io/badge/Python-3-blue)
![Turtle](https://img.shields.io/badge/Library-Turtle-green)
![Project](https://img.shields.io/badge/Project-Python%20Design-pink)

## 📌 Project Introduction

This project uses Python and the Turtle graphics library to draw the cartoon character Peppa Pig. It demonstrates how Python programming can be used to create colorful graphical designs using basic shapes, coordinates, colors and functions.

## 🖼️ Project Preview

![Peppa Pig Design](Screenshot%202026-12-30%20at%2005.48.13.png)

## ✨ Main Features

| Feature | Description |
|---|---|
| Head | Draws Peppa Pig's head |
| Ears | Draws the two ears |
| Eyes | Creates the eyes |
| Nose | Draws the nose and nostrils |
| Mouth | Creates a smiling mouth |
| Cheek | Adds a pink cheek |
| Body | Draws the red dress |
| Hands | Draws both hands |
| Feet | Draws the legs and shoes |
| Tail | Creates the tail |
| Colors | Uses different colors for each part |

## 🛠️ Technologies Used

- Python 3
- Turtle graphics library
- VS Code
- GitHub

## 📚 Python Concepts Used

- Functions
- Variables
- Coordinates
- Loops
- Conditional statements
- RGB colors
- Function calls
- Modular programming

## ▶️ How to Run

1. Download the Python file.
2. Open it in VS Code.
3. Make sure Python is installed.
4. Run the following command:

```bash
python3 draw-peppa-pig.py
```

## 📂 Project File

[Click here to view the complete Python code](draw-peppa-pig.py)

## 🎯 Learning Objectives

- Understand Python Turtle graphics.
- Learn how to draw shapes using coordinates.
- Practice using functions.
- Understand how to organize Python code.
- Create graphical designs using programming.

## 👩‍💻 Author

- **Name:** Song Yi Ran
- **Course:** Python Programming
- **University:** Xinyu University

## 📝 Conclusion

This project demonstrates how Python can be used not only for calculations and data processing but also for creative graphical design. It combines programming knowledge with creativity to produce a colorful cartoon character.
