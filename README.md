# 🎓 Student Management System
### Python Course Design Project | V10.0

---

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
---

# Peppa Pig Design

## Introduction

This is my second Python project. In this project, I used Python Turtle to draw Peppa Pig. I used different functions, shapes and colors to draw the different parts of the character.

## Screenshot

![Peppa Pig](Screenshot%202026-12-30%20at%2005.48.13.png)

## Tools I used

- Python
- Turtle
- VS Code

## What I did

- Drew the head
- Drew the ears
- Drew the eyes
- Drew the nose
- Drew the mouth
- Drew the body
- Drew the hands and feet
- Drew the tail
- Added different colors

## Python knowledge I used

- Functions
- Variables
- Loops
- Coordinates
- Colors

## How to run the code

Open the Python file in VS Code and run it using:

```bash
python3 draw-peppa-pig.py
```

## My Python code

[Click here to see my Peppa Pig code](./draw-peppa-pig.py)

## What I learned

From this project, I learned how to use Python Turtle to draw pictures and how to use functions to organize my code.

## Student information

Name: Song Yi Ran

Course: Python Programming

School: Xinyu University
---

# Timer Design

## Introduction

This is another Python project. In this project, I used Python Turtle and the time module to make a digital clock. The clock shows the current hour, minute and second using different colors.

## Screenshot

![Timer Result](timer-result.png)

## Tools I used

- Python
- Turtle
- Time module
- VS Code

## What I did

- Drew the numbers
- Drew the digital clock
- Added different colors
- Displayed the current time
- Made the clock update every second

## Python knowledge I used

- Functions
- Variables
- For loop
- While loop
- If and else statements
- Lists
- Time module
- Coordinates
- Colors

## How to run the code

Open the Python file in VS Code and run:

```bash
python3 timer.py
```

## My Python code

[Click here to see my timer code](./timer.py)

## What I learned

From this project, I learned how to use Python Turtle to draw numbers and how to use the time module to display the current time. I also practiced using functions and loops.

## Student information

Name: Song Yi Ran

Course: Python Programming

School: Xinyu University
