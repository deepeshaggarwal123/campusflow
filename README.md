# CampusFlow

CampusFlow is a comprehensive **Smart Campus Platform** designed to revolutionize academic scheduling. It combines an intelligent timetable generation engine with a modern, premium user interface to simplify campus management for administrators, faculty, and students.

---

# Executive Summary

CampusFlow solves the complex **University Course Timetabling Problem (UCTP)** by automating the process of assigning classes, faculty, and rooms to time slots while adhering to strict constraints.

The platform provides a seamless and real-time experience through a robust **FastAPI backend** and a high-performance **React frontend**.

---

# Core Features

### Intelligent Timetable Generation
A specialized scheduling engine that generates **conflict-free timetables** for sections, faculty, and rooms within seconds.

### Role-Based Authentication
Secure authentication system with different access levels:

- **Admin** – Manage faculty, rooms, sections, and scheduling
- **Faculty** – View and manage assigned classes
- **Students** – View personal timetables

### Dynamic Resource Management
Centralized **CRUD operations** for:

- Faculty
- Subjects
- Rooms
- Sections

### Premium UI/UX

CampusFlow provides a modern interface featuring:

- **Blue & Green Branding** for a professional look
- **Dark Mode Support**
- **Dynamic Layouts**
- Interactive headers and footers based on user state

---

# Technical Architecture

## Backend (Python / FastAPI)

- **Framework:** FastAPI for high-performance asynchronous APIs
- **Database:** SQLAlchemy ORM with SQLite (default) or PostgreSQL (scalable option)
- **Security:** JWT authentication with bcrypt password hashing
- **Services:** Modular service architecture for authentication, database operations, and scheduling logic

---

## Frontend (React / Vite)

- **Framework:** React 18 with Vite
- **Styling:** Tailwind CSS
- **Icons:** Lucide React
- **State Management:** React Context API
- **Routing:** React Router DOM v6

---

# Key Components

### PublicLayout
Handles landing pages and authentication pages with global **Navbar and Footer**.

### DashboardLayout
Dedicated dashboard layout with **Sidebar and Topbar** for management operations.

### AuthContext
Manages authentication state including:

- Login
- Registration
- Session persistence

### api.js
Centralized **Axios instance** for all backend API communication.

---

# Design Philosophy

CampusFlow follows a UI concept called **Deep Trust**.

Design principles include:

- Deep **blue tones** for stability and reliability
- **Emerald green accents** representing growth and success
- Glassmorphism UI effects
- Smooth animations and micro-interactions
- Consistent spacing and typography

---

# Project Structure
CampusFlow
│
├── backend
│
├── frontend
│ ├── src
│ ├── public
│ ├── package.json
│ ├── tailwind.config.js
│ └── vite.config.js
│
└── README.md
