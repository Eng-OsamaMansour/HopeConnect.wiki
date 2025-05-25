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

