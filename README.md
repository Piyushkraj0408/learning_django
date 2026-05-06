DJango

•	Django is a free and open-source web framework. 
•	It is written in Python. 
•	It follows the Model-View-Template (MVT) architectural pattern. 
•	It is maintained by the Django Software Foundation (DSF)

	Project = Several Applications + Configuration Information 
	wsgi Web Server Gateway Interface (synchronous).
	ASGI (Asynchronous Server Gateway Interface) server.

Steps to Set UP Django: 
1.	Install Python
2.	pip install Django
3.	python -m django --version
4.	pip freeze ( to check all installed )	
5.	django-admin [all commands availability]
6.	python -m django startproject myproject
7.	py manage.py runserver [default port is 8000]   (run this command under myproject folder that we created in previous step)
8.	py manage.py runserver 7777 [port changes to 7777]

 1. Create Project & App
cd myproject
python manage.py startapp students
 2. Add app to settings
 myproject/settings.py
Find INSTALLED_APPS and add:
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    ...
    'students',
]


 3. Create Model (Database Table)
 students/models.py
from django.db import models

class Student(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField()
    age = models.IntegerField()

    def __str__(self):
        return self.name

 4. Make Migrations
python manage.py makemigrations
python manage.py migrate
Install DB Browser for SQLite [front end to check the db.sqlite files]
( https://sqlitebrowser.org/dl/)
 5. Create Form
This code is used in Django to create a form based on the Student model. 
Automatically generates a form with: 
•	Name field 
•	Email field 
•	Age field 
•  Validates the input data (e.g., proper email format) 
•  Makes it easy to save the submitted data directly into the database
 students/forms.py
from django import forms
from .models import Student

class StudentForm(forms.ModelForm):
    class Meta:
        model = Student
        fields = ['name', 'email', 'age']

 6. Create View
This code is  used to handle a form, save data to the database, and show a success page.
 students/views.py
from django.shortcuts import render, redirect
from .forms import StudentForm

def student_form(request):
    if request.method == 'POST':
        form = StudentForm(request.POST)
        if form.is_valid():
form.save()
            return redirect('success')
    else:
        form = StudentForm()

    return render(request, 'students/form.html', {'form': form})

def success(request):
    return render(request, 'students/success.html')

7. Create URLs
This code is used in Django to define URLs (routes) for your students app and connect them to functions in views.py
 students/urls.py
from django.urls import path
from . import views

urlpatterns = [
path('', views.student_form, name='student_form'),
path('success/', views.success, name='success'),
]

 myproject/urls.py
This code is used to connect URLs of your whole project to different parts (apps).
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
path('admin/', admin.site.urls),
path('', include('students.urls')),
]

 8. Create Templates
Create folder structure:
students/
    templates/
        students/
            form.html
            success.html
This file is an HTML template in Django used to display the student form on a web page and submit data.
 templates/students/form.html
<!DOCTYPE html>
<html>
<head>
<title>Student Form</title>
</head>
<body>
<h2>Student Form</h2>

<form method="POST">
   {% csrf_token %}
   {{ form.as_p }}
<button type="submit">Submit</button>
</form>

</body>
</html>

 templates/students/success.html
<!DOCTYPE html>
<html>
<head>
<title>Success</title>
</head>
<body>
<h2>Form submitted successfully!</h2>
<a href="/">Go back</a>
</body>
</html>

 9. Register Model in Admin (Optional)
 students/admin.py
from django.contrib import admin
from .models import Student

admin.site.register(Student)

 10. Run the Project
Step-by-step:
python manage.py runserver
Then open browser:
http://127.0.0.1:8000/









 “Django is a web framework used to build websites.”
“In this project, we are creating a simple Student Form where data is saved into a database.”
Flow:
User → Form → View → Model → Database → Success Page
•	User fills the form 
•	Data goes to the server 
•	It is validated 
•	Saved in the database 
•	Success page is shown 
In our case:
•	Project → myproject 
•	App → students 
Step-by-Step Explanation
Step 1: Create App
startapp students
•	Creates a module to handle student-related work 
Step 2: Model (Database)
“Model = Table”
class Student(models.Model):
•	name → student name 
•	email → email 
•	age → age 
“This defines a database table.”
Step 3: Migrations
•	makemigrations → creates a design 
•	migrate → applies it to the database 
Step 4: Form
“Form = way to take input from user”
•	Fields are created automatically 
•	Validation is handled 
“User enters data here.”
Step 5: View (MOST IMPORTANT)
def student_form(request):
Explain clearly:
•	GET → show form 
•	POST → take data, validate, save 
 Simple line:
“View = brain of the application”
Step 6: URL
•	URL decides which function will run 
Examples:
•	/ → opens form 
•	/success/ → shows success page 
Step 7: Template (HTML)
 “This is the front-end (what user sees)”
Important line:
{{ form.as_p }}
 “This automatically displays the form fields”
Step 8: Admin (Optional)
“Admin panel is used to view and manage data”

Repeat Full Flow (Very Important)
Say this at the end:
1.	User opens website 
2.	Fills the form 
3.	Data goes to view 
4.	Data is validated 
5.	Saved in database 
6.	Success page is shown

