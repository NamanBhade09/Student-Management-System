# Student Management System (SMS)

A full-stack, role-based web application built with **Flask** and **Microsoft SQL Server** that simplifies academic administration. It provides dedicated portals for **Students** and **Admins** to manage attendance, tasks, leave requests, holidays, and performance tracking in a centralized system.

---

## ✨ Features

### 👨‍🎓 Student Portal
- **Dashboard** – View task progress, attendance status, leave balances, and upcoming holidays at a glance.
- **Attendance Tracking** – Clock in/out, view daily/weekly working hours, and export records to CSV.
- **Task Management** – Create, update, and log time on tasks; submit for admin approval.
- **Leave Requests** – Apply for sick or casual leave and track approval status.
- **Academic Calendar** – View holidays and important dates.
- **Profile Management** – View and update personal details.

### 🛡️ Admin Portal
- **Central Dashboard** – Get a summary of system activity.
- **Attendance Oversight** – Configure student attendance schedules and monitor daily clock-ins.
- **Task Administration** – Assign tasks, approve/reject submissions, and delete tasks.
- **Holiday Management** – Add or remove holidays from the academic calendar.
- **Leave Approval** – Review and manage student leave requests.

### 🔐 Authentication & Security
- Role-based access control (Student / Admin) using Flask sessions.
- Password hashing with `werkzeug.security`.
- Decorators (`@student`, `@admin`) to protect routes.

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| **Backend** | Python 3.x, Flask |
| **Database** | Microsoft SQL Server (via `pyodbc`) |
| **Frontend** | HTML, CSS, JavaScript (Jinja2 templates) |
| **Authentication** | Flask sessions + Werkzeug password hashing |
| **Export** | CSV generation via Python `csv` module |

---

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Python 3.8+**
- **Microsoft SQL Server** (Express edition is sufficient)
- **ODBC Driver 18 for SQL Server** (required by `pyodbc`)

---

## 🚀 Installation & Setup

### 1. Set Up a Virtual Environment
```bash
python -m venv venv
# Windows
venv\Scripts\activate
# macOS/Linux
source venv/bin/activate
```

### 2. Install Dependencies

```bash
pip install flask pyodbc werkzeug
```

### 3. Configure the Database
1. Open **SQL Server Management Studio (SSMS)**.
2. Execute the script in `SMS Databse.sql` to create the `SMS` database and all required tables.
3. Update the connection string in `connection.py` if your SQL Server instance differs from the default:
   ```python
   # connection.py (default uses localhost\SQLEXPRESS)
   conn = pyodbc.connect(
       "DRIVER={ODBC Driver 18 for SQL Server};"
       "SERVER=localhost\\SQLEXPRESS;"   # <-- change if needed
       "DATABASE=SMS;"
       "Trusted_Connection=yes;"
       "Encrypt=yes;"
       "TrustServerCertificate=yes;"
   )
   ```

### 4. Set a Secret Key (Recommended)
The app uses a default secret key for development. For production, set an environment variable:
```bash
# Windows
set SMS_SECRET_KEY=your-strong-secret-key
# macOS/Linux
export SMS_SECRET_KEY="your-strong-secret-key"
```

### 5. Run the Application
```bash
python app.py
```
The app will start on `http://127.0.0.1:5000/`.

---

## 📖 Usage

1. Open your browser and navigate to `http://127.0.0.1:5000/`.
2. You will be redirected to the **login page**.
3. Log in with your credentials. The system supports two roles:
   - **Student** – Access the student dashboard, tasks, attendance, leave, and calendar.
   - **Admin** – Access the admin dashboard, task assignment, holiday management, and attendance oversight.

> **Note:** The database script creates the `users` table but does **not** insert default users. You must manually insert an admin and student user into the `users` table (with hashed passwords) to log in.

---

## 🗄️ Database Schema Overview

The `SMS Databse.sql` script creates the following core tables:

| Table | Purpose |
|-------|---------|
| `users` | Stores login credentials and role (`Student`/`Admin`) |
| `Admin` | Admin profile details (linked to `users`) |
| `Student` | Student profile details (linked to `users`) |
| `StudentAttendanceSchedule` | Admin-defined attendance time windows per student |
| `Attendance` | Clock-in/clock-out records with calculated working hours |
| `AttendanceStatus` | Daily attendance status (Present/Absent/Late/Half-day) |
| `Holiday` | Academic holiday calendar |
| `Task` | Student tasks with status, due dates, and logged hours |
| `LeaveRequest` | Student leave applications and approval status |

---

## 🔌 API Endpoints (Selected)

| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| `POST` | `/api/login` | Public | Authenticate user |
| `GET` | `/dashboard_student` | Student | Student dashboard |
| `GET` | `/dashboard_admin` | Admin | Admin dashboard |
| `GET` | `/api/tasks` | Student | List tasks |
| `POST` | `/api/tasks` | Student | Create a task |
| `POST` | `/api/tasks/<tid>/log_time` | Student | Log hours on a task |
| `POST` | `/api/admin/tasks/<tid>/approve` | Admin | Approve a task |
| `GET/POST` | `/api/admin/holidays` | Admin | Manage holidays |

> For a full list, refer to the route definitions in `app.py`.

---

## 📁 Project Structure

```
Student-Management-System/
│
├── app.py                  # Main Flask application (routes & logic)
├── connection.py           # Database connection helper
├── SMS Databse.sql         # SQL script to create schema
├── README.md               # Project documentation (this file)
│
├── static/                 # Static assets
│   ├── css/                # Stylesheets
│   └── js/                 # Client-side scripts
│
├── templete/               # Jinja2 HTML templates (note: folder name typo)
│   ├── login.html
│   ├── dashboard_student.html
│   ├── dashboard_admin.html
│   ├── attendance.html
│   ├── calendar.html
│   ├── leave.html
│   ├── tasks.html
│   ├── student_profile.html
│   ├── performance.html
│   ├── security.html
│   └── base_student.html

```

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/AmazingFeature`).
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

---

**Happy coding!** 🚀
