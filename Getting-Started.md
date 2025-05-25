# Getting Started

This guide will help you set up and run **HopeConnect** on your local machine.

---

## 1. Clone the repository

```bash
git clone https://github.com/<your-org>/HopeConnect.git
cd HopeConnect
```

---

## 2. Create & activate a virtual environment

```bash
# Create virtual environment
python3 -m venv .venv

# On Linux / macOS
source .venv/bin/activate

# On Windows
.venv\Scripts\activate
```

---

## 3. Install Python dependencies

```bash
pip install -r requirements.txt
```

---

## 4. Configure environment variables

Copy the example file:

```bash
cp .env.example .env
```

Then edit `.env` to include your values:

```ini
# Database (MySQL)
DB_HOST=localhost
DB_PORT=3306
DB_NAME=hopeconnect
DB_USER=hopeuser
DB_PASSWORD=hopepass

# Django & Celery
DJANGO_SEEDING=False

# Stripe
STRIPE_SECRET_KEY=<your_stripe_secret>
STRIPE_WEBHOOK_SECRET=<your_webhook_secret>
```

> ⚙️ These are used in `hopeconnect/settings.py` via `load_dotenv()` and `dj_database_url`.

---

## 5. Initialize the database

Ensure MySQL is running and the credentials match your `.env`:

```bash
python manage.py migrate
```

Optionally, load test accounts:

```bash
python manage.py loaddata user_credentials.json
```

> 🗂️ This file is referenced in the Postman collection section of your `merged_project.txt`.

---

## 6. Launch the Django development server

```bash
python manage.py runserver
```

> 🌐 Serves both HTTP and WebSocket (via Channels/ASGI) as configured in `hopeconnect/asgi.py`.

---

## 7. Start background workers (Celery + Beat)

Open two terminal tabs or windows:

**Tab 1 – Celery worker:**

```bash
celery -A hopeconnect worker --loglevel=info
```

**Tab 2 – Celery Beat scheduler:**

```bash
celery -A hopeconnect beat --loglevel=info
```

> ⚙️ Celery app is defined in `hopeconnect/celery.py`.

---

## 8. (Optional) Run with Docker Compose

Create a `docker-compose.yml` file like this:

```yaml
version: '3.8'
services:
  db:
    image: mysql:8.0
    environment:
      MYSQL_DATABASE: hopeconnect
      MYSQL_USER: hopeuser
      MYSQL_PASSWORD: hopepass
      MYSQL_ROOT_PASSWORD: rootpass
    ports:
      - "3306:3306"

  redis:
    image: redis:7
    ports:
      - "6379:6379"

  web:
    build: .
    command: python manage.py runserver 0.0.0.0:8000
    volumes:
      - .:/code
    ports:
      - "8000:8000"
    depends_on:
      - db
      - redis

  worker:
    build: .
    command: celery -A hopeconnect worker --beat --loglevel=info
    depends_on:
      - web
      - redis
```

---

## 9. Import Postman Collection for API testing

1. Load `hopeconnect_postman_collection.json` into Postman (found in the project root).
2. Configure these Postman environment variables:

```
base_url = http://localhost:8000
access_token = <value after login>
refresh_token = <value after login>
```

Pre-built requests are available for:
- Auth
- Users
- Donations
- Deliveries
- Orphans
- Volunteers
- Matcher
- ...and more.

---

✅ You're now ready to explore **HopeConnect** APIs locally!
