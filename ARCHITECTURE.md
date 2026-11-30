# Quran Academy LMS — Project Architecture

## 1. Product Overview

Quran Academy LMS is a web-based Learning Management System designed for Quran academies to manage students, teachers, courses, lessons, enrollments, and learning progress in one place.

The system provides separate experiences for administrators, teachers, and students.

## 2. Main Features

- User authentication and role-based access
- Student management
- Teacher management
- Course management
- Lesson management
- Student course enrollment
- Learning progress tracking
- Attendance management
- Admin dashboard
- Student dashboard
- Teacher dashboard
- Responsive web interface

## 3. User Roles

### Admin
- Manage students and teachers
- Create and update courses
- Manage lessons
- Manage enrollments
- View overall academy statistics

### Teacher
- View assigned courses
- Manage lessons
- View enrolled students
- Update student progress
- Mark student attendance

### Student
- View enrolled courses
- Access course lessons
- Track learning progress
- View attendance and course status

## 4. Technology Stack

### Frontend
- React
- TypeScript
- Tailwind CSS

### Backend and Database
- Supabase
- PostgreSQL

### Authentication
- Supabase Authentication

### Version Control
- GitHub

## 5. Data Models

### Users
- id
- name
- email
- role
- created_at

### Students
- id
- user_id
- phone
- enrollment_date

### Teachers
- id
- user_id
- specialization
- joined_at

### Courses
- id
- title
- description
- teacher_id
- created_at

### Lessons
- id
- course_id
- title
- description
- lesson_order
- created_at

### Enrollments
- id
- student_id
- course_id
- enrolled_at
- status

### Progress
- id
- student_id
- lesson_id
- completion_status
- completed_at

### Attendance
- id
- student_id
- course_id
- attendance_date
- status

## 6. API Routes

### Authentication
- POST /api/auth/login
- POST /api/auth/register
- POST /api/auth/logout

### Courses
- GET /api/courses
- POST /api/courses
- GET /api/courses/:id
- PUT /api/courses/:id
- DELETE /api/courses/:id

### Lessons
- GET /api/courses/:courseId/lessons
- POST /api/courses/:courseId/lessons
- PUT /api/lessons/:id
- DELETE /api/lessons/:id

### Enrollments
- GET /api/enrollments
- POST /api/enrollments
- DELETE /api/enrollments/:id

### Progress
- GET /api/students/:studentId/progress
- PUT /api/progress/:id

### Attendance
- GET /api/attendance
- POST /api/attendance
- PUT /api/attendance/:id

## 7. Frontend Screens

### Public Screens
- Landing Page
- Login
- Registration

### Student Screens
- Student Dashboard
- My Courses
- Course Details
- Lessons
- Learning Progress
- Attendance

### Teacher Screens
- Teacher Dashboard
- My Courses
- Students
- Lessons
- Student Progress
- Attendance

### Admin Screens
- Admin Dashboard
- Students Management
- Teachers Management
- Courses Management
- Enrollments
- Reports

## 8. System Architecture

The application follows a client-server architecture.

The React frontend provides the user interface and communicates with the backend services.

Supabase provides authentication, PostgreSQL database services, and secure data access.

The main flow is:

User → React Frontend → Supabase/API → PostgreSQL Database

Role-based access control ensures that users can only access features appropriate to their role.

## 9. Project Folder Structure

```text
quran-academy-lms/
├── src/
│   ├── components/
│   ├── pages/
│   ├── layouts/
│   ├── services/
│   ├── hooks/
│   ├── types/
│   └── utils/
├── public/
├── README.md
└── ARCHITECTURE.md
```
