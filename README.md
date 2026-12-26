# 💼 Employee & Payroll Management System

A full-stack **Employee & Payroll Management System** developed using FastAPI, PostgreSQL, SQLAlchemy, and Streamlit. This application helps organizations manage departments, employee records, salary information, and monthly payroll operations through REST APIs and an interactive web interface.

## 🚀 Project Overview

The Employee & Payroll Management System provides a centralized platform for managing employee information and payroll records.

The system allows HR administrators to:
- Create and manage departments.
- Add, view, update, and delete employee records.
- Maintain employee salary and joining-date information.
- Generate monthly employee payslips.
- Calculate net salary after deductions.
- View individual employee payroll history.
- Manage complete payroll records.

## ✨ Key Features

### 🏢 Department Management
- Create new departments.
- View all departments.
- View department details.
- Maintain department manager information.

### 👨‍💼 Employee Management
- Add new employees.
- View employee details.
- Update employee information.
- Delete employees using soft deletion.
- Filter employees by department.
- Validate employee email addresses.
- Prevent duplicate employee email records.

### 💰 Payroll Management
- Generate monthly employee payslips.
- Automatically fetch basic salary from employee records.
- Calculate salary deductions.
- Calculate net salary.
- View individual employee payslip history.
- View complete payroll history.
- Prevent duplicate payslips for the same employee, month, and year.

**Net Salary Formula:**

`Net Pay = Basic Salary - Deductions`

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| FastAPI | Backend API Development |
| PostgreSQL | Database Management |
| SQLAlchemy | ORM |
| Pydantic | Data Validation |
| Streamlit | Frontend Development |
| Uvicorn | ASGI Server |
| Requests | API Communication |
| Swagger UI | API Testing |

## 📂 Project Structure

```text
Employee-Payroll-Management/
│
├── backend/
│   ├── main.py
│   ├── database.py
│   ├── models.py
│   ├── schemas.py
│   ├── crud.py
│   │
│   └── routers/
│       ├── __init__.py
│       ├── departments.py
│       ├── employees.py
│       ├── payslips.py
│       └── users.py
│
├── frontend/
│   └── app.py
│
├── main/
│   └── .env
│
├── requirements.txt
├── README.md
└── .gitignore
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/Employee-Payroll-Management.git
```

### 2. Navigate to Project Directory

```bash
cd Employee-Payroll-Management
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Mac/Linux:**
```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure PostgreSQL Database

Create a PostgreSQL database named:

```sql
CREATE DATABASE employee_payroll;
```

Create a `.env` file inside the `main` folder.

Add your database connection URL:

```env
DATABASE_URL=postgresql://postgres:YOUR_PASSWORD@localhost:5432/employee_payroll
```

Replace `YOUR_PASSWORD` with your PostgreSQL password.

### 6. Run the FastAPI Backend

From the project root directory, execute:

```bash
uvicorn main:app --reload --app-dir backend
```

The backend will start at:

`http://127.0.0.1:8000`

### 7. Access Swagger API Documentation

Open your browser:

`http://127.0.0.1:8000/docs`

You can test all available API endpoints using Swagger UI.

### 8. Run the Streamlit Frontend

Open another terminal, activate the virtual environment, and execute:

```bash
streamlit run frontend/app.py
```

The frontend will be available at:

`http://localhost:8501`

## 🔗 API Endpoints

### Department APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/departments` | Create department |
| GET | `/departments` | Get all departments |
| GET | `/departments/{id}` | Get department details |

### Employee APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/employees` | Create employee |
| GET | `/employees` | Get all active employees |
| GET | `/employees/{id}` | Get employee details |
| PUT | `/employees/{id}` | Update employee |
| DELETE | `/employees/{id}` | Soft delete employee |

### Payroll APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/payslips/generate/{employee_id}` | Generate payslip |
| GET | `/payslips` | Get all payslips |
| GET | `/payslips/{employee_id}` | Get employee payslips |

## 🗄️ Database Design

The application uses three main database tables:

**1. Departments**
- id
- name
- manager_name

**2. Employees**
- id
- name
- email
- department_id
- designation
- salary
- joining_date
- is_active

**3. Payslips**
- id
- employee_id
- month
- year
- basic
- deductions
- net_pay

### Database Relationships

- One department can have multiple employees.
- One employee can have multiple payslips.
- Each payslip belongs to one employee.

## 🔒 Validation and Error Handling

- Email format validation using Pydantic.
- Duplicate employee email prevention.
- Duplicate department name prevention.
- Employee department existence validation.
- Salary and deduction validation.
- Prevention of duplicate monthly payslips.
- Soft deletion to preserve historical payroll records.
- HTTP exception handling for invalid requests.

## 🎯 Learning Outcomes

Through this project, I gained practical experience in:

- Developing RESTful APIs using FastAPI.
- Implementing CRUD operations.
- Connecting Python applications with PostgreSQL.
- Working with SQLAlchemy ORM.
- Implementing Pydantic data validation.
- Integrating Streamlit with FastAPI.
- Managing relational database relationships.
- Testing APIs using Swagger UI.
- Implementing payroll calculation logic.

## 👨‍💻 Author

**Mohit Sunil Chaudhari**

B.Tech – Computer Science Engineering

- GitHub: https://github.com/Mohit242004
- LinkedIn: https://www.linkedin.com/in/mohit-chaudhari-028301259/

---

⭐ If you find this project useful, feel free to star the repository!

**Developed with Python, FastAPI, PostgreSQL, SQLAlchemy, and Streamlit.**
