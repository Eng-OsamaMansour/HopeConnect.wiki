# HopeConnect - Wiki Home

**HopeConnect** is a Django-based backend platform designed to manage humanitarian aid, donations, orphan sponsorships, and volunteer services for children affected by the war in Gaza.

**Primary Goal**: Connect donors, sponsors, and volunteers with orphanages and children in need.

##  Key Objectives

- Provide a structured API for managing orphanages, orphans, and volunteers.
- Track and manage donations, both financial and material.
- Handle emergency and sponsorship campaigns.
- Use natural language processing (NLP) to classify reports and match alerts.
- Notify users through a structured alerting system based on data content and concern relevance.

##  Main Functional Modules

- **accounts** – Authentication, registration, and permission control.
- **donations** – Donations management system.
- **orphanages** & **orphan** – Orphanage and child profile management.
- **campaigns** – Emergency aid and sponsorship campaigns.
- **matcher** – NLP module for classifying reports and matching alerts.
- **logistics, impact, payments** – Supporting modules for handling operations.

##  Project Tools

- **Django & Django REST Framework**
- **MySQL** as the database
- **Flask + Transformers (RoBERTa)** for the NLP Matcher
- **Docker Compose** (configuration provided)
- **Seed CSV File** for initial data population

---



