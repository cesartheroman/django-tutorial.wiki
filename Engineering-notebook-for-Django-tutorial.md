# 3/6: Starting the Django “Hello World” App

Before I could begin learning how to use Django to develop an app, I needed to first get an understanding of what I needed for my dev environment in order to run Python.

## Step 1) Installing Python:

I followed the official docs linked by Django [[on how to install Python](https://docs.djangoproject.com/en/4.1/intro/install/)](https://docs.djangoproject.com/en/4.1/intro/install/) before I could even being installing Django. I decided to keep everything straight forward and installed it through `Homebrew`, which means I had to update brew, install python and `pyenv`. From there I had to understand what `venv` [[(Virtual Environments)](https://docs.python.org/3/tutorial/venv.html)](https://docs.python.org/3/tutorial/venv.html) where.

<aside>
💡 Trying to put Virtual Environments and why they’re needed for Python development in my own words: Because Python applications frequently use packages and modules that don’t come in the standard library, there can be scenarios where it may not be possible for one Python installation to meet the requirements of every application. IE: App A needs version 1.0, but App B needs v 2.0. One single Python installation cannot serve both apps, so a Virtual Environment, a self-contained directory tree solved the problem by providing a particular Python installation for a particular App + whatever 3rd party packages may be required.

</aside>

<aside>
💡 I did run into some problem with Python not installing in the beginning, this was attributed to some outdate problems with X-Code’s CLI tools. Once I updated that using ``xcode-select --install`` I was good to go!

</aside>

## **************Step 2) Creating + Understanding Virtual Environments:**************

 ****************************Once I learned how to create a `venv`, I “activated” the environment which started up my Python env so that I could install Django. Below the CLI command:

```python
$ source __DIRNAME/bin/activate
```

I could then “deactivate” the `venv`. But for the purposes of the tutorial and usage with Django I needed to run a different command in order to install Django:

```python
$ python -m pip install Django
```

## ************Step 3) Starting the project:************

Once Django was successfully installed, I needed to use another command that would auto-generate some code that established the Django project. In this case, Django defines a “project” as: **A collection of setting for an instance of Django, including DB config, Django-specific options and app-specific settings.** 

<aside>
💡 **Projects vs. apps (According to Django docs)**

What’s the difference between a project and an app? An app is a web application that does something – e.g., a blog system, a database of public records or a small poll app. A project is a collection of configuration and apps for a particular website. A project can contain multiple apps. An app can be in multiple projects.

</aside>

```python
$ django-admin startproject mysite
```

Once I ran the `django-admin` command, my directory was populated with some Django auto-generated code. It created the below structure:

```python
mysite/
    manage.py
    mysite/
        __init__.py
        settings.py
        urls.py
        asgi.py
        wsgi.py
```

These files are:

- The outer **`mysite/`** root directory is a container for your project. Its name doesn’t matter to Django; you can rename it to anything you like.
- **`manage.py`**: A command-line utility that lets you interact with this Django project in various ways. You can read all the details about **`manage.py`** in [[django-admin and manage.py](https://docs.djangoproject.com/en/4.1/ref/django-admin/)](https://docs.djangoproject.com/en/4.1/ref/django-admin/).
- The inner **`mysite/`** directory is the actual Python package for your project. Its name is the Python package name you’ll need to use to import anything inside it (e.g. **`mysite.urls`**).
- **`mysite/__init__.py`**: An empty file that tells Python that this directory should be considered a Python package. If you’re a Python beginner, read [[more about packages](https://docs.python.org/3/tutorial/modules.html#tut-packages)](https://docs.python.org/3/tutorial/modules.html#tut-packages) in the official Python docs.
- **`mysite/settings.py`**: Settings/configuration for this Django project. [[Django settings](https://docs.djangoproject.com/en/4.1/topics/settings/)](https://docs.djangoproject.com/en/4.1/topics/settings/) will tell you all about how settings work.
- **`mysite/urls.py`**: The URL declarations for this Django project; a “table of contents” of your Django-powered site. You can read more about URLs in [[URL dispatcher](https://docs.djangoproject.com/en/4.1/topics/http/urls/)](https://docs.djangoproject.com/en/4.1/topics/http/urls/).
- **`mysite/asgi.py`**: An entry-point for ASGI-compatible web servers to serve your project. See [[How to deploy with ASGI](https://docs.djangoproject.com/en/4.1/howto/deployment/asgi/)](https://docs.djangoproject.com/en/4.1/howto/deployment/asgi/) for more details.
- **`mysite/wsgi.py`**: An entry-point for WSGI-compatible web servers to serve your project. See [[How to deploy with WSGI](https://docs.djangoproject.com/en/4.1/howto/deployment/wsgi/)](https://docs.djangoproject.com/en/4.1/howto/deployment/wsgi/) for more details.

<aside>
💡  ********************************I ran the `python manage.py runserver` command to start the server, which also is an auto reloading server, which is v nice.

</aside>

## ************Step 4) Creating Poll App************

 ************************After getting the server to successfully run, I then moved on to creating our poll app with the following command:

```python
python manage.py startapp polls
```

The command created a directory very similar to the `mysite` ************created before with this structure:

```python
polls/
    __init__.py
    admin.py
    apps.py
    migrations/
        __init__.py
    models.py
    tests.py
    views.py
```

## **************Steps 5) Writing my first view:**************

I opened the `views.py` file and added the following code:

```python
# polls/views.py

from django.http import HttpResponse

def index(request):
    return HttpResponse("Hello, world. You're at the polls index.")
```

This is the simplest view possible in Django. However, in order to call it, we need to map it to a URL, which is where we need a URLconf. For this, we need to create a `urls.py` file within our `/polls` directory. Within that new file, we write the code below:

```python
# polls/url.py

from django.urls import path

from . import views

urlpatterns = [
    path('', views.index, name='index'),
]
```

What this is doing, is:

1. Import the views file
2. Map it using `path()` 

Now it’s ready for the root URLconf within `mysite/urls.py` to point at it, by adding an import for `django.urls.include` and inserting an `include()` call in the `urlpatterns list` like so:

```python
# mysite/urls.py

from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path('polls/', include('polls.urls')),
    path('admin/', admin.site.urls),
]
```

What this does is wires the index view into the URLconf. Now if we go to [http://localhost:8000/](http://localhost:8000/) we’ll get an error, because the index view now needs to have `/polls` as the endpoint: [http://localhost:8000/polls/](http://localhost:8000/polls/)

<aside>
💡 Once I wired my index view to the root URLconf, I noticed the 404 error I got when going to the empty path. Apparently this is because one you add any route at all, Django will not know what to do with an empty path by default. You can manually define an empty path rout to show a custom view such as **`path**
('', <WHATTODO>)` inside the `urlpatterns` list.

</aside>

Here Django calls out the `path()` function in more depth with an API definition for it:

********The `path()` function is passed 4 arguments, two required: `route` and `view` and two optional: `kwargs` and `name`:**

- **********************************************path() argument: route**********************************************
    - route is a string that contains a URL patter. When processing a request, Django starts at the first pattern in `urlpatterns` and makes its way down the list, comparing the request URL against each patter until it finds one that matches.
    - patterns don’t search GET and POST parameters, or domain name. For example, in a request to **`https://www.example.com/myapp/`**, the URLconf will look for **`myapp/`**. In a request to **`https://www.example.com/myapp/?page=3`**, the URLconf will also look for **`myapp/`.**
- ********************path() argument: view********************
    - When Django finds a matching pattern, it calls the specified view function with an `HttpRequest` object as the first argument, and any captured vals from the route as keyword arguments.
- ************path() argument: kwargs************
    - Arbitrarty keyword that can be passed in a dictionary to the target view.
- ********************************path() argument: name********************************
    - Ability to name your URL unambiguously from elsewhere in Django, esp from within templates. Allows you to make global changes to the URL patterns of your project while only touching a single file.
    - ****************************************************TBH not entirely sure I get the power of this argument as of now.****************************************************

## **************Step 6) PART 2, DB setup:**************

Though I’m not going to be setting up an external DB, like PostgreSQL, etc, I’m more than happy to keep the default settings that use `sqlite3` within the `settings.py` file. However, I did change the default `TIME_ZONE` from UTC to America/Chicago, which funny enough is the default if i was to delete the original UTC setting lol. From here I needed to run the migrate command because some of the apps that come included within the `INSTALLED_APPS` list make use of at least one DB table, so we need to create it by running:

```python
$ python manage.py migrate
```

This looks at the `INSTALLED_APPS` list and creates any necessary DB tables according to the DB settings in my `mysite/settings.py` file. 

## ******************************Step 7) Models:******************************

<aside>
💡 A model is the single, definitive source of info about your data. It contains essential fields and behavior of the data you’re storing. Django follows the DRY principle. Goal is to define your data model in one place and automatically derive things from it.

</aside>

For this part, I created 2 models: Question and Choice. A Question has a question made up of text, and a publication date. A Choice has a question it is associated with, a choice made up of text, and a vote tally. These are represented as Python classes like below:

```python
#polls/models.py

from django.db import models

# Create your models here.
class Question(models.Model):
    question_text = models.CharField(max_length=200)
    pub_date = models.DateTimeField('date published')

class Choice(models.Model):
    question = models.ForeignKey(Question, on_delete=models.CASCADE)
    choice_text = models.CharField(max_length=200)
    votes = models.IntegerField(default=0)
```

To break this down a bit more: each model(Question, Choice) is represented by a ****************class that subclasses `django.db.models.Model` .** Each model has class variables that represent a DB field in the model

Each field is also represented by an instance of the ************Field************ class: **************************CharField, DateTimeField, IntegerField.************************** This tells Django what type of data each field holds. The names of the variables will be used within my code and DB will use it as a column name: question_text, pub_date, etc. 

Additionally, we can use an optional first positional argument to a ********Field******** that is used to designate a human-readable name. This is what is used in our `pub_date` field. Doubles as documentation. We also used a `ForeignKey` field to establish a relationship between a Choice and a Question. 

## ****************Step 8) Activating Models:****************

With our above code, Django can now do a lot of cool stuff:

Create a DB schema based on our models
Create a Python DB-access API for access Question and Choice objects (don’t know if I fully comprehend what this means just yet)

But first we need to tell our project to install the **********polls********** app. 

<aside>
💡 Django apps are ‘pluggable’ meaning you can use an app in multiple projects, and you can distribute apps, cause they don’t have to be tied to a given Django installation. ******************Sounds cool, but not experienced enough yet to truly get what this means.******************

</aside>

In order to install our polls app, we need to add it to our `setttings.py` file as a reference to its config class in the `INSTALLED_APPS`  list. 

```python
# mysite/settings.py

INSTALLED_APPS = [
    'polls.apps.PollsConfig', #newly added line
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
]
```

We then run out `makemigrations` command in order to tell Django, that we’ve made some changes to the models, specifically created them, and we want the changes to be stored as a *****migration.***** 

```python
$ python manage.py makemigrations polls
```

Migrations are how Django stores our models and DB schema— on disk. We can also run the command:

```python
$ python manage.py sqlmigrate polls 001
```

Which will not run the migration, but will return the SQL of that migration. The **`[sqlmigrate](https://docs.djangoproject.com/en/4.1/ref/django-admin/#django-admin-sqlmigrate)`** command doesn’t actually run the migration on your database - instead, it prints it to the screen so that you can see what SQL Django thinks is required. It’s useful for checking what Django is going to do or if you have database administrators who require SQL scripts for changes as below:

```python
#for sqlite3
BEGIN;
--
-- Create model Question
--
CREATE TABLE "polls_question" ("id" integer NOT NULL PRIMARY KEY AUTOINCREMENT, "question_text" varchar(200) NOT NULL, "pub_date" datetime NOT NULL);
--
-- Create model Choice
--
CREATE TABLE "polls_choice" ("id" integer NOT NULL PRIMARY KEY AUTOINCREMENT, "choice_text" varchar(200) NOT NULL, "votes" integer NOT NULL, "question_id" bigint NOT NULL REFERENCES "polls_question" ("id") DEFERRABLE INITIALLY DEFERRED);
CREATE INDEX "polls_choice_question_id_c5b4b260" ON "polls_choice" ("question_id");
COMMIT;

#for PostgreSQL
BEGIN;
--
-- Create model Question
--
CREATE TABLE "polls_question" (
    "id" bigint NOT NULL PRIMARY KEY GENERATED BY DEFAULT AS IDENTITY,
    "question_text" varchar(200) NOT NULL,
    "pub_date" timestamp with time zone NOT NULL
);
--
-- Create model Choice
--
CREATE TABLE "polls_choice" (
    "id" bigint NOT NULL PRIMARY KEY GENERATED BY DEFAULT AS IDENTITY,
    "choice_text" varchar(200) NOT NULL,
    "votes" integer NOT NULL,
    "question_id" bigint NOT NULL
);
ALTER TABLE "polls_choice"
  ADD CONSTRAINT "polls_choice_question_id_c5b4b260_fk_polls_question_id"
    FOREIGN KEY ("question_id")
    REFERENCES "polls_question" ("id")
    DEFERRABLE INITIALLY DEFERRED;
CREATE INDEX "polls_choice_question_id_c5b4b260" ON "polls_choice" ("question_id");

COMMIT;
```

Now we can run `migrate` to actually create those models in our DB:

```python
$ python manage.py migrate
```

Migrate command takes all migrations that haven’t been applied yet and runs them against DB, syncing all changes made to models + schema into the DB. Migrations are v powerful and can be done over time as we develop our project. Three step process for running migrations:

1. Change models (in `models.py`)
2. Run `python manage.py makemigrations` to create migration for those changes
3. Run `python manage.py migrate` to actually apply those changes in DB

## ******************Step 9) Playing with the API:******************

We can access the interactive Python shell to play around with the free API included in Django with following command:

```python
$ python manage.py shell
```

Using this vs just `python` bc the `manage.py` part sets the `DJANGO_SETTINGS_MODULE` env variable that sets Python’s import path to `mysite/settings.py` file. Here is an example of what I used in that shell:

```python
>>> from polls.models import Choice, Question  # Import the model classes we just wrote.

# No questions are in the system yet.
>>> Question.objects.all()
<QuerySet []>

# Create a new Question.
# Support for time zones is enabled in the default settings file, so
# Django expects a datetime with tzinfo for pub_date. Use timezone.now()
# instead of datetime.datetime.now() and it will do the right thing.
>>> from django.utils import timezone
>>> q = Question(question_text="What's new?", pub_date=timezone.now())

# Save the object into the database. You have to call save() explicitly.
>>> q.save()

# Now it has an ID.
>>> q.id
1

# Access model field values via Python attributes.
>>> q.question_text
"What's new?"
>>> q.pub_date
datetime.datetime(2012, 2, 26, 13, 0, 0, 775217, tzinfo=datetime.timezone.utc)

# Change values by changing the attributes, then calling save().
>>> q.question_text = "What's up?"
>>> q.save()

# objects.all() displays all the questions in the database.
>>> Question.objects.all()
<QuerySet [<Question: Question object (1)>]>
```

From here you can see that we get back `<Question: Question object (1)>` which isn’t very usable for us. We’ll need to fix that by adding a `__str__()` method for both Question and Choice classes:

```python
# polls/models.py

from django.db import models

class Question(models.Model):
    # ...
    def __str__(self):
        return self.question_text

class Choice(models.Model):
    # ...
    def __str__(self):
        return self.choice_text
```

Additionally add custom method for finding if was published recently:

```python
import datetime

from django.db import models
from django.utils import timezone

class Question(models.Model):
    # ...
    def was_published_recently(self):
        return self.pub_date >= timezone.now() - datetime.timedelta(days=1)
```

After saving the above custom methods, we save and run `python manage.py shell` again:

```python
>>> from polls.models import Choice, Question

# Make sure our __str__() addition worked.
>>> Question.objects.all()
<QuerySet [<Question: What's up?>]>

# Django provides a rich database lookup API that's entirely driven by
# keyword arguments.
>>> Question.objects.filter(id=1)
<QuerySet [<Question: What's up?>]>
>>> Question.objects.filter(question_text__startswith='What')
<QuerySet [<Question: What's up?>]>

# Get the question that was published this year.
>>> from django.utils import timezone
>>> current_year = timezone.now().year
>>> Question.objects.get(pub_date__year=current_year)
<Question: What's up?>

# Request an ID that doesn't exist, this will raise an exception.
>>> Question.objects.get(id=2)
Traceback (most recent call last):
    ...
DoesNotExist: Question matching query does not exist.

# Lookup by a primary key is the most common case, so Django provides a
# shortcut for primary-key exact lookups.
# The following is identical to Question.objects.get(id=1).
>>> Question.objects.get(pk=1)
<Question: What's up?>

# Make sure our custom method worked.
>>> q = Question.objects.get(pk=1)
>>> q.was_published_recently()
True

# Give the Question a couple of Choices. The create call constructs a new
# Choice object, does the INSERT statement, adds the choice to the set
# of available choices and returns the new Choice object. Django creates
# a set to hold the "other side" of a ForeignKey relation
# (e.g. a question's choice) which can be accessed via the API.
>>> q = Question.objects.get(pk=1)

# Display any choices from the related object set -- none so far.
>>> q.choice_set.all()
<QuerySet []>

# Create three choices.
>>> q.choice_set.create(choice_text='Not much', votes=0)
<Choice: Not much>
>>> q.choice_set.create(choice_text='The sky', votes=0)
<Choice: The sky>
>>> c = q.choice_set.create(choice_text='Just hacking again', votes=0)

# Choice objects have API access to their related Question objects.
>>> c.question
<Question: What's up?>

# And vice versa: Question objects get access to Choice objects.
>>> q.choice_set.all()
<QuerySet [<Choice: Not much>, <Choice: The sky>, <Choice: Just hacking again>]>
>>> q.choice_set.count()
3

# The API automatically follows relationships as far as you need.
# Use double underscores to separate relationships.
# This works as many levels deep as you want; there's no limit.
# Find all Choices for any question whose pub_date is in this year
# (reusing the 'current_year' variable we created above).
>>> Choice.objects.filter(question__pub_date__year=current_year)
<QuerySet [<Choice: Not much>, <Choice: The sky>, <Choice: Just hacking again>]>

# Let's delete one of the choices. Use delete() for that.
>>> c = q.choice_set.filter(choice_text__startswith='Just hacking')
>>> c.delete()
```

## ********************Step 10) Intro to Django Admin:********************

<aside>
💡 Django automatically takes care of creating an admin interface for models so that you can add, change, and delete content easily. Since Django was written in a newsroom env, with clear separation b/w ‘content publishers’ and ‘the public’ site. Site managers can use the system to add content and that content is displayed on the the public site. This way, Django solves problem of creating a unified interface for site admins to edit content.

</aside>

**************Creating admin user:**************

```python
$ python manage.py createsuperuser
user: admin
pw: password
```

Now we can log in to the admin interface with the above credentials. However, when we check it out, we can only see two entities: Groups and Users. You would expect to also be able to edit out polls app, but the thing is that we need to tell the admin that Question objects should have an admin interface. To do this we edit the `polls/admin.py` file.

```python
from django.contrib import admin

from .models import Question

admin.site.register(Question)
```

Now we can edit out Questions as much as we want! Additionally, looks like they use JS to come up with this admin interface/front end.
