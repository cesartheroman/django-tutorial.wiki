<aside>
💡 In general, web applications needs to render more than just the HTML templates we’ve been rendering with Django, so far. They need to render, JavScript, CSS stylesheets, or images. These are called “static” files and in order to serve them up there’s a utility called `django.contrib.staticfiles` which collects static files from each of your apps into a single locations that can be easily served in production

</aside>

added a `styles.css` file and added to our `index.html`:

```html
```
index.html
```
{% load static %}

  <link rel="stylesheet" href="{% static 'polls/style.css' %}" />

```
style.css
```
li a {
  color: green;
}

```

Was facing annoying consistent changes from my `__pycache__` directory turns out I needed add `*.pyc` to my `.gitignore` file and then run:

```bash
find . -name "*.pyc" -exec git rm -f "{}" \;
```

******************************************************Customizing the admin form:******************************************************

If we remember, we registered the Question model with the `admin.site.register()` method so that it would show up on our admin interface for easy management in a default form representation. However, what if we want to change how our form looks and feels? We do this by following this pattern:

1. Create a model admin class
2. Pass that new class as a second argument into our `admin.site.register()` function anytime we need to change the admin options for a model
    
    ```python
    class QuestionAdmin(admin.ModalAdmin):
    	fields=['pub_date', 'question_text']
    
    admin.site.register(Question, QuestionAdmin)
    ```
    

Now we’ve changed the order our fields appear, the `pub_date` will be first, followed by our `question_text` field. Now though, we can split up the form into fieldsets:

```python
from django.contrib import admin

from .models import Question

class QuestionAdmin(admin.ModelAdmin):
    fieldsets = [
        (None,               {'fields': ['question_text']}),
        ('Date information', {'fields': ['pub_date']}),
    ]

admin.site.register(Question, QuestionAdmin)
```

<aside>
💡 The () within the `fieldsets` array are `tuples` I know these are Python data types, but don’t fully understand them just yet.

</aside>

**********************************************Adding related objects:**********************************************

A `Question` has multiple `Choice`s but the admin interface doesn’t display those choices just yet.

```python
#polls/admin.py

from django.contrib import admin

from .models import Choice, Question
# ...
admin.site.register(Choice)
```

<aside>
💡 Cool things about Django’s admin interface:

In that form, the “Question” field is a select box containing every question in the database. Django knows that a **`[ForeignKey](https://docs.djangoproject.com/en/4.1/ref/models/fields/#django.db.models.ForeignKey)`** should be represented in the admin as a **`<select>`** box. In our case, only one question exists at this point.

Also note the “Add another question” link next to “Question.” Every object with a **`ForeignKey`** relationship to another gets this for free. When you click “Add another question”, you’ll get a popup window with the “Add question” form. If you add a question in that window and click “Save”, Django will save the question to the database and dynamically add it as the selected choice on the “Add choice” form you’re looking at.

</aside>

Instead of adding each choice indidually, it would be better to add a bunch of Choice objects to the system.

```python
#polls/admin.py

from django.contrib import admin

from .models import Choice, Question

class ChoiceInline(admin.StackedInline):
    model = Choice
    extra = 3

class QuestionAdmin(admin.ModelAdmin):
    fieldsets = [
        (None,               {'fields': ['question_text']}),
        ('Date information', {'fields': ['pub_date'], 'classes': ['collapse']}),
    ]
    inlines = [ChoiceInline]

admin.site.register(Question, QuestionAdmin)
```

<aside>
💡 This tells Django that `Choice` objects are edited on the `Question` admin page. By default we provide enough fields for 3 choices, which is where `extra = 3` comes from.

</aside>

This works great and automatically generates three fields to enter `Choice` for each `Question`. However, it takes up a lot of screen space, so Django offers a tabular way of displayin ginline related objects such as `Choice` objects. So we change our `class ChoiceInline(admin.StackedInline)` declaration to `class ChoiceInline(admin.TabularInline):` 

**************************************************************Customize the admin change list**************************************************************

```python
class QuestionAdmin(admin.ModelAdmin):
    # ...
    list_display = ('question_text', 'pub_date', 'was_published_recently')
```

Can click and sort on the `Question` `question_date` and `pub_date` fields in the interface, but can’t do it for the `was_published_recently` because it’s an arbitrary method within our class `Question` . But we can also improve how our headers look in the interface by using the `display()` decorator on that method:

```python
#polls/models.py
#...
from django.contrib import admin

class Question(models.Model):
	#...
	@admin.display(
        boolean=True,
        ordering='pub_date',
        description='Published recently?'
    )
```

We can also add filters to our admin interface:

```python
class QuestionAdmin(admin.ModelAdmin):
	#...
	list_filter = ['pub_date']
```

And some search capability as well:

```python
search_fields = ['question_text']
```

************************************************************Customizing the admin look and field************************************************************

We can also customize our admin name using templates by creating a `templates` directory within our root project and adding a `DIRS` option in the `TEMPLATES` array

```python
TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [BASE_DIR / 'templates'],
        'APP_DIRS': True,
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
            ],
        },
    },
]
```

<aside>
💡 `DIRS` is a list of filesystem directories to check when loading Django’s templates; it’s a search path.

****************************Additionally,**************************** we could have all our templates in one `templates` directory and it would work perfectly well, BUT templates that belong to a particular app should be places in the app’s template directory: `polls/templates` . **********************************************************************It seems that the main reason here is for app reusability.**********************************************************************

</aside>

From here we create a dir called admin inside of `templates` and copy the template `admin/base_site.html` from within the Django source code itself. I couldn’t really find it easily, so I just used the command the docs gave me:

```python
$ python -c "import django; print(django.__path__)"
```

From here VS Code opened the Django source code and and I found the `admin/base_site.html` copied and pasted it into my own project.