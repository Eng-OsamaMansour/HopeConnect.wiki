

# HopeConnect - Wiki Home

**HopeConnect** is a Django-based backend platform designed to manage humanitarian aid, donations, orphan sponsorships, and volunteer services for children affected by the war in Gaza.

🎯 **Primary Goal**: Connect donors, sponsors, and volunteers with orphanages and children in need.

## 🌟 Key Objectives

- Provide a structured API for managing orphanages, orphans, and volunteers.
- Track and manage donations, both financial and material.
- Handle emergency and sponsorship campaigns.
- Use machine learning (NLP) to classify reports and alerts.
- Notify users using smart alerts powered by Google Cloud Pub/Sub.

## 🧩 Main Functional Modules

- **accounts** – Authentication, registration, and permission control.
- **donations** – Donations management system.
- **orphanages** & **orphan** – Orphanage and child profile management.
- **campaigns** – Emergency aid and sponsorship campaigns.
- **matcher** – NLP module for classifying reports and matching alerts.
- **logistics, impact, payments** – Supporting modules for handling operations.

## ☁️ Hosted On

- **Google Cloud Functions** – Main API execution
- **Google Cloud Run** – Dockerized NLP service
- **Cloud SQL** – Database
- **Pub/Sub** – Event-based alert notifications

---

📌 Use the sidebar to navigate to more technical documentation pages.
