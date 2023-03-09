I forgot how to run the server, but luckily just looked at my notes and noticed that it’s simply: `python manage.py runserver`

I also forgot my admin login:

```python
$ python manage.py createsuperuser
user: admin
pw: password
```

<aside>
💡 GitHub Personal Access Token: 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

</aside>

## Step 2) Writing more views

This part was pretty straightforward except for one thing I didn’t realize made a huge difference. I missed adding a `/` when I was writing in my `[urls.py](http://urls.py)` file after each “view” aka `question_id` `results` and `vote` . So first I needed to create my views:

```python
#polls/views.py

def detail(request, question_id):
    return HttpResponse("You're looking at question %s." % question_id)

def results(request, question_id):
    response = "You're looking at the results of question %s."
    return HttpResponse(response % question_id)

def vote(request, question_id):
    return HttpResponse("You're voting on question %s." % question_id)
```

This now needed to be mapped to the `urlpatterns` within my `[urls.py](http://urls.py)` file:

```python
#polls/views.py

from django.urls import path

from . import views

urlpatterns = [
    #/polls/
    path('', views.index, name='index'),
    #/polls/5
    path('<int:question_id>', views.detail, name='detail'),
    #/polls/5/results
    path('<int:question_id>/results', views.results, name='results'),
    #/polls/5/vote
    path('<int:question_id>/vote', views.vote, name='vote'),
]

#need / folling each string with the view name aka question_id/ result/
#and vote/
```

The `/` is so significant, because when someone types in `/polls/34/` in the browser, Django runs the `detail()` method, which is the second argument in out `path()` method, which will load the `mysite.urls` module BECAUSE our `[mysite.settings.py](http://mysite.settings.py)` file has designated the `ROOT_URLCONF` property to be set to `'mysite.urls'` which has it’s own `urlpatterns` list that has it’s own call to `path('polls/', include('polls.urls'))` and traverses it in order. It finds a match for `polls/`, strips off the matching text and send the rest of the remaining text: `34/` aka `question_id/` to the our `polls.url` file for further processing. AND FINALLY HERE is where we run into a problem if we don’t include the trailing `/` in our path’s first argument. 

<aside>
💡 A URL pattern is the general form of a URL - for example: **`/newsarchive/<year>/<month>/`**.

To get from a URL to a view, Django uses what are known as ‘URLconfs’. A URLconf maps URL patterns to views.

</aside>

<aside>
💡 Each view is responsible for doing one of two things:
1) Return an `HttpResponse` object containing the content for the requested page. This can be ANYTHING: default Django template system, PDF file, XML, ZIP file on the fly.
2) Raise an exception such as `Http404` everything else is up to us.

</aside>

********************************************************************************Making views that actually do something:********************************************************************************

Now I can create views that will display my questions. Here we add these views into our `[views.py](http://views.py)` file within our `polls` directory:

```python
from django.shortcuts import render
from django.http import HttpResponse
from django.template import loader

from .models import Question

# Create your views here.

def index(request):
    latest_question_list = Question.objects.order_by('-pub_date')[:5]
    template = loader.get_template('polls/index.html')
    context = {
        'latest_question_list': latest_question_list,
    }
    output = template.render(context, request)

    return HttpResponse(output)

def detail(request, question_id):
    return HttpResponse("You're looking at question %s." % question_id)

def results(request, question_id):
    response = "You're looking at the results of question %s."

    return HttpResponse(response % question_id)

def vote(request, question_id):
    return HttpResponse("You're voting on question %s." % question_id)
```

We can see we ALWAYS return an `HttpResponse` back to the client. in this case we’re using Python’s default templating language, constructing an HTML page to render and send within the `HttpResponse`:

```html
<-- withitn polls/templates/polls/index.html -->

<!DOCTYPE html>
<html lang="en">
  <body>
    {% if latest_question_list %}
    <ul>
      {% for question in latest_question_list %}
      <li>
        <a href="/polls/{{ question.id }}/">{{ question.question_text }}</a>
      </li>
      {% endfor %}
    </ul>
    {% else %}
    <p>No polls are available.</p>
    {% endif %}
  </body>
</html>
```

## Step 3) Part 4 in the docs, writing minimal forms

I added a form, using Django’s templating language:

```html
<form action="{% url 'polls:vote' question.id %}" method="post">
{% csrf_token %}
<fieldset>
    <legend><h1>{{ question.question_text }}</h1></legend>
    {% if error_message %}<p><strong>{{ error_message }}</strong></p>{% endif %}
    {% for choice in question.choice_set.all %}
        <input type="radio" name="choice" id="choice{{ forloop.counter }}" value="{{ choice.id }}">
        <label for="choice{{ forloop.counter }}">{{ choice.choice_text }}</label><br>
    {% endfor %}
</fieldset>
<input type="submit" value="Vote">
</form>
```

Though I won’t ever be creating any UI’s that are using Django’s templating language, and instead will be using a framework like React, I think it’s important to go through these steps to learn the internal working and general principles of client-server interactions.

For example, a useful tip I got from reading the docs and using this template is that since we’re creating a POST form, we need to worry about Cross-Site Request Forgeries, something we have to worry about independent of whatever frameworks we’re using. Django comes with a helpful system to protect itself from it, namely the `{% csrf_token %}` template tag.

From here we need to actually write the logic to handle voting like below:

```python
#polls/views.py
def vote(request, question_id):
    question = get_object_or_404(Question, pk=question_id)

    try:
        selected_choice = question.choice_set.get(pk=request.POST['choice'])
    except (KeyError, Choice.DoesNotExist):
        #Redisplay the question voting form
        return render(request, 'polls/details.html', {'question': question, 'error_message': "You didn't select a choice"})
    else:
        selected_choice.votes += 1
        selected_choice.save()
        #Always return an HttpResponseRedirect after successfully dealing with POST data. This prevents data from being posted twice if a user hits the Back button and

        return HttpResponseRedirect(reverse('polls:result', args=(question_id)))
```

A few key concepts here:

- `[request.POST](http://request.POST)` aka `{'choice': 'choice.id'}`is something that is new here and is a dictionary-like object that lets us access submitted data by key name. In this case, it’s `request.POST['choice']` based on how we create our html template to receive the information. In the `input` we have the name ‘choice’ and and value of `[choice.id](http://choice.id)`. If we remember from the HTML template, we named each radio button as “choice” and value `choice.id`, which when access from the back end `request.POST['choice']` returns the `choice.id`
- `request.POST['choice']` will raise a `KeyError` if choice wasn’t provided in POST data. If this happens, then we re-display the questions form with the error message.
- If the exception is not triggered, then we can add the votes to the choice count, save it, and return an `HttpResponseRedirect()` which takes in the URL to which the user will be redirected to.
- The `reverse()` helps to avoid having to hardcode a URl in the view function. It’s given the name of the view we want to pass control to and the variable portion of the URL pattern. It will return an string like this: `'/polls/3/results/'` where 3 is the `args=(question_id)`.

One quick little thing, after creating the html template for results which is rendered from our `results()` view, I ran into a lil bit of templating issues:

```html
<!DOCTYPE html>
<html lang="en">
  <body>
    <h1>{{ question.question_text }}</h1>

    <ul>
      {% for choice in question.choice_set.all %}
      <li>
        {{ choice.choice_text }} -- {{ choice.votes }}
        vote{{choice.votes|pluralize}}
      </li>
      {% endfor %}
    </ul>

    <a href="{% url 'polls:detail' question.id %}">Vote again?</a>
  </body>
</html>
```

The pluralize functionality `vote{{choice.votes|pluralize}}` wasn’t working because it needed to have no spaces and perhaps also be on the same line as above.

************************************************Using generic views: Less code is better************************************************

<aside>
💡 Three of our views are really short: `index` `detail` and `results`. This ends up being pretty common in web dev, which for me makes a ton of sense, and so Django provides a shortcut called a “generic views” system. Generic views abstract common patterns to the pont that you don’t even need to write Python code to write an app!

</aside>

In order to conver poll app to use Django’s generic views system, we need to follow 3 steps:

1. Convert the `URLconf`
2. Delete some of the old, unneeded views
3. Introduce new views based on Django’s generic views

Our new views now look like this:

```python
#polls/views.py

from django.http import HttpResponseRedirect
from django.shortcuts import get_object_or_404, render
from django.urls import reverse
from django.views import generic

from .models import Choice, Question

class IndexView(generic.ListView):
    template_name = 'polls/index.html'
    context_object_name = 'latest_question_list'

    def get_queryset(self):
        """Return the last five published questions."""
        return Question.objects.order_by('-pub_date')[:5]

class DetailView(generic.DetailView):
    model = Question
    template_name = 'polls/detail.html'

class ResultsView(generic.DetailView):
    model = Question
    template_name = 'polls/results.html'

def vote(request, question_id):
    ... # same as above, no changes needed.
```

In the above, we’re using **************************two generic views: ListView and DetailView**************************, which abstract the concepts of “display a list of objects” and “display a detail page for a particular type of object.”

- each generic view needs to know what model it will be acting upon. This is provided using the `model` attribute
- The `DetailView` generic view expects the primary key `pk` value captured from URL to be called pk, so that’s why we changed our URL patter string from `'<int:question_id>/'` to `'<int:pk>/'`

## Step 4) Part 5 in docs: Introducing automated testing

<aside>
💡 ********************************************What are tests? Tests are routines that check the operation of your code. Som tests might apply to a tiny detail (does a particular model method return values as expected?) while others examine the overall operation of software (does a sequence of user inputs on the site produce the desired result?)

The difference in *********automated********* tests is that the testing work is done for you by the system. You create a set of tests once, and then as you make changes to your ap, you can check that your code still works as you originally intended, without having to perform time consuming manual testing.**

</aside>

<aside>
💡 The task of writing tests is a lot more fulfilling than spending hours testing your application manually or trying to identify the cause of a newly-introduced problem.

</aside>

<aside>
💡 **Tests make your code more attractive**

You might have created a brilliant piece of software, but you will find that many other developers will refuse to look at it because it lacks tests; without tests, they won’t trust it. Jacob Kaplan-Moss, one of Django’s original developers, says “Code without tests is broken by design.”

That other developers want to see tests in your software before they take it seriously is yet another reason for you to start writing tests.

</aside>

<aside>
💡

## Basic testing strategies

There are many ways to approach writing tests.

Some programmers follow a discipline called “[[test-driven development](https://en.wikipedia.org/wiki/Test-driven_development)](https://en.wikipedia.org/wiki/Test-driven_development)”; they actually write their tests before they write their code. This might seem counter-intuitive, but in fact it’s similar to what most people will often do anyway: they describe a problem, then create some code to solve it. Test-driven development formalizes the problem in a Python test case.

More often, a newcomer to testing will create some code and later decide that it should have some tests. Perhaps it would have been better to write some tests earlier, but it’s never too late to get started.

Sometimes it’s difficult to figure out where to get started with writing tests. If you have written several thousand lines of Python, choosing something to test might not be easy. In such a case, it’s fruitful to write your first test the next time you make a change, either when you add a new feature or fix a bug.

So let’s do that right away.

</aside>

Our first test will test the bug we found in our shell that returns `True` for questions published in the last 30 days but also for questions in the future, which can’t be possible. The below test looks like this:

```python
#polls/tests.py

import datetime
from django.test import TestCase
from django.utils import timezone

from .models import Question
# Create your tests here.

class QuestionModelTests(TestCase):
    def test_was_published_recently_with_future_questions(self):
        """was_published_recently() returns False for questions whose pub_date
        is in the future."""

        time = timezone.now() + datetime.timedelta(days=30)
        future_question = Question(pub_date=time)

        self.assertIs(future_question.was_published_recently(), False)
```

To run our test we need to run:

```python
$ python manage.py test polls

"""
❯ python manage.py test polls
Found 1 test(s).
Creating test database for alias 'default'...
System check identified no issues (0 silenced).
F
======================================================================
FAIL: test_was_published_recently_with_future_questions (polls.tests.QuestionModelTests.test_was_published_recently_with_future_questions)
was_published_recently() returns False for questions whose pub_date
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/Users/davidroman/Documents/Coding/Projects/Python Projects/django_tutorial/polls/tests.py", line 16, in test_was_published_recently_with_future_questions
    self.assertIs(future_question.was_published_recently(), False)
AssertionError: True is not False

----------------------------------------------------------------------
Ran 1 test in 0.000s

FAILED (failures=1)
Destroying test database for alias 'default'...
"""
```

A couple of things happened here, so let’s break it down:

1. `manage.py tests polls` looked for tests in the `polls` app
2. it found a subclass of the `django.test.TestCase` class
3. created a special DB for the purpose of testing
4. looked for test methods, those whose names being with `test`
5. in `test_was_published_recently_with_future_question` it created a `Question` instance whose `pub_date` field is 30 days in the future
6. and using the `assertIs()` method, it discovered that its `was_published_recently()` returns `True` though we wanted it to return `False`
7. Tells us which test failed and even the line on which it failed. 

After all of that, we can now fix the bug in our `[models.py](http://models.py)` file and safely pin down that feature in our app. We also add a couple of more test cases in order to check that our past, recent, and future questions return sensible values. 

```python
import datetime
from django.test import TestCase
from django.utils import timezone

from .models import Question
# Create your tests here.

class QuestionModelTests(TestCase):
    def test_was_published_recently_with_future_questions(self):
        """was_published_recently() returns False for questions whose pub_date
        is in the future."""

        time = timezone.now() + datetime.timedelta(days=30)
        future_question = Question(pub_date=time)

        self.assertIs(future_question.was_published_recently(), False)

    def test_was_published_recently_with_old_questions(self):
        """
        was_published_recently() returns False for questions whose pub_date is older than 1 day.
        """

        time = timezone.now() - datetime.timedelta(days=1, seconds=1)
        old_questions = Question(pub_date=time)
        self.assertIs(old_questions.was_published_recently(), False)

    def test_was_published_recently_with_recent_questions(self):
        """
        was_published_recently() returns True for questions whose pub_date is within the last day.
        """
        time = timezone.now() - datetime.timedelta(hours=23, minutes=59, seconds=59)
        recent_question = Question(pub_date=time)

        self.assertIs(recent_question.was_published_recently(), True)
```

******************************Testing a view:******************************

Currently our polls app will publish any question, even if the `pub_date` is in the future. We probs don’t want that to happen, instead it should be kept hidden and not published until that moment in time. 

<aside>
💡 **********************The Django test client**********************
Django provides a test `Client` to sim a user interacting with the code at the view level. We can use it in our files and even in our shell.

</aside>

Code from the docs and then after my actual terminal output:

```python
>>> from django.test import Client
>>> # create an instance of the client for our use
>>> client = Client()
>>> # get a response from '/'
>>> response = client.get('/')
Not Found: /
>>> # we should expect a 404 from that address; if you instead see an
>>> # "Invalid HTTP_HOST header" error and a 400 response, you probably
>>> # omitted the setup_test_environment() call described earlier.
>>> response.status_code
404
>>> # on the other hand we should expect to find something at '/polls/'
>>> # we'll use 'reverse()' rather than a hardcoded URL
>>> from django.urls import reverse
>>> response = client.get(reverse('polls:index'))
>>> response.status_code
200
>>> response.content
b'\n    <ul>\n    \n        <li><a href="/polls/1/">What&#x27;s up?</a></li>\n    \n    </ul>\n\n'
>>> response.context['latest_question_list']
<QuerySet [<Question: What's up?>]>
```

```python
❯ python manage.py shell
Python 3.11.2 (main, Mar  3 2023, 11:01:23) [Clang 14.0.0 (clang-1400.0.29.202)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
(InteractiveConsole)
>>> from django.test.utils import setup_test_environment
>>> setup_test_environment()
>>> from django.test import Client
>>> client = Client()
>>> response = client.get('/')
Not Found: /
>>> response.status_code
404
>>> from django.utils import reverse
Traceback (most recent call last):
  File "<console>", line 1, in <module>
ImportError: cannot import name 'reverse' from 'django.utils' (/Users/davidroman/.pyenv/versions/3.11.2/lib/python3.11/site-packages/django/utils/__init__.py)
>>> from django.urls import reverse
>>> response = client.get(reverse('polls:index')
... )
>>> response.status_code
200
>>> response.content
b'<!DOCTYPE html>\n<html lang="en">\n  <body>\n    \n    <ul>\n      \n      <li>\n        <a href="/polls/1/"\n          >What&#x27;s up?</a\n        >\n      </li>\n      \n    </ul>\n    \n  </body>\n</html>\n'
>>> response.context['latest_question_list']
<QuerySet [<Question: What's up?>]>
>>>
```

Now that we’ve interacted with the test client in the shell, we can go ahead and improve our view

```python
def get_queryset(self):
    """
    Return the last five published questions (not including those set to be
    published in the future).
    """
    return Question.objects.filter(
        pub_date__lte=timezone.now()
    ).order_by('-pub_date')[:5]
```

and add more comprehensive tests:

```python
import datetime
from django.test import TestCase
from django.utils import timezone
from django.utils import reverse

from .models import Question
# Create your tests here.

def create_question(question_text, days):
    """
    Create a question with the given `question_text` and published the
    given number of `days` offset to now (negative for questions published
    in the past, positive for questions that have yet to be published).
    """
    time = timezone.now() + datetime.timedelta(days=days)
    return Question.objects.create(question_text = question_text, pub_date = time)

class QuestionIndexView(TestCase):
    def test_no_questions(self):
        """
        If no questions exist, an appropriate message is displayed.
        """
        response = self.client.get(reverse('polls:index'))

        self.assertEqual(response.status_code, 200)
        self.assertContains(response, "No polls are available.")
        self.assertQuerysetEqual(response.context['latest_question_list'], [])

    def test_past_questions(self):
        """
        Questions with a pub_date in the past are displayed on the
        index page.
        """
        question = create_question(question_text="Past question.", days=-30)
        response = self.client.get(reverse('polls:index'))

        self.assertQuerysetEqual(response.context['latest_question_list'], [question])
        
    def test_future_questions(self):
        """
        Questions with a pub_date in the future aren't displayed on
        the index page.
        """
        create_question(question_text="Future question.", days=30)
        response = self.client.get(reverse('polls:index'))

        self.assertContains(response, "No polls are available.")
        self.assertQuerysetEqual(response.context['latest_question_list'], [])

    def test_future_and_past_questions(self):
        """
        Even if both past and future questions exist, only past questions
        are displayed.
        """
        question = create_question('Past question.', days=-30)
        create_question('Future question.', days=30)
        response = self.client.get(reverse('polls:index'))

        self.assertQuerysetEqual(response.context['latest_question_list'], [question])
    
    def test_two_past_quetions(self):
        """
        The questions index page may display multiple questions.
        """
        question1 = create_question('Past question 1.', days=-30)
        question2 = create_question('Past question 2.', days=-29)

        response = self.client.get(reverse('polls:index'))

        self.assertQuerysetEqual(response.context['latest_question_list'], [question2, question1])

class QuestionModelTests(TestCase):
    def test_was_published_recently_with_future_questions(self):
        """was_published_recently() returns False for questions whose pub_date
        is in the future."""

        time = timezone.now() + datetime.timedelta(days=30)
        future_question = Question(pub_date=time)

        self.assertIs(future_question.was_published_recently(), False)

    def test_was_published_recently_with_old_questions(self):
        """
        was_published_recently() returns False for questions whose pub_date is older than 1 day.
        """

        time = timezone.now() - datetime.timedelta(days=1, seconds=1)
        old_questions = Question(pub_date=time)
        self.assertIs(old_questions.was_published_recently(), False)

    def test_was_published_recently_with_recent_questions(self):
        """
        was_published_recently() returns True for questions whose pub_date is within the last day.
        """
        time = timezone.now() - datetime.timedelta(hours=23, minutes=59, seconds=59)
        recent_question = Question(pub_date=time)

        self.assertIs(recent_question.was_published_recently(), True)
```

Let’s break this down a bit more:

- First, our `def create_question()` is a shortcut function to take some repetition out of making questions.
- `test_no_questions` doesnt create any qs but checks to make sure that we inform the user that “No polls are available” also note that the `TestCase` class provides `assertContains()` and `assertQuerysetEqual()`
- In `test_past_question` we create a question and verify it appears
- in `test_future_question` we create a question with a `pub_date` in the future and make sure it ********************************doesn’t appear.********************************

****************************************Testing the DetailView:****************************************

```python
class QuestionDetailViewTest(TestCase):
    def test_future_questions(self):
        """
        The detail view of a question with a pub_date in the future
        returns a 404 not found.
        """
        future_question = create_question(question_text="Future Question.", days=30)
        url = reverse('polls:detail', args=(future_question.id,))
        response = self.client.get(url)
        
        self.assertEqual(response.status_code, 404)

    def test_past_questions(self):
        """
        The detail view of a question with a pub_date in the past
        displays the question's text.
        """
        past_question = create_question(question_text='Past Question.', days=-5)
        url = reverse('polls:detail', args=(past_question.id, ))
        response = self.client.get(url)

        self.assertContains(response, past_question.question_text)
```

<aside>
💡 Even the docs say that it might seem testing is out of control, esp cause there is so much repetition, and might even be more test code than actual application code! But they tell us not to worry, and even then some tests are redundant, that might even be good— ****************************************************not too sure here tho tbh.****************************************************

</aside>

************Good rules of thumb include:************

1. A separate `TestClass` for each model or view
2. A separate test method for each set of conditions you want to test
3. Test method names that describe their function

<aside>
💡 You could use “in-browser” test framework like [[Selenium](https://www.selenium.dev/)](https://www.selenium.dev/) and Django even includes [[LiveServerTestCase](https://docs.djangoproject.com/en/4.1/topics/testing/tools/#django.test.LiveServerTestCase)](https://docs.djangoproject.com/en/4.1/topics/testing/tools/#django.test.LiveServerTestCase) to facilitate integration with tools like Selenium.

</aside>