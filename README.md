# Student Attendance Management System

A web-based attendance management system for tracking student attendance across different courses and sessions.

## Features

- Faculty login/authentication system
- Session-based access control
- Multiple session support (Spring/Autumn semesters)
- Course management for faculty members
- Student attendance tracking by date
- Attendance reports generation
- Responsive design that works on desktop and mobile

## Technology Stack

- Frontend: HTML5, CSS3, JavaScript, jQuery
- Backend: PHP
- Database: MySQL with PDO
- Session Management: PHP Sessions

## Project Structure

```
├── ajaxhandler/           # AJAX request handlers
├── css/                   # Stylesheets
├── database/             # Database related PHP files
├── js/                   # JavaScript files
├── attendance.php        # Main attendance page
└── login.php            # Login page
```

## Database Schema

The system uses the following tables:

- student_details - Student information
- course_details - Course information  
- faculty_details - Faculty information
- session_details - Academic session records
- course_registration - Student course enrollments
- course_allotment - Faculty course assignments
- attendance_details - Daily attendance records

## Setup Instructions

1. Create a MySQL database named `attendance_db`
2. Import the database schema using `database/createtables.php`
3. Configure database connection in `database/database.php`
4. Place the project files in your web server directory
5. Access the application through the login page

## Default Login Credentials

```
Username: rcb
Password: 123
```

## Features

### Login System
- Secure authentication for faculty members
- Session management
- Error handling and validation

### Attendance Management 
- Select academic session
- View assigned courses
- Mark student attendance by date
- Update existing attendance records
- Generate attendance reports

### UI Features
- Responsive design
- Interactive course cards
- Dynamic student list loading
- Present/Absent status indicators
- Date selection for attendance