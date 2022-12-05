# Django Setup
> Django is a high-level Python web framework that encourages rapid development and clean, pragmatic design. Built by experienced developers, it takes care of much of the hassle of web development, so you can focus on writing your app without needing to reinvent the wheel. It’s free and open source.

> Used Python version: 3.11.0

## Install Django
```bash
python -m pip install Django
```

Verify installation
```bash
python -m django --version
```

## Initialize django project
```bash
django-admin startproject mediaScout_django
```

Verify Initialization
```bash
python manage.py runserver
```
Then visit the following address: `http://127.0.0.1:8000` and you should see the following: 

![django Startup](/images/djangoStartup.png)
