Day 1:

Part 1: 
Process and What Changes at Each Step

Step 1: Check Python
bash/Terminal
python --version
Expected: Python 3.12.3
What changes: Nothing is created. This only confirms your environment is ready.

Step 2: Install Django
bash/Terminal
pip install django
django --version
Now Django Install Successfully

Step 3:Create the folder on the desktop with Name"Demo.Django"

Step 3: Install Django
bash/Terminal
pip install django
django --version
Now Django Install Successfully


Step 4: Create the project
In Terminal,
By clicking the "cmd" in folder(Demo.Django) path, it navigates to terminal. 
Now create the file/Project.
Cmd prompt - django-admin startproject ProjectName 
and get inside of file/project by cmd prompt - cd Project Nme
Step 4.1:
Now create on application and then our project structure is ready.
cmd prompt - python manage.py startapp application name.
Structure created:

Project_name/
├── manage.py
├── config/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
└── core/
    ├── migrations/
    ├── __init__.py
    ├── admin.py
    ├── apps.py
    ├── models.py
    ├── tests.py
    └── views.py

File Purpose

manage.py	Command-line tool to run the server, migrate, create apps
__init__.py	Marks the folder as a Python package
settings.py	All configuration: database, installed apps, templates, static files
urls.py	Maps URLs to views
asgi.py	Entry point for async servers
wsgi.py	Entry point for traditional production servers

core/
├── migrations/
│   └── __init__.py
├── __init__.py
├── admin.py
├── apps.py
├── models.py
├── tests.py
└── views.py

File Purpose

migrations/	Stores database change history (empty until you run makemigrations)
admin.py	Registers models in the admin panel
apps.py	App configuration
models.py	Database tables, written as Python classes
tests.py	Test cases
views.py	Logic that handles requests and returns responses

Important: 
After creation of application/app.Save/Migrate the file to run in server
cmd prompt - python manage.py migrate

Step 5: Run the server
bash/Terminal

cmd prompt - python manage.py runserver
What changes: db.sqlite3 is created. Built-in tables (users, sessions, admin) are set up.
Check: Open http://127.0.0.1:8000/ and you should see the Django welcome page.
