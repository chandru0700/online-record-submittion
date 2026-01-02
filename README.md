# Record Upload System

A web-based application for managing academic record submissions with separate interfaces for students and faculty.

## Project Overview

Students can view assignments, upload PDF submissions, and track status. Faculty can create assignments, review submissions, update status, and export data.

## Folder Structure

```
├── 📁 data
│   ├── ⚙️ assignments.json
│   ├── ⚙️ faculties.json
│   ├── ⚙️ students.json
│   └── ⚙️ submissions.json
├── 📁 static
│   ├── 📁 css
│   │   └── 🎨 style.css
│   ├── 📁 js
│   │   └── 📄 dashboard.js
│   └── 🖼️ logo 1.jpg
├── 📁 templates
│   ├── 🌐 faculty-dashboard.html
│   ├── 🌐 login.html
│   ├── 🌐 student-dashboard.html
│   └── 🌐 submitted-records.html
├── 📁 uploads
├── 📝 README.md
├── 🐍 app.py
└── 📄 requirements.txt
```

## Tech Stack

- Backend: Flask 3.0.0, Python
- Frontend: HTML, CSS, JavaScript
- Data Storage: JSON files

## Installation

1. Install dependencies:
   ```
   pip install -r requirements.txt
   ```

2. Run the application:
   ```
   python app.py
   ```

3. Access at http://localhost:5000

## Project Files

### Backend
- **app.py**: Flask application with all routes, authentication, file handling, and API endpoints
- **requirements.txt**: Python dependencies (Flask, Werkzeug, python-dotenv)

### Data Files
- **students.json**: Student records (studentID, name, password, section)
- **faculties.json**: Faculty records (facultyID, name, password)
- **assignments.json**: Assignments created by faculty
- **submissions.json**: Student file submissions with status tracking

### Frontend
- **login.html**: Split-layout login page with role selection (Student/Faculty)
- **student-dashboard.html**: Assignment list and submission status tracking
- **faculty-dashboard.html**: Create assignments and view submissions
- **submitted-records.html**: Review and manage submissions for an assignment

## Features

### Student Features
- View assigned records with deadlines
- Upload PDF files (max 16MB)
- Track submission status (Pending, Accepted, Rejected)
- Delete own submissions
- Auto-refresh every 5 seconds

### Faculty Features
- Create assignments (all students, by section, or specific students)
- Set deadline date and time
- Accept/reject submissions with remarks
- Download individual files
- Export submissions as CSV
- Delete own assignments

## API Endpoints

### Authentication
- POST /login - User login
- GET /logout - User logout
- GET /api/user/current - Current user info

### Student
- GET /api/student/assignments - Get visible assignments
- GET /api/student/submissions - Get own submissions
- POST /api/student/upload - Upload PDF
- DELETE /api/student/submission/<id> - Delete submission

### Faculty
- GET /api/faculty/assignments - Get created assignments
- GET /api/faculty/students - Get all students
- POST /api/faculty/create-assignment - Create assignment
- DELETE /api/faculty/assignment/<id> - Delete assignment
- GET /api/faculty/submissions/<id> - Get submissions for assignment
- PUT /api/faculty/submission/<id>/status - Update status
- GET /api/faculty/download-submission/<id> - Download file
- GET /api/faculty/submissions/<id>/export - Export as CSV

## Demo Credentials

| Role | ID | Password |
|------|-----|----------|
| Student | CS2024001 | student1 |
| Faculty | F001 | pass123 |

## File Upload

- Format: PDF only
- Max size: 16MB
- Storage: uploads/{studentID}/
- Filename format: YYYYMMDD_HHMMSS_originalname.pdf

## Security Notes

Current implementation uses plain-text passwords (demo only). For production:
- Use bcrypt for password hashing
- Enable HTTPS/SSL
- Add CSRF protection
- Implement rate limiting
- Use environment variables for secrets
- Migrate from JSON to database

## Directory Structure

```
project/
  data/
    - students.json
    - faculties.json
    - assignments.json
    - submissions.json
  uploads/
    - {studentID}/
  templates/
    - login.html
    - student-dashboard.html
    - faculty-dashboard.html
    - submitted-records.html
  static/
    - logo files
  app.py
  requirements.txt
```

## Browser Support

Chrome, Firefox, Safari, Edge (latest versions), Mobile browsers

## Key Features

- Role-based access control (Student/Faculty)
- Session management
- Responsive design
- Real-time status updates
- CSV export functionality
- Deadline tracking and notifications
- Secure file handling