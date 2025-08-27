# Library Management System
A desktop-based application built with C#, WinForms, MS SQL Server, and ADO.NET for managing library operations such as book records, student records, and role-based access for admins and students.

# Features
1. Admin Module
2. Admin login authentication
3. Add new books and students
4. Update student details
5. Search students to update info
6. Remove books and students
7. View and manage all records

# Student Module
1. Student login authentication
2. Student home page with simple navigation
3. View available books in the library

# Tech Stack
1. Frontend: C# WinForms
2. Backend: MS SQL Server
3. Database Connectivity: ADO.NET
4. UI Tools: DataGridView, ComboBox, PictureBox

# Database Design
1. Books Table – Stores book details (BookID, Title, Author, Quantity, etc.)
2. Students Table – Stores student details (StudentID, Name, Email, etc.)
3. Admins Table – Stores admin credentials and roles
  Relationships are maintained using Primary Keys and Foreign Keys for data integrity.

# Key Functionalities
1. CRUD operations (Create, Read, Update, Delete) for books and students
2. Role-based access control for Admin and Student
3. Data validation using C# input checks and SQL constraints
4. Database operations implemented using SQL queries with ADO.NET

# How to Run the Project
1. Clone this repository: git clone https://github.com/yourusername/library-management-system.git
2. Open the solution in Visual Studio
3. Restore the SQL database using the provided .sql file
4. Update the connection string in App.config with your SQL Server credentials
5. Build and run the project

# Learning Outcomes
1. Implemented role-based access in a real-world system
2. Designed and managed SQL database schema
3. Gained experience in WinForms UI development
4. Hands-on practice with ADO.NET for secure database connectivity

# Future Enhancements
1. Add book issue/return functionality
2. Generate reports (issued books, late returns)
3. Implement fine calculation system
4. Extend as a web application using ASP.NET
