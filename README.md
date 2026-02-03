# 🔐 Django & Angular Stateless JWT Authentication

A robust, production-ready authentication system featuring a **Django REST Framework** backend and an **Angular** frontend. This project implements **Stateless JWT (JSON Web Token)** authentication with automatic token refreshing, route guards, and secure logout procedures (token blacklisting).

## 🚀 Tech Stack

**Backend**
* **Framework:** Django 4.x / Django REST Framework
* **Database:** PostgreSQL
* **Auth:** `djangorestframework-simplejwt` (Stateless)
* **Utilities:** `django-cors-headers`

**Frontend**
* **Framework:** Angular 16+ (Standalone Components & Signals ready)
* **State Management:** RxJS (BehaviorSubjects)
* **Styling:** Bootstrap / Tailwind (Optional)

---

## ✨ Key Features

### 🛡️ Authentication & Security
* **Stateless JWT:** No session cookies; uses `Access` (15 min) and `Refresh` (1 day) tokens.
* **Dual Login:** Users can log in using either **Username** or **Email**.
* **Auto-Refresh Interceptor:** Angular `HttpInterceptor` automatically catches `401 Unauthorized` errors, refreshes the token silently, and retries the failed request without logging the user out.
* **Secure Logout:** Sends the refresh token to the backend to be **Blacklisted**, ensuring it cannot be reused even if stolen.
* **Route Guards:** Functional Angular guards protect routes (e.g., `/dashboard`) from unauthenticated access.

### 👤 User Management
* **Password Recovery:** Secure 2-step password reset flow via Email (using Django's `PasswordResetTokenGenerator`).
* **User Roles:** Standard Users, Staff, and Superusers logic supported.

---

## 🛠️ Installation & Setup

### Prerequisites
* Python 3.10+
* Node.js & npm
* PostgreSQL installed and running

### 1️⃣ Backend Setup (Django)

1.  **Clone the repository**
    ```bash
    git clone [https://github.com/yourusername/project-name.git](https://github.com/yourusername/project-name.git)
    cd project-name/backend
    ```

2.  **Create and activate virtual environment**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows: venv\Scripts\activate
    ```

3.  **Install dependencies**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Configure Database**
    Update `settings.py` with your PostgreSQL credentials:
    ```python
    DATABASES = {
        'default': {
            'ENGINE': 'django.db.backends.postgresql',
            'NAME': 'your_db_name',
            'USER': 'your_db_user',
            'PASSWORD': 'your_db_password',
            'HOST': 'localhost',
            'PORT': '5432',
        }
    }
    ```

5.  **Run Migrations & Create Superuser**
    ```bash
    python manage.py migrate
    python manage.py createsuperuser
    ```

6.  **Run the Server**
    ```bash
    python manage.py runserver
    ```
    *Backend runs on: `http://localhost:8000`*

---

### 2️⃣ Frontend Setup (Angular)

1.  **Navigate to frontend directory**
    ```bash
    cd ../frontend
    ```

2.  **Install node modules**
    ```bash
    npm install
    ```

3.  **Run the application**
    ```bash
    ng serve
    ```
    *App runs on: `http://localhost:4200`*

---

## 🔌 API Endpoints Reference

| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :--- |
| **POST** | `/auth/login/` | Login with Username/Email & Password. Returns Access+Refresh tokens. | ❌ No |
| **POST** | `/api/token/refresh/` | Send Refresh token to get a new Access token. | ❌ No |
| **POST** | `/auth/logout/` | Blacklists the Refresh token on the server. | ✅ Yes |
| **POST** | `/auth/request-reset-email/` | Request a password reset link via email. | ❌ No |
| **PATCH** | `/auth/password-reset-complete/` | Set a new password using UID and Token. | ❌ No |
| **GET** | `/api/user/profile/` | Example protected route. | ✅ Yes |

---

## 🧪 Testing

### Default Users (If using the provided seed script)
| Username | Email | Password | Role |
| :--- | :--- | :--- | :--- |
| `denis_admin` | denis@nubiaedge.com | `Pass1234!` | Superuser |
| `paul_j` | paul@example.com | `Pass1234!` | User |

### How to test the Refresh Token Logic
1.  Log in to the Angular app.
2.  Open **Developer Tools > Application > Local Storage**. Observe `access_token` and `refresh_token`.
3.  Wait 15 minutes (or set `ACCESS_TOKEN_LIFETIME` to `timedelta(minutes=1)` in Django settings).
4.  Click a button that fetches data.
5.  Check the **Network Tab**. You will see:
    * Request 1: `401 Unauthorized` (Failed)
    * Request 2: `/refresh/` (Success - Got new token)
    * Request 3: Retry original request (Success)

---

## 🤝 Contributing
1.  Fork the Project
2.  Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3.  Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4.  Push to the Branch (`git push origin feature/AmazingFeature`)
5.  Open a Pull Request

## 📝 License
Distributed under the MIT License. See `LICENSE` for more information.