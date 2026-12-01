# BookIt SaaS - RESTful API Documentation (v1)

This API is designed to be consumed by both the mobile application (**Ionic**) and the web application (**Vue 3**).

- **Base URL:** `http://localhost:8000/api/v1` (or your configured XAMPP virtual host / production environment).
- **Data Format:** `JSON` for all requests and responses.
- **Recommended Request Headers:**
  ```http
  Accept: application/json
  Content-Type: application/json
  ```
- **Authentication:** Laravel Sanctum using Bearer Tokens:
  ```http
  Authorization: Bearer <YOUR_SANCTUM_TOKEN>
  ```

---

## Standard Response Structure

### Success (`200 OK` / `201 Created`):
```json
{
  "success": true,
  "message": "Operation successful (optional)",
  "data": { ... }
}
```

### Validation Error (`422 Unprocessable Entity`):
```json
{
  "success": false,
  "message": "Error de validación",
  "errors": {
    "campo": ["Descripción del error"]
  }
}
```

---

## 1. Authentication (`/api/v1/auth`)

| Method | Endpoint | Authentication | Description |
|---|---|---|---|
| `POST` | `/auth/register` | Public | Register a new customer |
| `POST` | `/auth/login` | Public | Sign in and obtain a Bearer Token |
| `GET` | `/auth/me` | Required | Get authenticated user information and assigned business |
| `PUT` | `/auth/profile` | Required | Update user profile information |
| `POST` | `/auth/logout` | Required | Sign out and revoke the current token |

### `POST /auth/register`

**Request Body:**
```json
{
  "name": "Juan Perez",
  "email": "juan@example.com",
  "password": "password123",
  "password_confirmation": "password123"
}
```

### `POST /auth/login`

**Request Body:**
```json
{
  "email": "juan@example.com",
  "password": "password123"
}
```

**Response:**
```json
{
  "success": true,
  "message": "Inicio de sesión exitoso.",
  "data": {
    "user": {
      "id": 1,
      "name": "Juan Perez",
      "email": "juan@example.com",
      "role": "client",
      "business_id": null
    },
    "token": "1|abcdef123456...",
    "token_type": "Bearer"
  }
}
```

The `role` field accepts the following values: `client`, `admin_business`, and `super_admin`.

---

## 2. Public Business Catalog & Availability (`/api/v1/businesses`)

| Method | Endpoint | Authentication | Description |
|---|---|---|---|
| `GET` | `/businesses` | Public | List businesses (supports `?search=text`) |
| `GET` | `/businesses/{slug}` | Public | Retrieve business details, services, and operating hours |
| `GET` | `/businesses/{slug}/services` | Public | Retrieve active services offered by a business |
| `GET` | `/businesses/{slug}/hours` | Public | Retrieve weekly operating hours |
| `GET` | `/businesses/{slug}/availability?date=YYYY-MM-DD` | Public | Retrieve available time slots for a specific date |

### `GET /businesses/{slug}/availability?date=2026-11-02`

This endpoint allows Ionic and Vue to directly render a grid of available time-slot buttons:

```json
{
  "success": true,
  "data": {
    "date": "2026-11-02",
    "is_open": true,
    "available_slots": [
      { "time": "08:00", "available": true, "reason": "Disponible" },
      { "time": "09:00", "available": false, "reason": "Horario ocupado" },
      { "time": "10:00", "available": true, "reason": "Disponible" }
    ]
  }
}
```

---

## 3. Customer Appointments (`/api/v1`)

| Method | Endpoint | Authentication | Description |
|---|---|---|---|
| `GET` | `/my-appointments` | Required | Retrieve the authenticated user's appointment history |
| `POST` | `/appointments` | Required | Book a new appointment with SaaS validation rules |
| `GET` | `/appointments/{id}` | Required | Retrieve details of an appointment owned by the authenticated user |
| `PATCH` | `/appointments/{id}/cancel` | Required | Cancel an appointment owned by the authenticated user |

### `POST /appointments`

**Request Body:**
```json
{
  "service_id": 1,
  "appointment_time": "2026-11-02 10:00:00",
  "staff_name": "Asignado por Recepción",
  "notes": "Preferencias de la cita"
}
```

The `staff_name` and `notes` fields are optional.

The endpoint also accepts `fecha_cita: "2026-11-02"` and `hora_cita: "10:00"` instead of `appointment_time`.

---

## 4. Tenant Business Dashboard (`/api/v1/tenant`)

**Requirements:** Bearer Token with the `admin_business` or `super_admin` role.

### Dashboard & Business Profile

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/tenant/dashboard` | Retrieve operational metrics (total appointments, confirmed appointments, appointments scheduled for today, etc.) |
| `GET` | `/tenant/business` | Retrieve the business's own information and operating hours |
| `PUT` | `/tenant/business` | Update business name, description, or image |
| `PUT` | `/tenant/business/hours` | Configure weekly operating hours |

### Services (CRUD)

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/tenant/services` | List the business's services |
| `POST` | `/tenant/services` | Create a new service |
| `GET` | `/tenant/services/{id}` | Retrieve service details |
| `PUT` | `/tenant/services/{id}` | Update a service |
| `DELETE` | `/tenant/services/{id}` | Delete a service |

### Appointments & Calendar

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/tenant/appointments` | List appointments with filters (`?date=`, `?status=`, etc.) |
| `GET` | `/tenant/appointments/calendar` | Retrieve data formatted for FullCalendar, Ionic, and Vue calendars |
| `POST` | `/tenant/appointments` | Manually schedule an appointment for an external customer through reception |
| `PUT` | `/tenant/appointments/{id}` | Update an appointment |
| `PATCH` | `/tenant/appointments/{id}/status` | Change appointment status (`confirmed`, `completed`, `cancelled`) |
| `GET` | `/tenant/appointments/{id}/pdf` | Download an appointment confirmation PDF |
| `GET` | `/tenant/appointments/report/pdf?periodo=mes` | Download a weekly or monthly PDF report |

---

## 5. Global Super Admin Console (`/api/v1/superadmin`)

**Requirements:** Bearer Token with the `super_admin` role.

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/superadmin/dashboard` | Retrieve global SaaS platform metrics |
| `GET` | `/superadmin/businesses` | List all businesses registered in the system |
| `POST` | `/superadmin/businesses` | Register a new business and its initial administrator |
| `GET` | `/superadmin/businesses/{id}` | Retrieve complete business details |
| `PUT` | `/superadmin/businesses/{id}` | Update business information |
| `DELETE` | `/superadmin/businesses/{id}` | Delete a business |
