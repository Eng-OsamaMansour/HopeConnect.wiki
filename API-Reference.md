# API Reference

All endpoints live under `{{base_url}}` and (unless noted) require the following header:

```
Authorization: Bearer <access_token>
```

---

## 1. 🔐 Authentication

### 1.1 Login  
**POST** `/api/auth/login/`  
**Request**
```json
{ "email": "...", "password": "..." }
```
**Response**
```json
{ "access": "<jwt>", "refresh": "<jwt>" }
```

### 1.2 Logout  
**POST** `/api/auth/logout/`  
**Request**
```json
{ "refresh": "<jwt>" }
```
**Response:** `205 No Content`

---

## 2. 👥 Users

### 2.1 List Users  
**GET** `/api/users/list/`  
**Response**
```json
[
  { "id": 1, "email": "a@x.com", "role": "DONOR" },
  ...
]
```

### 2.2 Create User  
**POST** `/api/users/create/`  
**Request**
```json
{ "email": "new@x.com", "password": "pw", "role": "VOLUNTEER" }
```
**Response**
```json
{ "id": 5, "email": "new@x.com", "role": "VOLUNTEER" }
```

### 2.3 Current User  
**GET** `/api/users/me/`  
**Response**
```json
{ "id": 5, "email": "...", "role": "..." }
```

### 2.4 Update Current User  
**PATCH** `/api/users/me/update/`  
**Request**
```json
{ "first_name": "Osama", "phone": "+970..." }
```

### 2.5 Delete (Deactivate) Current User  
**DELETE** `/api/users/me/delete/`  
**Response:** `204 No Content`

---

## 3. 🎁 Donations

### 3.1 General (Material) Donation  
**POST** `/api/donations/general/`  
**Request**
```json
{
  "donation_type": "ORPHAN",
  "orphan": 1,
  "description": "Winter coats",
  "material": "Clothes",
  "quantity": 10,
  "need_transportation": true
}
```

### 3.2 Education Donation  
**POST** `/api/donations/education/`  
**Request**
```json
{
  "donation_type": "CAMPAIGN",
  "campaign": 2,
  "amount": 200,
  "currency": "USD"
}
```

### 3.3 Medical Donation  
**POST** `/api/donations/medical/`  
Same schema as education, with `donation_category: "MEDICAL"`

### 3.4 Money Donation  
**POST** `/api/donations/money/`  
Same schema, with `donation_category: "MONEY"`

### 3.5 List My Donations  
**GET** `/api/donations/donor/`

### 3.6 List Donations for an Orphan  
**GET** `/api/donations/orphan/{orphan_id}/`

### 3.7 Create a Report  
**POST** `/api/donations/{pk}/report/`  
**Request**
```json
{ "report": "Delivered successfully." }
```

### 3.8 List Reports for a Donation  
**GET** `/api/donations/{pk}/reports/`

### 3.9 List My Reports  
**GET** `/api/donations/donor/reports/`

### 3.10 Update Donation Status  
**PATCH** `/api/donations/{pk}/status/`  
**Request**
```json
{ "status": "COMPLETED" }
```

---

## 4. 🚚 Deliveries (Logistics)

### 4.1 Create Delivery  
**POST** `/api/deliveries/create/`  
**Request**
```json
{
  "donation": 123,
  "pickup_location": { "latitude": 32.2, "longitude": 35.3 },
  "dropoff_location": { "latitude": 32.21, "longitude": 35.31 }
}
```

### 4.2 List All Deliveries  
**GET** `/api/deliveries/`

### 4.3 List My Deliveries  
**GET** `/api/deliveries/donor/`

### 4.4 Update Delivery Status  
**PATCH** `/api/deliveries/{pk}/status/`  
**Request**
```json
{ "status": "IN_TRANSIT" }
```

---

## 5. 🧒 Orphans & Sponsorship

### 5.1 Create Orphan  
**POST** `/api/orphans/`  
**Request**
```json
{
  "name": "Ahmad",
  "birth_date": "2015-06-01",
  "health_info": "Good",
  "education_status": "Primary"
}
```

### 5.2 Add Orphan Update  
**POST** `/api/orphans/{orphan_id}/updates/`  
**Request**
```json
{ "title": "Midterm Report", "note": "Excellent progress." }
```

### 5.3 List Orphan Updates  
**GET** `/api/orphans/{orphan_id}/updates/list/`

### 5.4 Destroy Orphan (Not Used)  
**DELETE** `/api/orphans/{pk}/`

### 5.5 Sponsor an Orphan  
**POST** `/api/orphans/sponsor/`  
No body; use query params: `?orphan_id=...&monthly_amount=...`

### 5.6 Cancel Sponsorship  
**PATCH** `/api/orphans/sponsor/cancel/`  
**Request**
```json
{ "sponsor_id": 45 }
```

### 5.7 List My Sponsorships  
**GET** `/api/orphans/sponsors/`

---

## 6. 🏠 Orphanages & Needs

### 6.1 List Orphanages  
**GET** `/api/orphanages/`

### 6.2 Create Orphanage  
**POST** `/api/orphanages/create/`  
**Request**
```json
{
  "name": "Bright Hope",
  "city": "Gaza",
  "latitude": 31.5,
  "longitude": 34.5,
  "manager": 3
}
```

### 6.3 Update Orphanage  
**PATCH** `/api/orphanages/{pk}/`

### 6.4 List Reviews  
**GET** `/api/orphanages/{pk}/reviews/`

### 6.5 Create Review  
**POST** `/api/orphanages/{pk}/reviews/create/`  
**Request**
```json
{ "stars": 5, "comment": "Very caring staff." }
```

### 6.6 Verify Orphanage  
**POST** `/api/orphanages/{pk}/verify/`

### 6.7 List Need Requests  
**GET** `/api/orphanages/need-requests/`

### 6.8 Create Need Request  
**POST** `/api/orphanages/need-requests/create/`  
**Request**
```json
{ "title": "Winter Blankets", "quantity": 20 }
```

### 6.9 Update Need Request  
**PATCH** `/api/orphanages/need-requests/{pk}/`

---

## 7. 🧠 Matcher

### 7.1 Get Matches  
**GET** `/api/matcher/`  
**Response**
```json
[
  { "volunteer": 5, "orphanage": 2, "score": 0.87 },
  ...
]
```

---

## 8. 🙋 Volunteers

### 8.1 Create Volunteer Profile  
**POST** `/api/volunteers/`  
**Request**
```json
{ "skills": ["Teaching"], "availability": { "weekdays": true } }
```

### 8.2 Update Volunteer Profile  
**PATCH** `/api/volunteers/{pk}/`

---

## 9. 📣 Volunteer Offers

### 9.1 List All Offers  
**GET** `/api/volunteer-offers/`

### 9.2 Create Offer  
**POST** `/api/volunteer-offers/create/`  
**Request**
```json
{ "title": "Homework Help", "description": "Assist kids with lessons." }
```

### 9.3 Update Offer  
**PATCH** `/api/volunteer-offers/{pk}/`

### 9.4 List My Offers  
**GET** `/api/volunteer-offers/my-requests/`

---

## 10. 📢 Campaigns

### 10.1 Create Campaign  
**POST** `/api/campaigns/`  
**Request**
```json
{ "title": "Emergency Gaza", "goal_amount": 5000, "start": "2025-06-01", "end": "2025-07-01" }
```

### 10.2 Close Campaign  
**POST** `/api/campaigns/{pk}/close/`

### 10.3 List Open Campaigns  
**GET** `/api/campaigns/open/`

### 10.4 List Campaign Donations  
**GET** `/api/campaigns/{pk}/donations/`

---

✅ You now have a complete, consistent API reference in Markdown format.
Let me know if you'd like it downloadable as `API-Reference.md`.
