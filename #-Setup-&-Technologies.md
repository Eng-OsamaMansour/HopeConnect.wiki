# Setup & Technologies

This page provides a complete overview of the technologies used in the HopeConnect project and step-by-step instructions to set it up locally.

---

## Technologies Used

###  Backend
- **Django** – The main backend web framework used to build the system.
- **Django REST Framework** – Used to build RESTful APIs.
- **MySQL** – The relational database system used to store project data.
- **Flask + Transformers (RoBERTa)** – A custom NLP module found in the `matcher` app for text classification.

###  Utilities & Tools
- **Docker Compose** – Configuration available via `docker-compose.yml` (optional).
- **seed_users.csv** – Sample CSV file used to populate the database with test users.
- **manage.py** – Django’s CLI utility for running the project, applying migrations, etc.

---

##  Local Setup Guide

###  Prerequisites
Before starting, ensure you have the following installed:
- Python 3.8 or later
- pip (Python package manager)
- MySQL Server
- (Optional) Docker and Docker Compose

---

###  Step-by-Step Installation

#### 1. Clone the Repository
    git clone https://github.com/Eng-OsamaMansour/HopeConnect.git
    cd HopeConnect

#### 2. Set Up a Virtual Environment
    python -m venv venv
    source venv/bin/activate    # On Windows: venv\Scripts\activate

#### 3. Install Required Packages
    pip install django mysqlclient djangorestframework

#### 4. Configure the Database
Create a new MySQL database (e.g., hopeconnect_db)  
Then open the file:  
    HopeConnect/settings.py  
Update the `DATABASES` section with your credentials:

    DATABASES = {
        'default': {
            'ENGINE': 'django.db.backends.mysql',
            'NAME': 'hopeconnect_db',
            'USER': 'your_mysql_user',
            'PASSWORD': 'your_mysql_password',
            'HOST': 'localhost',
            'PORT': '3306',
        }
    }

#### 5. Apply Migrations
    python manage.py migrate

#### 6. (Optional) Load Seed Data
    python manage.py loaddata seed_users.csv

#### 7. Run the Development Server
    python manage.py runserver

---

 You're now ready to use the HopeConnect backend API locally and start building or testing features.
