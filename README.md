# cgs-risk-register
CGS Enterprise Risk Register Automation System

## Local setup

Requires Python 3.10+ and a running PostgreSQL server.

1. Create a virtual environment and install dependencies:

   ```
   python -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   ```

   On macOS/Linux, activate with `source .venv/bin/activate` instead.

2. Copy `.env.example` to `.env` and fill in the database credentials and a
   Django secret key. You can generate a key with:

   ```
   python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
   ```

3. Create the PostgreSQL database and user named in `.env`, then apply
   migrations:

   ```
   python manage.py migrate
   ```

4. Load the official CGS risk categories and themes:

   ```
   python manage.py seed_reference_data
   ```

   The command is safe to re-run.

5. Create an admin user and start the development server:

   ```
   python manage.py createsuperuser
   python manage.py runserver
   ```

   The admin site is at http://127.0.0.1:8000/admin/.

## Running tests

```
python manage.py test
```

The database user needs permission to create the test database.
