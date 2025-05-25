# Authentication & Authorization

HopeConnect uses **JSON Web Tokens (JWT)** for stateless, secure authentication and **Django REST Framework (DRF)**'s permission system for role-based access control.

---

## 1. 🔐 JWT Token Workflow

### 1.1 Login

**Endpoint:** `POST /api/auth/login/`  
**Payload:**

```json
{
  "email": "user@example.com",
  "password": "s3cr3t!"
}
```

**Response:**

```json
{
  "access": "<jwt-access-token>",
  "refresh": "<jwt-refresh-token>"
}
```

- **Access Token**: Short-lived (e.g., 15 minutes), used for API authentication.
- **Refresh Token**: Long-lived (e.g., 7 days), stored client-side to get new access tokens without re-login.

---

### 1.2 Using the Access Token

Add to every protected request header:

```
Authorization: Bearer <jwt-access-token>
```

DRF automatically decodes and verifies it on each request.

---

### 1.3 Refreshing Tokens

**Endpoint:** `POST /api/auth/refresh/`  
**Payload:**

```json
{
  "refresh": "<jwt-refresh-token>"
}
```

**Response:**

```json
{
  "access": "<new-jwt-access-token>"
}
```

> 🔁 Used to issue a new access token when the old one expires, without re-entering credentials.

---

### 1.4 Logout / Blacklisting

**Endpoint:** `POST /api/auth/logout/`  
**Payload:**

```json
{
  "refresh": "<jwt-refresh-token>"
}
```

> 🚫 This refresh token is blacklisted and cannot be reused.

---

## 2. ⚙️ Configuration & Code

### 2.1 Settings (`settings.py`)

```python
REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": (
        "rest_framework_simplejwt.authentication.JWTAuthentication",
    ),
    "DEFAULT_PERMISSION_CLASSES": (
        "rest_framework.permissions.IsAuthenticated",
    ),
}

from datetime import timedelta

SIMPLE_JWT = {
    "ACCESS_TOKEN_LIFETIME": timedelta(minutes=15),
    "REFRESH_TOKEN_LIFETIME": timedelta(days=7),
    "ROTATE_REFRESH_TOKENS": True,
    "BLACKLIST_AFTER_ROTATION": True,
}
```

---

### 2.2 URLs (`urls.py`)

```python
from rest_framework_simplejwt.views import (
    TokenObtainPairView,
    TokenRefreshView,
)
from your_app.views import LogoutView

urlpatterns = [
    path('api/auth/login/', TokenObtainPairView.as_view(), name='token_obtain_pair'),
    path('api/auth/refresh/', TokenRefreshView.as_view(), name='token_refresh'),
    path('api/auth/logout/', LogoutView.as_view(), name='token_logout'),
]
```

---

### 2.3 Logout View (`views.py`)

```python
from rest_framework_simplejwt.tokens import RefreshToken
from rest_framework.views import APIView
from rest_framework.response import Response
from rest_framework import status
from rest_framework.permissions import IsAuthenticated

class LogoutView(APIView):
    permission_classes = (IsAuthenticated,)

    def post(self, request):
        refresh_token = request.data.get("refresh")
        token = RefreshToken(refresh_token)
        token.blacklist()
        return Response(status=status.HTTP_205_RESET_CONTENT)
```

---

## 3. 👥 Roles & Permissions

### 3.1 User Roles

HopeConnect defines four primary user roles:

| Role       | Description                                      |
|------------|--------------------------------------------------|
| `DONOR`     | Can create/view donations and sponsorships       |
| `ORPHANAGE` | Manages orphan profiles and sponsorships         |
| `VOLUNTEER` | Can create volunteer offers and accept matches   |
| `ADMIN`     | Full access to all resources (user management)   |

---

### 3.2 Role Field in `accounts/models.py`

```python
class User(AbstractBaseUser, PermissionsMixin):
    class Roles(models.TextChoices):
        DONOR = "DONOR", "Donor"
        ORPHANAGE = "ORPHANAGE", "Orphanage Staff"
        VOLUNTEER = "VOLUNTEER", "Volunteer"
        ADMIN = "ADMIN", "Administrator"

    email = models.EmailField(unique=True)
    role = models.CharField(max_length=20, choices=Roles.choices)
    is_active = models.BooleanField(default=True)
    # ...
```

---

### 3.3 Custom Permission Class (`permissions.py`)

```python
from rest_framework import permissions

class IsRole(permissions.BasePermission):
    """
    Allows access only to users with a specific role.
    Usage: permission_classes = [IsAuthenticated, IsRole('DONOR')]
    """
    def __init__(self, required_role):
        self.required_role = required_role

    def has_permission(self, request, view):
        return (
            request.user
            and request.user.is_authenticated
            and request.user.role == self.required_role
        )
```

---

### 3.4 Applying Permissions in Views

```python
from rest_framework import viewsets
from .permissions import IsRole
from rest_framework.permissions import IsAuthenticated

class DonationViewSet(viewsets.ModelViewSet):
    queryset = Donation.objects.all()
    serializer_class = DonationSerializer

    def get_permissions(self):
        if self.action == 'create':
            return [IsAuthenticated(), IsRole('DONOR')]
        return [IsAuthenticated()]
```

---

## 4. ✅ Summary

- **JWT**: Stateless access & refresh tokens secure all API calls.
- **Roles**: `DONOR`, `ORPHANAGE`, `VOLUNTEER`, `ADMIN` enable fine-grained control.
- **Permissions**: Custom classes enforce access per role and view.
- **Logout**: Refresh tokens are blacklisted for security.

With this structure, **HopeConnect** provides robust security, clear access boundaries, and scalable user management.
