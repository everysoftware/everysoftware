# Technology stack

[← Back to profile](./README.md)

```mermaid
flowchart LR
    API["Python & FastAPI<br/>Asynchronous services"]
    DATA["PostgreSQL & Redis<br/>Storage and caching"]
    EVENTS["Kafka & Celery<br/>Events and background jobs"]
    IAM["OAuth 2.0 & OpenID Connect<br/>Identity and access"]
    OPS["Docker, Kubernetes & OpenTelemetry<br/>Deployment and observability"]

    API --- DATA
    API --- EVENTS
    API --- IAM
    API --- OPS

    classDef core fill:#1F4B91,stroke:#1F4B91,color:#FFFFFF
    classDef data fill:#096B65,stroke:#096B65,color:#FFFFFF
    classDef events fill:#6B3BA4,stroke:#6B3BA4,color:#FFFFFF
    classDef identity fill:#9A3D56,stroke:#9A3D56,color:#FFFFFF
    classDef ops fill:#385570,stroke:#385570,color:#FFFFFF
    class API core
    class DATA data
    class EVENTS events
    class IAM identity
    class OPS ops
```

[Backend and data](#backend-and-data) · [Infrastructure and quality](#infrastructure-and-quality) · [Architecture and security](#architecture-and-security) · [Integrations and interfaces](#integrations-and-interfaces) · [Engineering practice](#engineering-practice)

## Backend and data

| Area | Technologies and practices |
| :--- | :--- |
| **Python & backend** | Python, FastAPI, Pydantic, SQLAlchemy, asyncio, HTTPX, aiohttp, Marshmallow, Pydantic Settings, uvloop, OpenAPI, dependency-injector, Uvicorn, Gunicorn, aiogram, Jinja2, Typer, Click, SQLAdmin |
| **Databases & storage** | PostgreSQL, SQL, Redis, MongoDB, S3, MinIO, SQLite, Memcached, Neo4j, TiDB, Alembic, asyncpg, PgBouncer, aiobotocore, PyMongo, aiosqlite, aiocache |
| **Messaging & background jobs** | Kafka, RabbitMQ, Celery, FastStream, aiokafka, ARQ |
| **Data processing, visualization & documents** | pandas, NumPy, Matplotlib, Seaborn, openpyxl, ReportLab, Beautiful Soup, aiofiles, aiocsv, aiostream |

## Infrastructure and quality

| Area | Technologies and practices |
| :--- | :--- |
| **Infrastructure & delivery** | Docker, Kubernetes, Linux, Git, GitHub Actions, GitLab CI/CD, Docker Compose, Docker Buildx |
| **Observability** | OpenTelemetry, Prometheus, Grafana, Sentry, Loki, Tempo, aioprometheus, Loguru |
| **Python tooling & code quality** | uv, Ruff, mypy, pre-commit, Poetry, CodeQL, Pyrefly |
| **Testing & performance** | pytest, pytest-asyncio, Locust, pytest-cov, Coverage.py, Faker |

## Architecture and security

| Area | Technologies and practices |
| :--- | :--- |
| **Architecture & access control** | Microservices, High-load systems, REST APIs, DDD, OAuth 2.0, OpenID Connect, JWT, SSO, RBAC, OTP, SOLID, OOP |
| **Security & cryptography** | JWT, cryptography, Argon2, bcrypt |
| **IAM deployment & benchmarking** | Keycloak, Authentik |

## Integrations and interfaces

| Area | Technologies and practices |
| :--- | :--- |
| **AI integrations** | OpenAI API, Gemini API, GigaChat API |
| **Cloud & service integrations** | Google Drive API, Google Sheets API |
| **Web technologies** | TypeScript, JavaScript, HTML, CSS |
| **Speech & media** | FFmpeg, Vosk, SpeechRecognition |
| **Documentation & email** | APISpec, Swagger UI, MkDocs Material, GitHub Pages, SMTP, Mailpit |
| **Automation & file transfer** | Paramiko, SCP |
| **Desktop & packaging** | PyInstaller, Tkinter |

## Engineering practice

| Area | Technologies and practices |
| :--- | :--- |
| **AI-assisted development** | Claude Code, Codex, Cursor, GitHub Copilot |
| **Engineering practices** | Mentoring, Code review, Hiring, Agile, Scrum, Algorithms & data structures |
| **Earlier experience** | Python, C / C++, PHP, Delphi, WinAPI, Reverse engineering |
