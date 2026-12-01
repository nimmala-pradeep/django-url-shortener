
# Snip: URL Shortener

A full-stack URL shortener built using **Python, Django, SQL, JavaScript, HTML5 and CSS3**. It allows users to create short URLs, customize aliases, set link expiration dates and track link-click analytics.

## Features

- Generate unique 6-character short URLs.
- Create custom aliases for shortened links.
- Set optional link expiration (1–365 days).
- Track total clicks, last accessed time and 7-day click statistics.
- Validate URLs and handle appropriate HTTP status codes (201, 400, 404, 409, 410, 429).
- Per-IP rate limiting on link creation (20 requests per minute, configurable).
- CSRF-protected JSON API.
- Django Admin panel for managing links and clicks.
- 13 automated tests.
- Dockerfile for deployment.

## Technologies Used

- **Backend:** Python, Django
- **Database:** SQLite (PostgreSQL-ready)
- **Frontend:** HTML5, CSS3, JavaScript
- **API:** REST API, JSON
- **Testing:** Django Test Framework
- **Deployment:** Docker

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/nimmala-pradeep/django-url-shortener.git
cd django-url-shortener
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

### 3. Activate the Virtual Environment

**Windows PowerShell:**

```powershell
.\venv\Scripts\Activate.ps1
```

**Windows Command Prompt:**

```cmd
venv\Scripts\activate.bat
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Apply Database Migrations

```bash
python manage.py migrate
```

### 6. Run the Development Server

```bash
python manage.py runserver
```

Open your browser:

http://127.0.0.1:8000/

## Admin Panel

Create a superuser account:

```bash
python manage.py createsuperuser
```

Visit:

http://127.0.0.1:8000/admin/

## Running Tests

Run the automated test suite:

```bash
python manage.py test
```

The project includes 13 automated tests covering important application functionality.

## API Documentation

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/shorten` | Creates a shortened URL |
| GET | `/<code>` | Redirects to the original URL and records the click |
| GET | `/api/stats/<code>` | Retrieves click statistics |

### Example POST Request

```json
{
  "url": "https://example.com",
  "alias": "my-link",
  "expires_in_days": 7
}
```

The POST endpoint requires a CSRF token through the `X-CSRFToken` header. The bundled frontend handles this automatically.

## Project Structure

```text
django-url-shortener/
│
├── config/
│   └── settings.py
│
├── shortener/
│   ├── models.py
│   ├── views.py
│   ├── utils.py
│   └── tests.py
│
├── templates/
│   └── shortener/
│
├── static/
│   └── shortener/
│
├── manage.py
├── requirements.txt
├── Dockerfile
└── README.md
```

## Deployment

The project includes a Dockerfile and can be prepared for deployment on platforms such as Render, Railway or Fly.io.

Configure the following environment variables:

```text
DJANGO_SECRET_KEY=your-secret-key
DJANGO_DEBUG=0
DJANGO_ALLOWED_HOSTS=your-app.onrender.com
DJANGO_CSRF_TRUSTED_ORIGINS=https://your-app.onrender.com
```

**Note:** SQLite data may not persist across container redeployments without persistent storage. PostgreSQL is recommended for production deployments. For multiple workers, use a shared cache such as Redis for rate limiting.

## Design and Implementation

- Generates short codes using Python's `secrets.choice` with a 62-character alphabet.
- Handles unique-code collisions using database constraints and retries.
- Uses Django `F()` expressions for atomic click-count updates.
- Uses HTTP 302 redirects to ensure each visit is recorded instead of relying on browser-cached permanent redirects.

## Author

**Nimmala Dhana Venkata Pradeep**

GitHub: https://github.com/nimmala-pradeep

LinkedIn: https://linkedin.com/in/pradeep-nimmala-93135a350
