# Agile-Team-Project

# College Management System

> **Agile Software Development Practical**  
> **Status:** Initial project setup completed

A web-based application built using Agile practices to streamline student registration, daily attendance tracking, and examination record management for college administration.

---

## Project Objectives

* Maintain centralized, accurate student information.
* Digitize and manage daily student attendance.
* Record, calculate, and store examination marks and results.
* Improve overall administrative efficiency and reduce manual paperwork.

---

## Core Modules

1. **User Login:** Role-based authentication for administrators, faculty, and students.
2. **Student Registration:** Onboarding new students, updating profiles, and assigning courses.
3. **Attendance Management:** Subject-wise daily attendance marking and percentage tracking.
4. **Examination Management:** Marks entry, grade calculation, and exam report generation.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | HTML5, CSS3, JavaScript |
| **Backend** | Python (Flask / Django) |
| **Database** | MySQL |
| **Version Control** | Git & GitHub |

---

## Team Members & Agile Roles

| Sr. No. | Name | Agile Role | Responsibilities |
| :--- | :--- | :--- | :--- |
| 1 | Student Name 1 | **Scrum Master** | Facilitates sprints, removes blockers, manages GitHub workflow |
| 2 | Student Name 2 | **Product Owner** | Defines user stories, prioritizes the product backlog |
| 3 | Student Name 3 | **Developer** | Implements backend APIs, database schema, and core logic |
| 4 | Student Name 4 | **UI/UX Designer** | Designs wireframes, responsive layouts, and frontend views |
| 5 | Student Name 5 | **Tester** | Writes test cases, performs QA testing, and logs bugs |

---

## Git Branching Strategy

We follow a feature-branch workflow to keep `main` production-ready at all times:

* `main` — Stable, tested, and deployable project code.
* `feature-login` — Development branch for authentication and login screens.
* `feature-dashboard` — Development branch for admin, faculty, and student dashboards.
* `feature-api` — Development branch for Python backend endpoints and MySQL integration.

### Workflow Rules
1. Never push directly to `main`.
2. Create or switch to the relevant `feature-*` branch before writing code.
3. Open a **Pull Request (PR)** to merge completed features into `main` after peer review and testing.

---

## Local Setup & Installation

### Prerequisites
* Python 3.8+
* MySQL Server
* Git

### Steps
1. **Clone the repository**
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/college-management-system.git
   cd college-management-system
