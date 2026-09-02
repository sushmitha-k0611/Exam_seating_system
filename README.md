
# Exam Seating Arrangement System

An intelligent **Exam Seating Arrangement System** that automatically allocates students to examination halls while considering hall capacity, department/subject constraints, and efficient seat utilization.

The system provides a web-based interface for administrators and staff to manage students, departments, examinations, halls, seating allocations, notifications, and generated seating reports.

## Features

* **Student Management** – Add, update, delete, and manage student information.
* **Department Management** – Manage departments and student groups.
* **Exam Management** – Create and manage examinations and exam schedules.
* **Exam Hall Management** – Configure halls, seating capacity, and available seats.
* **Automatic Seat Allocation** – Generate optimized seating arrangements automatically.
* **Department Mixing** – Reduce the possibility of students from the same department sitting next to each other.
* **Seat Allocation Management** – View and manage generated seating arrangements.
* **Dashboard** – View examination, student, hall, and allocation statistics.
* **Email Notifications** – Send examination and seating notifications to students.
* **WhatsApp Notifications** – Support WhatsApp notifications through Twilio.
* **Google OAuth Login** – Allow users to authenticate using Google.
* **PDF Generation** – Generate and download seating arrangement reports.
* **Authentication & Authorization** – Secure access to the application using Spring Security.
* **Responsive Frontend** – Web interface for managing the entire examination seating process.

## Technology Stack

### Backend

* Java
* Spring Boot
* Spring Security
* Spring Data JPA
* Hibernate
* Maven

### Frontend

* React
* Vite
* JavaScript / TypeScript
* HTML
* CSS

### Database

* MySQL

### APIs & Services

* Google OAuth 2.0
* Gmail SMTP
* Twilio WhatsApp API

### Tools

* Git
* GitHub
* IntelliJ IDEA / Spring Tool Suite
* MySQL Workbench
* VS Code

## System Architecture

```text
                  ┌───────────────────────┐
                  │       Frontend        │
                  │   React + Vite        │
                  └───────────┬───────────┘
                              │
                              │ REST API
                              ▼
                  ┌───────────────────────┐
                  │       Backend         │
                  │      Spring Boot      │
                  ├───────────────────────┤
                  │ Controllers           │
                  │ Services              │
                  │ Repositories          │
                  │ Spring Security       │
                  │ Allocation Algorithm  │
                  └───────────┬───────────┘
                              │
                              ▼
                  ┌───────────────────────┐
                  │        MySQL          │
                  │       Database        │
                  └───────────────────────┘
                              │
                ┌─────────────┴─────────────┐
                ▼                           ▼
        ┌───────────────┐          ┌────────────────┐
        │ Gmail / SMTP  │          │ Twilio WhatsApp│
        └───────────────┘          └────────────────┘
```

## Project Structure

```text
exam-seating-system/
│
├── backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   │   └── com/college/exam/seating/system/
│   │   │   │       ├── config/
│   │   │   │       ├── controller/
│   │   │   │       ├── dto/
│   │   │   │       ├── entity/
│   │   │   │       ├── repository/
│   │   │   │       ├── scheduler/
│   │   │   │       ├── service/
│   │   │   │       └── util/
│   │   │   └── resources/
│   │   │       ├── application.properties
│   │   │       └── static/
│   │   └── test/
│   ├── pom.xml
│   └── mvnw
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── ...
│
├── .gitignore
└── README.md
```

## Main Modules

### 1. Authentication

The system provides secure authentication and authorization using Spring Security.

Supported authentication mechanisms include:

* Username/password login
* Google OAuth 2.0
* Role-based access control

### 2. Student Management

Administrators can manage student details including:

* Student name
* Register number
* Department
* Year
* Email
* Examination information

### 3. Examination Management

The exam module allows administrators to:

* Create examinations
* Set examination dates
* Configure examination sessions
* Associate students with examinations

### 4. Exam Hall Management

Administrators can configure:

* Hall number
* Hall capacity
* Number of rows
* Number of columns
* Available seating positions

### 5. Automatic Allocation

The allocation service generates seating arrangements based on configured constraints.

The allocation process considers:

```text
Student Data
     ↓
Exam Details
     ↓
Available Exam Halls
     ↓
Hall Capacity Validation
     ↓
Department / Subject Constraints
     ↓
Seat Allocation Algorithm
     ↓
Generated Seating Arrangement
```

The objective is to generate an organized arrangement while efficiently utilizing available seats and reducing undesirable student adjacency.

### 6. Notifications

The application supports:

* Email notifications
* WhatsApp notifications
* Automated notification scheduling

### 7. PDF Reports

Generated seating arrangements can be exported as PDF documents for:

* Examination halls
* Student seating information
* Allocation reports
* Administrative records

## Database

The application uses **MySQL** as its relational database.

Example database:

```sql
CREATE DATABASE exam_seating_system;
```

Configure the database connection through environment variables or local configuration.

> **Security:** Never commit database passwords, OAuth secrets, SMTP passwords, or Twilio credentials to GitHub.

## Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Build the project:

```bash
mvn clean install
```

Run the application:

```bash
mvn spring-boot:run
```

Or on Windows:

```bash
mvnw.cmd spring-boot:run
```

The backend runs by default on:

```text
http://localhost:8080
```

## Frontend Setup

Navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

The frontend will normally be available at:

```text
http://localhost:5173
```

## Configuration

For local development, keep sensitive configuration outside version control.

Example:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/exam_seating_system
spring.datasource.username=root
spring.datasource.password=${DB_PASSWORD}

spring.mail.username=${MAIL_USERNAME}
spring.mail.password=${MAIL_PASSWORD}

spring.security.oauth2.client.registration.google.client-id=${GOOGLE_CLIENT_ID}
spring.security.oauth2.client.registration.google.client-secret=${GOOGLE_CLIENT_SECRET}

twilio.account.sid=${TWILIO_ACCOUNT_SID}
twilio.auth.token=${TWILIO_AUTH_TOKEN}
```

Create the required environment variables locally before starting the backend.

## API Overview

The backend provides REST APIs for modules such as:

```text
/api/auth
/api/students
/api/departments
/api/exams
/api/exam-halls
/api/seats
/api/allocations
/api/dashboard
/api/notifications
/api/email
/api/pdf
```

The exact endpoints may vary depending on the current implementation.

## Future Enhancements

* AI-based seating optimization
* Advanced conflict detection
* QR-based student verification
* Mobile application
* Real-time examination monitoring
* Analytics dashboard
* Multi-college support
* Cloud deployment
* Automated timetable integration

## Use Cases

This system can be used by:

* Colleges
* Universities
* Schools
* Examination departments
* Academic institutions
* Training and certification centers

## Benefits

* Reduces manual seating arrangement work
* Minimizes human allocation errors
* Saves administrative time
* Improves examination hall utilization
* Provides centralized student and exam management
* Simplifies report generation
* Supports automated notifications
* Improves examination administration

## Author

**Sushmitha K**

AI & Data Science / Computer Science Student

GitHub: [@sushmitha-k0611](https://github.com/sushmitha-k0611)

## License

This project is developed for educational and academic purposes.
