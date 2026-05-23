# Django Event Registration - PythonAnywhere Deployment Guide

## Pre-Deployment Checklist ✅

Your project is configured and ready for deployment. Here's what has been set up:

### Completed Configuration:
- ✅ `requirements.txt` with essential packages
- ✅ Django settings for deployment (settings.py)
- ✅ WhiteNoise middleware for static files
- ✅ Static files collection configured
- ✅ `.gitignore` properly updated
- ✅ Project pushed to GitHub
- ✅ All Django system checks passed

---

## PythonAnywhere Deployment Steps

### Step 1: Clone Your Project on PythonAnywhere

1. Go to PythonAnywhere dashboard → Consoles → Bash
2. Run these commands:

```bash
git clone https://github.com/RafaelCaalam/quiz2-pelec.git
cd quiz2-pelec/Registration
```

### Step 2: Create Virtual Environment

```bash
mkvirtualenv --python=/usr/bin/python3.8 mysite
pip install -r requirements.txt
```

### Step 3: Configure Database

```bash
python manage.py migrate
python manage.py collectstatic --noinput
```

### Step 4: Set Up Web App on PythonAnywhere

1. Go to PythonAnywhere dashboard → Web → Add a new web app
2. Choose "Manual configuration" → Python 3.8
3. Configure WSGI file to point to: `Registration/wsgi.py`
4. Set Source code to: `/home/username/quiz2-pelec/Registration`
5. Set Virtual environment to: `/home/username/.virtualenvs/mysite`

### Step 5: Configure Static Files in Web App

1. In PythonAnywhere Web → Static files section
2. URL: `/static/`
3. Directory: `/home/username/quiz2-pelec/Registration/staticfiles/`

### Step 6: Restart Web App

Click "Reload" on the web app page to apply changes.

---

## Important Settings for Production

### ALLOWED_HOSTS
Already configured for PythonAnywhere:
```python
ALLOWED_HOSTS = ['localhost', '127.0.0.1', 'rafaelcaalam.pythonanywhere.com']
```

### DEBUG Setting
Production: `DEBUG = False` (set via environment)
Development: `DEBUG = True` (default in settings)

### Static Files
WhiteNoise handles static file serving:
```python
STATIC_URL = '/static/'
STATIC_ROOT = BASE_DIR / 'staticfiles'
STATICFILES_STORAGE = 'whitenoise.storage.CompressedManifestStaticFilesStorage'
```

---

## Common PythonAnywhere Issues & Solutions

### Issue: Static files not loading (404 errors)
**Solution:** 
1. Run `python manage.py collectstatic --noinput`
2. In Web app settings, verify Static files section points to correct directory
3. Reload web app

### Issue: "ModuleNotFoundError" when loading web app
**Solution:**
1. Verify virtual environment is activated in Web app settings
2. Run `pip install -r requirements.txt` in the correct virtual environment
3. Reload web app

### Issue: Database locked error
**Solution:**
1. PythonAnywhere uses SQLite by default (which is fine)
2. Only one request at a time can write to SQLite
3. For production: consider upgrading to PostgreSQL

### Issue: SECRET_KEY error in production
**Solution:**
1. Create a new SECRET_KEY at https://djecrety.ir/
2. In PythonAnywhere Web app settings, add to environment variables:
   ```
   SECRET_KEY = your_new_secret_key_here
   ```
3. Also set: `DEBUG = False`

---

## Testing Before Going Live

### 1. Test on Local Machine
```bash
python manage.py runserver
```
Visit: http://localhost:8000/

### 2. Test on PythonAnywhere
Visit: https://rafaelcaalam.pythonanywhere.com/

### 3. Run Checks
```bash
python manage.py check
```

---

## Update Your Project Later

When you make changes locally and want to deploy:

```bash
# On your local machine
git add .
git commit -m "Your changes description"
git push origin main

# On PythonAnywhere Bash Console
cd quiz2-pelec/Registration
git pull origin main
python manage.py migrate  # if you have new migrations
python manage.py collectstatic --noinput
```

Then reload the web app in PythonAnywhere dashboard.

---

## Files Reference

| File | Purpose |
|------|---------|
| `requirements.txt` | Python dependencies |
| `Registration/settings.py` | Django configuration |
| `Registration/wsgi.py` | WSGI application (PythonAnywhere uses this) |
| `manage.py` | Django command-line tool |
| `db.sqlite3` | Database file |
| `.gitignore` | Files to exclude from Git |

---

## Support & Resources

- Django Deployment: https://docs.djangoproject.com/en/5.1/howto/deployment/
- PythonAnywhere Help: https://help.pythonanywhere.com/
- WhiteNoise Docs: http://whitenoise.evans.io/

