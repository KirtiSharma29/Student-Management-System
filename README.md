
# 🎓 Student Management System

## 📌 Project Overview

The Student Management System is a full-stack web application developed to simplify and organize student information management in a college environment.

The application is designed to manage student records belonging to two academic departments: Master of Computer Applications (MCA) and Master of Business Administration (MBA).

It provides an interactive dashboard, student record management, course-based filtering, and search functionality through a clean and user-friendly interface.

## 🎯 Objectives

- To simplify student record management.
- To maintain student information in a centralized database.
- To provide easy access to MCA and MBA student records.
- To reduce manual work through digital record management.
- To display student statistics through an interactive dashboard.

## ✨ Features

### 1. Dashboard
- Displays total student count.
- Shows separate MCA and MBA student statistics.
- Provides an overview of departmental activities.
- Displays yearly academic activities and college events.

### 2. Student Management
- Add new student records.
- View all registered students.
- Update existing student information.
- Delete student records.

### 3. Search and Filtering
- Search students by name or email.
- Filter student records based on MCA and MBA courses.

### 4. Database Management
- Stores student information in MySQL.
- Uses Spring Data JPA for database operations.
- Retrieves and updates student records through REST APIs.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| Java | Backend programming |
| Spring Boot | Backend framework |
| Spring Data JPA | Database operations |
| MySQL | Database management |
| HTML5 | Web page structure |
| CSS3 | Styling and layout |
| JavaScript | Frontend functionality |
| Maven | Backend project management |
| VS Code | Development environment |

## 📂 Project Structure

```text
Student-Management-System/
│
├── StudentManagement-Frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── styles/
│   ├── package.json
│   └── index.html
│
├── StudentManagement-Backend/
│   └── student-management/
│       ├── src/
│       │   └── main/
│       │       ├── java/
│       │       └── resources/
│       └── pom.xml
│
└── Database/
    └── student_management.sql
```

## ⚙️ Application Setup

### Prerequisites

Install the following tools:

- Java JDK 17
- Node.js and npm
- MySQL Server 8.0
- MySQL Workbench
- Visual Studio Code

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Frontend Setup

Navigate to the frontend folder:

```bash
cd StudentManagement-Frontend
```

Install dependencies:

```bash
npm install
```

Start the React application:

```bash
npm run dev
```

Frontend runs at:

```text
http://localhost:5173
```

### 3. Backend Setup

Navigate to the Spring Boot project folder:

```bash
cd StudentManagement-Backend/student-management
```

Configure your MySQL database connection in `application.properties` using your local database credentials.

Run the backend:

```bash
.\mvnw.cmd spring-boot:run
```

Backend runs at:

```text
http://localhost:8080
```

### 4. Database Setup

- Open MySQL Workbench.
- Create the `student_management` database.
- Import or execute the SQL script provided in the Database folder.
- Configure the backend database connection.

## 🔗 REST API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/students` | Retrieve all students |
| GET | `/api/students/{id}` | Retrieve student by ID |
| POST | `/api/students` | Add a new student |
| PUT | `/api/students/{id}` | Update student details |
| DELETE | `/api/students/{id}` | Delete a student |

## 🚀 Future Enhancements

- Student attendance management.
- Student performance tracking.
- Role-based authentication.
- Report generation and export.
- Additional academic management features.

## 👩‍💻 Developed By

**Kirti Sharma**

Master of Computer Applications (MCA)

## 📌 Project Status

Developed as a full-stack academic project using React.js, Spring Boot and MySQL.

