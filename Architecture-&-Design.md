# Architecture & Design

**HopeConnect’s backend** is implemented in Django (v5.2.1) using a modular, service-oriented structure. It uses **MySQL** for relational data, **Celery + Redis** for background tasks, **Django Channels** for real-time WebSockets, and **Stripe** for payment processing.

---

## 🧱 Technology Stack

### 🐍 Language & Framework

HopeConnect is built with:

- **Python 3.10**
- **Django 5.2.1**
- **Django REST Framework** for API endpoints

```python
INSTALLED_APPS = [
    'rest_framework',
    'drf_spectacular', 'drf_spectacular_sidecar',
    'accounts', 'campaigns', 'donations', 'logistics',
    'orphanages', 'orphan', 'volunteers', 'payment', 'matcher',
    'channels', 'django_extensions', 'debug_toolbar',
]

REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": (
        "rest_framework_simplejwt.authentication.JWTAuthentication",
    ),
    "DEFAULT_PERMISSION_CLASSES": (
        "rest_framework.permissions.IsAuthenticated",
    ),
    "DEFAULT_SCHEMA_CLASS": "drf_spectacular.openapi.AutoSchema",
}
```

---

### 🗃️ Database

**MySQL 8**, configured using `dj_database_url` in `settings.py`:

```python
DATABASES = {
    "default": dj_database_url.parse(
        f"mysql://{os.getenv('DB_USER')}:{os.getenv('DB_PASSWORD')}@"
        f"{os.getenv('DB_HOST')}:{os.getenv('DB_PORT')}/{os.getenv('DB_NAME')}",
        engine="django.db.backends.mysql",
        conn_max_age=600,
    )
}
```

---

### ⏱️ Async & Background Tasks

**Celery** (with Redis as broker) handles:

- Email notifications
- Scheduled jobs
- Semantic matching

```python
# celery.py
app = Celery('hopeconnect')
app.config_from_object('django.conf:settings', namespace='CELERY')
app.autodiscover_tasks()

CELERY_BROKER_URL = "redis://hope_redis:6379/0"

CELERY_BEAT_SCHEDULE = {
    "run-semantic-matching": {
        "task": "matcher.tasks.run_semantic_matching",
        "schedule": crontab(hour=0, minute=1),
    },
}
```

---

### 🔌 Real-Time WebSockets

**Django Channels** handles WebSocket connections:

```python
# asgi.py
application = ProtocolTypeRouter({
    "http": get_asgi_application(),
    "websocket": URLRouter(orphanages.routing.websocket_urlpatterns),
})

CHANNEL_LAYERS = {
    "default": {
        "BACKEND": "channels_redis.core.RedisChannelLayer",
        "CONFIG": {
            "hosts": [("redis", 6379)]
        }
    }
}
```

---

### 💳 Payment Integration

**Stripe SDK** handles Payment Intents. Webhooks are handled using environment variables:

- `STRIPE_SECRET_KEY`
- `STRIPE_WEBHOOK_SECRET`

These are loaded via `.env` in `settings.py`.

---

## 🧭 High-Level Architecture Diagram

```dot
digraph HopeConnect {
  rankdir=LR

  subgraph cluster_api {
    label="Django REST API"
    Auth -> Users -> Donations -> Deliveries -> Payments -> Orphans -> Sponsors -> Volunteers -> Matcher
  }

  Auth -> DB
  Users -> DB
  Donations -> Stripe
  Payments -> Stripe
  Deliveries -> DB
  Volunteers -> Matcher
  Matcher -> DB
  Django -> Celery
  Celery -> Redis
  Django -> Channels
  Channels -> Redis
}
```

---

## 📦 Core Data Models

### 👤 User (`accounts.User`)
- Fields: `id`, `email`, `password`, `role`, `is_active`
- Roles: `DONOR`, `ORPHANAGE`, `VOLUNTEER`, `ADMIN`
- Set via `AUTH_USER_MODEL` in settings

---

### 🎁 Donation (`donations.models.Donation`)
- Fields: `donor`, `campaign`, `platform_fee`, `status`, `created_at`
- Specialized models:
  - `GeneralDonation` (material items, quantity)
  - `EducationDonation`, `MedicalDonation`, `MoneyDonation` (amount, currency, payment_intent_id)
- Status transitions handled via API (e.g., `PATCH /api/donations/{id}/status/`)

---

### 🚚 Delivery (`logistics.models.Delivery`)
- One-to-one with a `Donation`
- Fields:
  - `status` (PENDING → IN_TRANSIT → DELIVERED)
  - `pickup_location`, `dropOff_location`, `current_location`
  - `pickup_date`, `dropOff_date`
- Coordinates stored in separate `Location` model

---

### 🧒 Orphan & Sponsorship
#### Orphan (`orphan.models.Orphan`)
- Fields: `personal_info`, `education_status`, `health_info`

#### OrphanSponsor
- Links `donor → orphan`
- Tracks `is_active`, `created_at`

> Updates trigger Celery-based email notifications via `orphan.tasks`

---

### 📢 Campaign (`campaigns.models.Campaign`)
- Fields: `title`, `goal_amount`, `start`, `end`, `is_open`
- Categories: `GENERAL`, `EMERGENCY`
- Emergency campaigns notify all users via Celery (`notify_new_emergency_campaign`)

---

### 🤝 Volunteer & Matcher

#### VolunteerProfile
- Fields: `skills`, `availability`, `location`

#### Matcher App
- Uses Celery to run daily (or on-demand)
- Matches volunteer skills with orphanage needs

---

## ⚙️ Design Philosophy

Each component is **loosely coupled** via:
- Clear API boundaries
- Background tasks (Celery)
- Django signals for inter-app communication

✅ This ensures **maintainability**, **testability**, and **horizontal scalability**.
