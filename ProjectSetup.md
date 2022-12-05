# Project Setup
## Django setup
> Django is a high-level Python web framework that encourages rapid development and clean, pragmatic design. Built by experienced developers, it takes care of much of the hassle of web development, so you can focus on writing your app without needing to reinvent the wheel. It’s free and open source.

> Used Python version: 3.11.0

### Install Django
```bash
python -m pip install Django
```

Verify installation
```bash
python -m django --version
```

### Initialize django project
```bash
django-admin startproject mediaScout_django
```

Verify Initialization
```bash
python manage.py runserver
```
Then visit the following address: http://127.0.0.1:8000 and you should see the following: 

![django Startup](/images/djangoStartup.png)


## Create App
> An app is a web application that does something – e.g., a blog system, a database of public records or a small poll app.

```bash
python manage.py startapp scout
```

## Setup Mongodb
> MongoDB is a document database with the scalability and flexibility that you want with the querying and indexing that you need

### Installation
Install MongoDB from the following link: https://www.mongodb.com/try/download/community

## Django & Mongodb integration
### Djongo (not a typo) Installation
> Use Mongodb as a backend database for your django project, without changing a single django model!

```bash
pip install djongo
```
### Change database settings
Change the settings in `settings.py`
```py
DATABASES = {
    'default': {
        'ENGINE': 'djongo',
        'NAME': 'mediascout',
    }
}
```
