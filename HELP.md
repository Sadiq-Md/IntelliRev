# Student Management System - Project Help & Setup Guide

This guide describes the architecture, technologies used, folder structure, and necessary commands to set up, run, and extend this Student Management System from scratch.

---

## 🚀 Technologies Used

* **Backend Framework:** Python & Django (v3.0.7)
* **Frontend Template System:** Django HTML Templates
* **Styling & UI Library:** HTML5, Vanilla CSS, Bootstrap 4, FontAwesome 5, AdminLTE 3
* **Custom Enhancement:** Custom CSS variables, Outfit/Inter typography, and glassmorphic designs
* **Database Engine:** SQLite (configured locally, but supports PostgreSQL/MySQL)
* **Data Visualization:** Chart.js (for student and staff statistic reports)
* **Compatibility Layer:** `legacy-cgi` (to restore cgi module support on Python 3.13/3.14+)

---

## 📁 Directory & File Structure

```
django-student-management-system/
├── HELP.md                               # This help guide
├── manage.py                             # Django CLI tool for running commands
├── requirements.txt                      # Project package dependencies
├── db.sqlite3                            # Active SQLite Database
├── static/                               # Static assets folder
│   ├── dist/
│   │   ├── css/
│   │   │   ├── adminlte.min.css         # AdminLTE stylesheet
│   │   │   └── premium.css              # Custom premium theme styles
│   │   └── js/
│   │       └── adminlte.js              # AdminLTE core scripts
│   ├── fontawesome-free/                 # Icon set library
│   └── (other core static directories like jQuery, Chart.js, etc.)
│
├── student_management_system/            # Project Core Configuration Folder
│   ├── __init__.py
│   ├── settings.py                       # Project configuration and allowed hosts
│   ├── urls.py                           # Master URL router
│   └── wsgi.py                           # WSGI gateway config
│
└── student_management_app/               # Application Logic Folder
    ├── EmailBackEnd.py                   # Custom login backend (Email authentication)
    ├── LoginCheckMiddleWare.py           # Authentication middleware to guard routes
    ├── models.py                         # SQLite database models (CustomUser, Students, Staffs, etc.)
    ├── views.py                          # Login/Logout and authentication views
    ├── HodViews.py                       # Administrator dashboard & action routes
    ├── StaffViews.py                     # Staff teacher dashboard & action routes
    ├── StudentViews.py                   # Student dashboard & action routes
    ├── urls.py                           # App sub-routing map
    ├── forms.py                          # Django ModelForms definitions
    └── templates/                        # HTML Layout Templates
        ├── base.html                     # Generic base page layout
        ├── login.html                    # Glassmorphic Login Page
        ├── hod_template/                 # HOD Dashboard Templates
        ├── staff_template/               # Staff Dashboard Templates
        └── student_template/             # Student Dashboard Templates
```

---

## 🔧 Installation & Setup

Follow these sequential commands to set up the environment and compile the system on your machine:

### 1. Create a Virtual Environment
Isolate python dependencies inside a local virtual directory:
```bash
# Windows / MacOS / Linux
python -m venv venv
```

### 2. Activate the Environment
```bash
# On Windows (Command Prompt)
venv\Scripts\activate.bat

# On Windows (PowerShell)
venv\Scripts\Activate.ps1

# On macOS / Linux (Bash/Zsh)
source venv/bin/activate
```

### 3. Install Required Dependencies
Download the necessary library files listed in `requirements.txt`:
```bash
pip install -r requirements.txt
```

### 4. Install Python Compatibility Layer (For Python 3.13/3.14+)
If your machine is running newer Python releases, patch the CGI import dependencies:
```bash
pip install legacy-cgi
```

---

## 🗄️ Database Commands & Configuration

### 1. Allowed Hosts Configuration
Before running the project on a specific hostname (such as a local test domain like `sadiq`), ensure it is added to `ALLOWED_HOSTS` inside [settings.py](file:///d:/Downloads/django-student-management-system-master/student_management_system/settings.py):
```python
# settings.py
ALLOWED_HOSTS = ['sadiq', 'localhost', '127.0.0.1', '*']
```

### 2. Database Migrations
Generate SQL schema files and apply them to SQLite:
```bash
# Make schema migration instructions from models
python manage.py makemigrations

# Apply instructions to the database
python manage.py migrate
```

### 3. Check Configuration & Errors
Verify if Django registers the project structure correctly:
```bash
python manage.py check
```

### 4. Create an Administrator (Superuser)
Create a login account directly via terminal command prompts:
```bash
python manage.py createsuperuser
```

### 5. Running the Server
Start the local server instance:
```bash
# Default (localhost:8000)
python manage.py runserver

# Run on all network interfaces (e.g. sadiq:8000)
python manage.py runserver 0.0.0.0:8000
```
Once run, navigate to `http://127.0.0.1:8000` or `http://localhost:8000` in your web browser.

---

## 🔑 Login Accounts (Pre-configured)

The development database is seeded with these default authentication accounts:
* **HOD Administrator:** `admin@gmail.com` | Password: `admin`
* **Staff Member:** `staff@gmail.com` | Password: `staff`
* **Student:** `student@gmail.com` | Password: `student`
