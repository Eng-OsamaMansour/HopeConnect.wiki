

This page explains how the HopeConnect system works behind the scenes — from user actions to backend processing and intelligent classification.

---

##  1. User Roles & Access

There are multiple types of users in the system:
- **Donor**: Can view campaigns, donate to orphans/orphanages.
- **Volunteer**: Can register and participate in campaigns.
- **Orphanage Manager**: Manages orphan profiles and needs.
- **Admin**: Full access to manage all resources.

Each user logs in via the `accounts/` app and receives role-based permissions.

---

## 🏠 2. Orphanage & Orphan Management

Admins and managers can:
- Create and update orphanages via the `orphanages/` app.
- Add individual orphans via the `orphan/` app.
- Link orphans to their orphanage for structured data organization.

---

##  3. Donations & Campaigns

Users can:
- Browse available `campaigns/`
- Make donations through the `donations/` app
- Each donation is linked to a donor, orphan/orphanage, and possibly a campaign
- Campaigns can be regular (ongoing) or emergency (urgent needs)

---

##  4. NLP Matcher & Alerts (AI)

Uploaded reports or textual content go through the `matcher/` app.

This is what happens:
1. The text is sent to a Flask service running a **RoBERTa model**.
2. The model determines the most relevant **concern/topic** (e.g., war damage, medical aid).
3. If the text matches an alert condition set by the user, a notification is triggered.

Alerts are based on:
- Concern type
- Keywords
- Text similarity

---

## 5. Volunteer Participation

Volunteers can:
- Sign up via the `volunteers/` app
- View available campaigns
- Be assigned by admins to specific efforts

Volunteer data is linked with campaign records for traceability.

---

##  6. Data Flow Summary

Here’s a simple end-to-end scenario:

1. A user signs up as a donor.
2. They view an active campaign and donate to a specific orphan.
3. The orphanage manager updates the orphan’s status.
4. A report is uploaded about a new concern.
5. The NLP model classifies the report as "emergency".
6. All users who set alerts for similar emergencies are notified.

---


