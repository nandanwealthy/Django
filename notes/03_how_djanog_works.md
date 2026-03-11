# How Django Works (MVT Pattern)

Django follows the **MVT architecture**:

- **Model** → Handles database
- **View** → Handles business logic
- **Template** → Displays data (UI)

---

# Request Flow in Django

User → URL → View → Model → Template → Response → User

Step-by-step:

1. **User sends request**

2. **URL Dispatcher**

- Django checks `urls.py`
- Finds which **view** should handle the request

3. **View**

- Processes request
- Fetches data from **Model**

4. **Model**

- Interacts with the **database**

5. **Template**

- Displays the data in HTML format

6. **Response**

- HTML page returned to the user

---

# Simple Example

## Model

```bash
# models.py
from django.db import models

class Profile(models.Model):
 name = models.CharField(max_length=100)
```

## View

```bash
# views.py
from django.shortcuts import render
from .models import Profile

def profile_view(request):
   data = Profile.objects.all()
   return render(request, "profile.html", {"profiles": data})
```

## URL

```bash
# urls.py
from django.urls import path
from . import views

urlpatterns = [
    path("profile/", views.profile_view),
]
```

## Template

```bash
<!-- profile.html -->

<h1>User Profiles</h1>

{% for profile in profiles %}
<p>{{ profile.name }}</p>
{% endfor %}
```

Final Flow
User
↓
URL (urls.py)
↓
View (views.py)
↓
Model (models.py)
↓
Template (HTML)
↓
Response to User
