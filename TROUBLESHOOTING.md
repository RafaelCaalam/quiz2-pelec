# Django Deployment Troubleshooting Guide

## Common Errors and Solutions

### 1. **ImportError: No module named 'whitenoise'**

**Error Message:**
```
ModuleNotFoundError: No module named 'whitenoise'
```

**Cause:** WhiteNoise is not installed in the virtual environment

**Solution:**
```bash
pip install whitenoise==6.8.2
pip freeze > requirements.txt
```

Or ensure `whitenoise==6.8.2` is in requirements.txt and run:
```bash
pip install -r requirements.txt
```

---

### 2. **DisallowedHost Exception - Invalid Domain**

**Error Message:**
```
DisallowedHost at /
Invalid HTTP_HOST header: 'example.pythonanywhere.com'. You may need to add this host to ALLOWED_HOSTS.
```

**Cause:** Domain not in ALLOWED_HOSTS setting

**Solution:**
Edit `Registration/settings.py` and add your PythonAnywhere domain:
```python
ALLOWED_HOSTS = [
    'localhost', 
    '127.0.0.1', 
    'rafaelcaalam.pythonanywhere.com'  # Your actual domain
]
```

Then push to GitHub and pull on PythonAnywhere.

---

### 3. **Static Files Not Loading (404 Errors)**

**Error:** CSS/JavaScript files return 404

**Cause:** Static files not collected or misconfigured

**Solution:**

1. On PythonAnywhere Bash Console:
```bash
cd ~/quiz2-pelec/Registration
python manage.py collectstatic --noinput
```

2. Check PythonAnywhere Web app Static files section:
   - URL: `/static/`
   - Directory: `/home/username/quiz2-pelec/Registration/staticfiles/`

3. Reload web app

---

### 4. **DEBUG = True in Production Warning**

**Error Message (Security Warning):**
```
You have not set the SECRET_KEY setting. Django requires a secret key...
```

**Cause:** DEBUG should be False in production

**Solution:**
Edit `Registration/settings.py`:
```python
DEBUG = os.environ.get('DEBUG', 'True') == 'True'
```

On PythonAnywhere, set environment variable:
- Web app → Environment variables
- Add: `DEBUG = False`

---

### 5. **SECRET_KEY Exposed in Repository**

**Security Issue:** SECRET_KEY is visible in settings.py

**Solution:** Already handled!
```python
SECRET_KEY = os.environ.get('SECRET_KEY', 'django-insecure-fallback')
```

Best Practice:
1. Generate new key at https://djecrety.ir/
2. On PythonAnywhere, set environment variable with new key
3. Never commit actual SECRET_KEY to GitHub

---

### 6. **Database Locked Error (SQLite)**

**Error Message:**
```
database is locked
```

**Cause:** SQLite doesn't handle concurrent writes well

**Solution for Development/Free Tier:**
- This is normal with SQLite
- Reload web app to clear locks
- For production with many users: upgrade to PostgreSQL

**To clear locks:**
```bash
python manage.py migrate
```

---

### 7. **Migration Issues**

**Error Message:**
```
django.db.migrations.exceptions.MigrationSQLiteNotSupported
```

**Cause:** Incompatible migration with SQLite

**Solution:**
```bash
python manage.py migrate
python manage.py migrate --fake  # Only if absolutely necessary
```

---

### 8. **Settings Module Not Found**

**Error Message:**
```
ModuleNotFoundError: No module named 'Registration'
```

**Cause:** WSGI configuration pointing to wrong module

**Solution:**
In PythonAnywhere Web app, WSGI file should have:
```python
import os
import sys

path = '/home/username/quiz2-pelec/Registration'
if path not in sys.path:
    sys.path.append(path)

os.environ['DJANGO_SETTINGS_MODULE'] = 'Registration.settings'

from django.core.wsgi import get_wsgi_application
application = get_wsgi_application()
```

---

### 9. **Git Authentication Error**

**Error Message:**
```
fatal: could not read Username for 'https://github.com': ...
```

**Solution for First Clone:**
1. Use HTTPS with personal access token
2. Or use SSH key (advanced)

**For HTTPS:**
```bash
git clone https://[token]@github.com/RafaelCaalam/quiz2-pelec.git
```

---

### 10. **Port Already in Use (Local Testing)**

**Error Message:**
```
Address already in use... Port 8000
```

**Solution:**
```bash
# Use different port
python manage.py runserver 8001

# Or kill process using port 8000 (Windows PowerShell)
Get-Process -Id (Get-NetTCPConnection -LocalPort 8000).OwningProcess | Stop-Process
```

---

## Verification Commands

### Check System for Errors
```bash
python manage.py check
```
✅ Should show: "System check identified no issues (0 silenced)."

### Verify Database
```bash
python manage.py showmigrations
python manage.py migrate --plan
```

### Test Static Files Collection
```bash
python manage.py collectstatic --noinput --verbosity 2
```
✅ Should show all static files being collected

### Create Superuser (for admin panel)
```bash
python manage.py createsuperuser
```
Then visit: `/admin/`

---

## Quick Checklist for Deployment

- [ ] `requirements.txt` exists and has all packages
- [ ] `ALLOWED_HOSTS` includes your domain
- [ ] `DEBUG = False` in production settings
- [ ] `STATIC_ROOT` is configured
- [ ] `STATIC_URL` is set to `/static/`
- [ ] WhiteNoise middleware is in MIDDLEWARE list
- [ ] `.gitignore` ignores `db.sqlite3`, `staticfiles/`, `venv/`
- [ ] `python manage.py check` passes
- [ ] `python manage.py migrate` completes
- [ ] `python manage.py collectstatic` works
- [ ] Changes pushed to GitHub
- [ ] Virtual environment activated on PythonAnywhere
- [ ] Static files configured in Web app settings
- [ ] Web app reloaded after changes

---

## Emergency Troubleshooting

### If nothing works:

1. **Activate correct virtual environment:**
```bash
source ~/.virtualenvs/mysite/bin/activate
```

2. **Check if packages installed:**
```bash
pip list | grep Django
pip list | grep gunicorn
pip list | grep whitenoise
```

3. **Reinstall from requirements:**
```bash
pip install --upgrade -r requirements.txt
```

4. **Check project structure:**
```bash
ls -la ~/quiz2-pelec/Registration/
```
Should show: `manage.py`, `requirements.txt`, `Registration/` folder, `events/` folder

5. **Check WSGI file syntax:**
```bash
python -c "import Registration.wsgi; print('WSGI OK')"
```

---

## Get Help

If error persists:

1. Check PythonAnywhere error logs: Web app → Error log tab
2. Enable DEBUG temporarily to see full error
3. Check forum: https://www.pythonanywhere.com/forums/
4. Django docs: https://docs.djangoproject.com/

