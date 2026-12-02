# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date:02/12/2026
## AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

## ALGORITHM

Step 1: Project Title

Student Record Management System using Django.

Step 2: Description

To develop a simple CRUD web application using Django and HTML to manage student records. The application allows users to add, view, update, and delete student details such as name, roll number, department, and email.

Step 3: Objectives
1. To develop a student management system using Django.
2. To perform Create, Read, Update, and Delete operations.
3. To store student details in a database.
4. To display student records using HTML.
Step 4: Technologies Used
1. Python
2. Django
3. HTML
4. CSS
5. SQLite Database
Step 5: CRUD Operations
1. Create – Add new student records.
2. Read – View student details.
3. Update – Edit existing student records.
4. Delete – Remove student records.
Step 6: Features
1. Add Student Details.
2. View Student Records.
3. Update Student Information.
4. Delete Student Records.
Step 7: Expected Output

A simple web application that allows users to add, view, edit, and delete student records.
## PROGRAM
Step 1: Create Model (models.py)
from django.db import modelsclass Student(models.Model):    name = models.CharField(max_length=100)    roll_no = models.IntegerField()    department = models.CharField(max_length=50)    email = models.EmailField()    def __str__(self):        return self.name



Step 2: Create Views (views.py)
from django.shortcuts import render, redirectfrom .models import Studentdef home(request):    if request.method == "POST":        Student.objects.create(            name=request.POST['name'],            roll_no=request.POST['roll_no'],            department=request.POST['department'],            email=request.POST['email']        )    students = Student.objects.all()    return render(request, 'home.html', {'students': students})def delete_student(request, id):    student = Student.objects.get(id=id)    student.delete()    return redirect('home')



Step 3: Create URL (urls.py)
from django.urls import pathfrom . import viewsurlpatterns = [    path('', views.home, name='home'),    path('delete/<int:id>/', views.delete_student, name='delete'),]



Step 4: Create HTML (home.html)
<!DOCTYPE html>
<html>
<head>
    <title>Student Management</title>
</head>
<body>

<h1>Student Record Management</h1>

<form method="POST">
    {% csrf_token %}

    Name: <input type="text" name="name" required><br><br>
    Roll No: <input type="number" name="roll_no" required><br><br>
    Department: <input type="text" name="department" required><br><br>
    Email: <input type="email" name="email" required><br><br>

    <button type="submit">Add Student</button>
</form>

<h2>Student Records</h2>

{% for student in students %}
    <p>
        Name: {{ student.name }}<br>
        Roll No: {{ student.roll_no }}<br>
        Department: {{ student.department }}<br>
        Email: {{ student.email }}<br>

        <a href="{% url 'delete' student.id %}">Delete</a>
    </p>
    <hr>
{% endfor %}

</body>
</html>


Step 5: Run Commands
python manage.py makemigrations
python manage.py migrate
python manage.py runserver


Open browser: http://127.0.0.1:8000/


## OUTPUT

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/10d2f6c1-da64-4bfe-abf1-8eed5d99c286" />


## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


