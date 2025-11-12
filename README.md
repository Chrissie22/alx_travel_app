# alxtravelapp

A real-world Django backend for a travel listing platform. This repository demonstrates a production-ready project structure, secure configuration with environment variables, MySQL integration, and automated API documentation via Swagger.

## Features
- Modular Django project with a `listings` app
- REST APIs built with Django REST Framework
- API docs via Swagger (drf-yasg) served at `/swagger/`
- MySQL database configuration using `django-environ`
- CORS handling with `django-cors-headers`
- Prepared for background tasks with Celery + RabbitMQ

## Quickstart

Prerequisites
- Python 3.8+
- MySQL server
- RabbitMQ (optional for Celery)
- Git

Install and run
1. Clone the repo
    ```bash
    git clone <repo-url>
    cd alxtravelapp
    ```
2. Create a virtual environment and install dependencies
    ```bash
    python -m venv .venv
    source .venv/bin/activate
    pip install -r requirements.txt
    ```
3. Create a `.env` file (copy `.env.example`) and set:
    ```
    DEBUG=False
    SECRET_KEY=your-secret
    DATABASE_URL=mysql://USER:PASSWORD@HOST:PORT/DB_NAME
    ```
4. Apply migrations and run the server
    ```bash
    python manage.py migrate
    python manage.py runserver
    ```
5. Open the API docs
    ```
    http://127.0.0.1:8000/swagger/
    ```

## Configuration notes
- Use `django-environ` to manage environment variables in `settings.py`.
- Configure CORS in `settings.py` with `django-cors-headers`.
- Database connections are defined via `DATABASE_URL` for easy deployment.

## Celery (optional)
- Start RabbitMQ and run the worker:
  ```bash
  celery -A alxtravelapp worker -l info
  ```

## Project structure (high level)
- alxtravelapp/ — Django project settings and URLs
- listings/ — core app for travel listings
- requirements.txt — project dependencies
- .env.example — example environment variables

## Contributing
- Fork, branch, commit with clear messages, and open a PR.
- Follow the existing code style and include tests for new behavior.

## License
Specify your license in `LICENSE` (e.g., MIT).

For more details, read the project documentation and code comments in the repository.
