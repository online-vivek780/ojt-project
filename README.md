Smart Attendance Tracker

Project Overview

Smart Attendance Tracker is a menu-driven Java application designed to manage student details and attendance records. It includes a Teacher Login System to ensure that only authorized teachers can mark attendance.

Features

- Teacher Login and Logout
- Add Student Details
- View All Students
- Search Student by Roll Number
- Delete Student Details
- Mark Attendance (Present/Absent)
- View Attendance Records
- Calculate Attendance Percentage
- Prevent Duplicate Student Roll Numbers

Technologies Used

- Java
- Java Collections Framework
- Scanner Class
- Object-Oriented Programming (OOP)

Java Concepts Used

- Classes and Objects
- Constructors
- Methods
- Encapsulation basics
- Static Members
- Conditional Statements
- Loops
- Switch Statement
- Collections:
  - Vector
  - HashSet
  - HashMap
  - ArrayList

Project Structure

SmartAttendanceTracker/
│
├── StudentInfo.java
├── Teacher.java
├── smartattendance.java
└── README.md

Teacher Login Details

The project includes two sample teacher accounts:

Teacher ID| Password
T101| teach123
T102| amit123

How to Run

1. Install Java JDK.
2. Open the project in Eclipse or any Java IDE.
3. Keep all three Java files in the same package ("com.First").
4. Run "smartattendance.java".
5. Select an option from the menu.
6. Login as a teacher before marking attendance.

Attendance Calculation

Attendance percentage is calculated using:

Attendance Percentage =
(Present Days / Total Attendance) * 100

Limitations

- Data is stored temporarily in memory.
- Records are lost when the application closes.
- The application uses a console-based interface.
- Teacher passwords are stored directly in the program for demonstration purposes.

Future Improvements

- Add database connectivity.
- Store attendance with dates.
- Develop a graphical user interface.
- Add stronger password security.
- Generate attendance reports.

Author

Developed as a Java academic project.

License

This project is created for educational purposes.
