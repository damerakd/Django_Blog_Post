# Django_Blog_Post

## Local development

Use Python 3.12 or later to run the development server locally.

```sh
cd django_project
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
export DJANGO_SECRET_KEY="$(python -c 'import secrets; print(secrets.token_urlsafe(50))')"
export DJANGO_DEBUG=1
python manage.py migrate
python manage.py runserver
```

Open http://127.0.0.1:8000/. Migrations create a fresh local SQLite database.
For SMTP password resets, configure `EMAIL_USER` and `EMAIL_PASS` in the
existing `/etc/secrets.json` file.

Functionalities:

--> Implemented back end database for storing users and there Posts

--> Different Users can login and add there Posts

--> Users can request password reset through email if they forgot password

--> Followed security best practices to use host header validation and to securely store secrets
