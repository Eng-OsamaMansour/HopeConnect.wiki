# Project Overview

HopeConnect is structured as a modular Django project, with each app handling a specific part of the system. This separation improves maintainability, clarity, and scalability.

Here’s a breakdown of the main components:

---

##  Core Applications

### `accounts/`
Handles user registration, login, authentication, and permission management for different user roles (donors, volunteers, orphanage managers, admins).

### `orphanages/`
Manages orphanage profiles, including basic info, location, capacity, and status.

### `orphan/`
Stores and handles orphan profiles, linking them to orphanages and their sponsors or guardians.

### `donations/`
Tracks all types of donations (financial or item-based), who made them, and their status.

### `campaigns/`
Supports emergency and sponsorship campaigns, allowing users to contribute to specific causes.

### `volunteers/`
Handles volunteer registration, availability, and assignment to campaigns or orphanages.

---

##  NLP Module

### `matcher/`
This app integrates with a Flask-based AI service using RoBERTa-Large to:
- Classify uploaded reports or data into predefined concerns
- Trigger alerts based on matching text or concerns
- Prevent redundant concern names (e.g. “Fire” vs. “Wildfire”)

---

##  Supporting Apps

### `logistics/`, `impact/`, `payment/`, `services/`
These modules support aid delivery, impact tracking, payment processing, and other backend services.

---

##  API Routing

### `api/`
Provides a centralized place for defining and organizing API endpoints for all other apps.

---


