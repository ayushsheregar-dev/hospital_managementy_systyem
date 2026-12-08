
# 🏥 CareFlow HMS — Hospital Management System

<p align="center">
  <img src="photos/intro.jpg" alt="CareFlow HMS Introduction" width="100%">
</p>

<p align="center">
  <b>A modern, role-based Hospital Management System built using Spring Boot.</b>
  
</p>

---

## 📖 Introduction

CareFlow HMS is a full-stack Hospital Management System designed to simplify and digitize hospital operations through a centralized web application.

The system provides a unified platform for managing patients, staff, clinical records, hospital beds, billing, and administrative activities. It aims to reduce manual paperwork, improve information accessibility, and streamline day-to-day hospital workflows.

CareFlow HMS integrates a modern user interface with a structured backend architecture to provide an organized and efficient hospital management experience.

---

## 🏥 About the Project

CareFlow HMS is designed around role-based access and hospital workflows, ensuring that different departments can access the functionality relevant to their responsibilities.

The system supports multiple hospital roles:

- **Administrator** – Manages staff, system operations, and administrative activities.
- **Receptionist** – Handles patient registration and reception-related operations.
- **Doctor** – Accesses patient information and manages clinical records.
- **Nurse** – Handles patient care information and ward-related activities.
- **Cashier** – Manages billing and payment-related operations.

The primary objective is to provide a centralized system where hospital information and operations can be managed efficiently.

---

## 🏗️ System Architecture

CareFlow HMS follows a layered architecture that separates the frontend, REST API, business logic, data access, and database responsibilities.

<p align="center">
  <img src="photos/clinical.jpg" alt="CareFlow HMS Architecture and Clinical Interface" width="100%">
</p>

### Architecture Overview

```text
┌──────────────────────────────────────┐
│           User Interface           │
│       React / HTML / CSS / JS      │
└──────────────────┬───────────────────┘
                   │ HTTP Requests
                   ▼
┌──────────────────────────────────────┐
│        REST Controller Layer        │
│          Spring Boot API            │
└──────────────────┬───────────────────┘
                   │
                   ▼
┌──────────────────────────────────────┐
│          Service Layer              │
│     Business Logic & Validation     │
└──────────────────┬───────────────────┘
                   │
                   ▼
┌──────────────────────────────────────┐
│        Repository Layer             │
│       Spring Data JPA               │
└──────────────────┬───────────────────┘
                   │
                   ▼
┌──────────────────────────────────────┐
│            Database                 │
│              MySQL                 │
└──────────────────────────────────────┘
```

### Architectural Components

| Layer | Responsibility |
|---|---|
| Frontend | User interaction, forms, dashboards, navigation and rendering data |
| Controller | Handles HTTP requests and REST API endpoints |
| Service | Business logic, workflow rules and validation |
| Repository | Database operations using Spring Data JPA |
| Entity | Represents database structures and relationships |
| Database | Persistent storage of hospital-related information |

---

## 💻 Application Description

### 1. Patient Management

The patient management module provides functionality for maintaining patient information, viewing patient records, and managing patient-related details.

<p align="center">
  <img src="photos/patient.jpg" alt="CareFlow HMS Patient Management" width="100%">
</p>

**Features:**
- Patient registration and management
- Patient information viewing
- Patient record editing
- Patient search and access
- Centralized patient information

---

### 2. Clinical Management

The clinical module provides doctors and authorized medical staff access to patient clinical information and healthcare-related workflows.

<p align="center">
  <img src="photos/clinical.jpg" alt="CareFlow HMS Clinical Management" width="100%">
</p>

**Features:**
- Patient clinical records
- Medical information management
- Clinical workflow support
- Doctor-related patient management

---

### 3. Bed and Ward Management

The bed management module helps hospital staff monitor and manage bed availability and occupancy.

<p align="center">
  <img src="photos/bed.jpg" alt="CareFlow HMS Bed Management" width="100%">
</p>

**Features:**
- Bed availability monitoring
- Bed status management
- Ward organization
- Occupancy management
- Admission-related bed allocation

---

### 4. Billing and Payments

The billing module provides a centralized interface for handling patient billing and payment activities.

<p align="center">
  <img src="photos/billing.jpg" alt="CareFlow HMS Billing and Payments" width="100%">
</p>

**Features:**
- Bill creation
- Billing information management
- Payment processing workflow
- Billing status tracking

---

### 5. Staff Management

The staff management module provides administrative functionality for managing hospital personnel and their roles.

<p align="center">
  <img src="photos/staff.jpg" alt="CareFlow HMS Staff Management" width="100%">
</p>

**Features:**
- Staff management
- Role-based access organization
- Hospital personnel administration
- Staff information management

---

### 6. Audit and Administration

The administrative module provides tools for system oversight and management activities.

<p align="center">
  <img src="photos/audit.jpg" alt="CareFlow HMS Audit and Administration" width="100%">
</p>

**Features:**
- Administrative dashboard
- System activity oversight
- Management of hospital operations
- Administrative access controls

---

## 🛠️ Tech Stack

### Frontend

| Technology | Purpose |
|---|---|
| React | Component-based UI development |
| Vite | Frontend development server and build tool |
| JavaScript | Frontend application logic |
| HTML5 | Application structure |
| CSS3 | Styling and layouts |
| Bootstrap | UI components and responsive design |

### Backend

| Technology | Purpose |
|---|---|
| Java | Core backend programming language |
| Spring Boot | Backend framework |
| Spring Web | REST API development |
| Spring Data JPA | Database access and ORM |
| Maven | Dependency management and build |

### Database

| Technology | Purpose |
|---|---|
| MySQL | Relational database |
| Hibernate | ORM implementation through JPA |

### Development Tools

- Eclipse IDE
- Git
- GitHub
- Node.js
- npm

---

## ⚙️ Installation and Setup

### Prerequisites

Make sure the following software is installed on your system:

- Java JDK 17 or compatible version required by the project
- Eclipse IDE
- Maven
- Node.js and npm
- MySQL Server
- Git

---

### 1. Clone the Repository

```bash
git clone https://github.com/ayushsheregar-dev/hospital_managementy_systyem.git
```

Navigate to the project directory:

```bash
cd hospital_managementy_systyem
```

---

### 2. Backend Setup

Import the project into Eclipse:

1. Open Eclipse IDE.
2. Select **File → Import**.
3. Select **Existing Maven Projects**.
4. Browse to the cloned project folder.
5. Select the project and click **Finish**.
6. Wait for Maven dependencies to download.

---

### 3. Database Configuration

Create a MySQL database for the application.

```sql
CREATE DATABASE careflow_hms;
```

Configure your database credentials in:

```text
src/main/resources/application.properties
```

Example configuration:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/careflow_hms
spring.datasource.username=root
spring.datasource.password=YOUR_MYSQL_PASSWORD

spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect
```

Replace `YOUR_MYSQL_PASSWORD` with your actual MySQL password.

> Never commit actual database passwords or secret credentials to a public GitHub repository.

---

### 4. Run the Backend

In Eclipse:

1. Locate the main Spring Boot application class.
2. Right-click the file.
3. Select **Run As → Spring Boot App**.
4. Wait for the application to start.

The backend server will run at:

```text
http://localhost:8080
```

---

### 5. Frontend Setup

Open a terminal in the frontend directory:

```bash
cd frontend
```

Install the required dependencies:

```bash
npm install
```

Start the frontend development server:

```bash
npm run dev
```

Vite will provide a local URL, generally:

```text
http://localhost:5173
```

Open this URL in your browser to access CareFlow HMS.

---

## 🚀 Running the Application

CareFlow HMS requires the backend and frontend to run simultaneously during local development.

| Component | Command / Action | URL |
|---|---|---|
| MySQL | Start MySQL Server | `localhost:3306` |
| Backend | Run Spring Boot in Eclipse | `localhost:8080` |
| Frontend | `npm run dev` | `localhost:5173` |

### Startup Order

1. Start MySQL.
2. Run the Spring Boot backend through Eclipse.
3. Open terminal in the `frontend` directory.
4. Run `npm install` if dependencies aren't installed.
5. Run `npm run dev`.
6. Open the frontend URL in your browser.

---

## 📁 Project Structure

```text
CareFlow-HMS/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── assets/
│   │   └── ...
│   ├── package.json
│   └── vite.config.js
│
├── src/
│   └── main/
│       ├── java/
│       │   └── ...
│       └── resources/
│           └── application.properties
│
├── photos/
│   ├── intro.jpg
│   ├── patient.jpg
│   ├── clinical.jpg
│   ├── bed.jpg
│   ├── billing.jpg
│   ├── staff.jpg
│   └── audit.jpg
│
├── pom.xml
└── README.md
```
Demo link: https://hospital-management-system-production-67abcade.up.railway.app/
---

## 🎯 Project Objectives

- Digitize hospital management operations.
- Centralize hospital information.
- Improve accessibility to patient and administrative records.
- Reduce manual paperwork.
- Organize hospital workflows by user roles.
- Provide a structured and scalable full-stack application.

---

## 🔮 Future Enhancements

- Secure authentication with JWT.
- Advanced analytics and reporting.
- Appointment scheduling.
- Prescription and laboratory management.
- Notifications and reminders.
- Enhanced audit logging.
- Integration with external healthcare systems.

---

## 👨‍💻 Developed As

**Full-Stack Spring Boot Mini-Project**

Department of Computer Science and Engineering  
Alva's Institute of Engineering and Technology  
Mijar, Moodbidri

---

<p align="center">
  <b>CareFlow HMS — Simplifying Hospital Management Through Technology.</b>
</p>
