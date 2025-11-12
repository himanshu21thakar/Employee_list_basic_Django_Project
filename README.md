# 🧑‍💼 Employee List Management System (Django Project)

This is my **first Django project**, built to manage and display employee information efficiently.  
I set up the complete Django environment including virtual environment configuration, project creation, app setup, database connection, and admin panel configuration.

---

## 🌍 Live Demo

🔗 **Check out the live application here:** [👉 Click to View Live App](https://your-live-app-url.com)  
_(Replace the above link with your actual deployed URL)_

---

## 🚀 Project Overview

The application uses **SQLite** as the database to store employee records.  
Through Django’s ORM, I added and managed employee data directly in the database.  
On the frontend, all employee details are displayed in a **tabular format**, allowing users to view the complete employee list.

By clicking on a single employee, the user can view a **detailed page** showing all the specific information about that employee.

---

## 🧩 Features

- ✅ Django environment and virtual environment setup  
- 🗃️ SQLite database integration  
- ⚙️ Admin panel for managing employee data  
- 📋 Dynamic employee listing on the frontend in a table format  
- 👤 Individual employee detail page  
- 🔧 CRUD-ready structure for future updates  

---

## 🛠️ Tech Stack

| Component | Technology |
|------------|-------------|
| **Backend** | Django (Python) |
| **Database** | SQLite |
| **Frontend** | HTML, CSS, Django Templates |
| **Environment** | Virtualenv |

---

## ⚙️ How to Run the Project

1. **Clone the repository**
   ```bash
   git clone <your-repo-link>
   cd employee-list-project
   
2.**Create and activate virtual environment**
```
python -m venv env
env\Scripts\activate      # For Windows
# source env/bin/activate  # For macOS/Linux

``` 
3.**Install dependencies**
```
pip install -r requirements.txt

```

4.**Run migrations**
```
python manage.py makemigrations
python manage.py migrate
```

5.**Create a superuser (optional)**
```
python manage.py createsuperuser

```
6.**Run the server**
```
python manage.py runserver
```

Open your browser and go to
👉 http://127.0.0.1:8000/


💡 Future Enhancements

Add CRUD functionality (Add/Edit/Delete employees)

Include search and filter options

Add authentication and login system

Improve frontend styling with Bootstrap or Tailwind CSS

👨‍💻 Author

Himanshu Thakar
Frontend & Django Developer
📍 Pune, India
