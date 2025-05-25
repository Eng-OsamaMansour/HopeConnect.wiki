# Getting Started

## Prerequisites

- Docker & Docker Compose  
- Git  
- An environment file named `.env` containing:

  ```ini
  SECRET_KEY=your_django_secret_key
  DB_USER=hopeuser
  DB_PASSWORD=hopepass
  DB_HOST=mysql
  DB_PORT=3306
  DB_NAME=hopeconnect
  STRIPE_SECRET_KEY=sk_test_<your_key>
  STRIPE_WEBHOOK_SECRET=whsec_<your_secret>


# 1. Clone the repository
git clone https://github.com/your-org/hopeconnect.git
cd hopeconnect

# 2. Build and launch all services
docker-compose up --build -d

# 3. Apply database migrations
docker-compose exec web python manage.py migrate

# 4. (Optional) Create a superuser
docker-compose exec web python manage.py createsuperuser

# 5. Start Celery worker
docker-compose exec worker celery -A hopeconnect worker --loglevel=info

# 6. Start Celery beat scheduler
docker-compose exec worker celery -A hopeconnect beat --loglevel=info
