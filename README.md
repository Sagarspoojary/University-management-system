# University Management System

A comprehensive desktop application designed to streamline the administration and management of a university's day-to-day operations. Built using Java Swing for the graphical user interface (GUI) and MySQL for database persistence.

---

## 🚀 Features

The system offers distinct workflows for administrators, teachers, and students, covering:

### 1. Authentication & Navigation
- **Splash Screen**: A clean, animated intro window (`Splash.java`).
- **Secure Login**: Secure access control for authenticated users (`Login.java`).
- **Main Dashboard**: The central hub (`main_class.java`) providing navigation to all features.

### 2. Student Management
- **Add Student**: Insert new student records including personal details, course, and roll number (`AddStudent.java`).
- **Update Student**: Edit existing student records (`updateStudent.java`).
- **View Student Details**: Search, view, and filter student records in a structured table layout (`StudentDetails.java`).

### 3. Faculty (Teacher) Management
- **Add Faculty**: Add new teachers with their respective department, education, and contact details (`AddFaculty.java`).
- **Update Faculty**: Edit details of existing faculty members (`UpdateTeacher.java`).
- **View Faculty Details**: Tabular view of all teachers' records (`TeacherDetails.java`).

### 4. Leave Management
- **Apply for Leave**: Apply for leaves for students (`StudentLeave.java`) and teachers (`TeacherLeave.java`).
- **Leave Logs**: View history and details of leaves submitted (`StudentLeaveDetails.java` & `TeacherLeaveDetails.java`).

### 5. Academic & Examinations
- **Enter Marks**: Directly input academic marks for students (`EnterMarks.java`).
- **Examination Details**: Search and select roll numbers to view exam-related info (`ExaminationDetails.java`).
- **Marksheet**: Retrieve and view detailed student grade-sheets (`Marks.java`).

### 6. Fee Management
- **Fee Structure**: View standard cost breakdown for different courses (`FreeStructure.java`).
- **Fee Payment Form**: Submit fees and track payments for students (`StudentFeeForm.java`).

---

## 🛠️ Technology Stack

- **Core Programming Language**: Java (JDK 8 or above)
- **GUI Framework**: Java Swing & AWT (Abstract Window Toolkit)
- **Database**: MySQL Server
- **Database Driver**: MySQL Connector/J (`com.mysql.cj.jdbc.Driver`)

---

## 📦 Database Setup

To run this application, a MySQL database is required. 

1. Ensure MySQL Server is running locally.
2. Create a database named `universitymanagement`:
   ```sql
   CREATE DATABASE universitymanagement;
   USE universitymanagement;
   ```
3. Update connection credentials in [Conn.java](file:///Users/sagars/Documents/university%20management%20system/src/university/management/system/Conn.java) if your local MySQL configuration uses a different username/password (default is `root` / `root`).

---

## 🏃 Getting Started

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/Sagarspoojary/University-management-system.git
   ```
2. **Import the Project**: Open the folder in IntelliJ IDEA, Eclipse, or your preferred Java IDE.
3. **Configure Database**: Make sure the JDBC Driver is added to your project dependencies/classpath.
4. **Run**: Run `Splash.java` or `main_class.java` to start the application.
