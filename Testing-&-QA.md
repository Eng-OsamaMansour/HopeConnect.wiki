# Testing & QA

This page outlines how to run automated tests, use the Postman collection, and verify functionality manually for the **HopeConnect** platform.

---

## 1. ✅ Automated Tests with PyTest

All unit and integration tests are located in the `/tests/` directory.

To run the full test suite:

```bash
# From your virtual environment
pytest --maxfail=1 --disable-warnings -q
```

- `--maxfail=1`: stops after the first failure  
- `--disable-warnings`: hides warnings for cleaner output  
- `-q`: produces concise output

### 📈 Coverage Report

Optionally, generate an HTML report:

```bash
pytest --maxfail=1 --disable-warnings --cov=hopeconnect --cov-report=html
open htmlcov/index.html
```

> 🎯 Aim for ≥ **80%** test coverage — especially on:
- Payments and Stripe webhook handling  
- Role-based permissions  
- Celery background tasks

---

## 2. 📬 Postman Collection

A complete Postman collection is included in the project root:

- **File**: `hopeconnect_postman_collection.json`

### Covered Endpoints:

- Auth (login, refresh, logout)
- User management (create, update, deactivate)
- Donations: General, Medical, Education, Money
- Donation reports & status updates
- Deliveries: Create, Update, List
- Orphan management and sponsorship
- Orphanage CRUD, reviews, and need requests
- Volunteer profiles & offers
- Semantic Matcher
- Campaigns

### 🛠️ Import Instructions

1. Open **Postman** → Click **Import** → Select the JSON file.
2. Create or choose an environment with these variables:
   - `base_url`: `http://localhost:8000`
   - `access_token`: *(empty initially)*
   - `refresh_token`: *(empty initially)*
3. Go to the Auth → Login request, enter test user credentials, and send.
4. Copy returned tokens into environment variables.
5. Use folders or run requests in order manually.

---

## 3. 🧪 Manual Verification Checklist

Use this checklist to verify all main functionalities are working correctly in a fresh deployment.

### 🔐 Authentication

- [ ] Register new user → `POST /api/users/create/`
- [ ] Log in → `POST /api/auth/login/`
- [ ] Refresh token → `POST /api/auth/refresh/`
- [ ] Logout & test blacklisted token → `POST /api/auth/logout/`

### 👤 User Profile

- [ ] Get current user → `GET /api/users/me/`
- [ ] Update profile → `PATCH /api/users/me/update/`
- [ ] Deactivate self → `DELETE /api/users/me/delete/`

### 🎁 Donations & Reports

- [ ] Create material donation → `POST /api/donations/general/`
- [ ] Create money donation (test Stripe card) → `POST /api/donations/money/`
- [ ] List my donations → `GET /api/donations/donor/`
- [ ] Create report → `POST /api/donations/{id}/report/`
- [ ] List reports → `GET /api/donations/{id}/reports/`
- [ ] Update status → `PATCH /api/donations/{id}/status/`

### 🚚 Deliveries

- [ ] Schedule pickup → `POST /api/deliveries/create/`
- [ ] List all (admin) → `GET /api/deliveries/`
- [ ] List donor’s → `GET /api/deliveries/donor/`
- [ ] Update status → `PATCH /api/deliveries/{id}/status/`

### 🧒 Orphans & Sponsorship

- [ ] Create orphan → `POST /api/orphans/`
- [ ] Add update → `POST /api/orphans/{id}/updates/`
- [ ] List updates → `GET /api/orphans/{id}/updates/list/`
- [ ] Sponsor orphan → `POST /api/orphans/sponsor/?orphan_id=...&monthly_amount=...`
- [ ] Cancel sponsorship → `PATCH /api/orphans/sponsor/cancel/`

### 🏠 Orphanages & Needs

- [ ] Create/update orphanage → `POST /api/orphanages/create/`, `PATCH /api/orphanages/{id}/`
- [ ] Create/update need → `POST /api/orphanages/need-requests/create/`, `PATCH /api/orphanages/need-requests/{id}/`
- [ ] Create/list reviews → `POST /api/orphanages/{id}/reviews/create/`, `GET /api/orphanages/{id}/reviews/`

### 🤝 Volunteers & Matcher

- [ ] Create profile → `POST /api/volunteers/`
- [ ] Create offer → `POST /api/volunteer-offers/create/`
- [ ] List matches → `GET /api/matcher/`

### 📢 Campaigns

- [ ] Create campaign → `POST /api/campaigns/`
- [ ] List open campaigns → `GET /api/campaigns/open/`
- [ ] Close campaign → `POST /api/campaigns/{id}/close/`
- [ ] List donations → `GET /api/campaigns/{id}/donations/`

---

✅ After each step, validate:
- HTTP status codes (200, 201, 204, etc.)
- JSON structure correctness
- Related data is created or updated in the database
