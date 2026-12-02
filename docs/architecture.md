# Architecture

## Runtime flow

`tst-backend/app/main.py` is the FastAPI entrypoint (`app`). It registers exception handlers, CORS middleware, routers, pagination, and a lifespan hook that calls `init_db()` before serving requests.

Routers in `app/api/` delegate to module-level services in `app/services/`. Services convert Pydantic request data to SQLAlchemy models and call repositories under `app/models/repositories/`; response schemas use `from_attributes=True` to serialize ORM attributes. Domain-specific exceptions are mapped in `app/exceptions/global_exception_handler.py`.

Router registration and the current CORS allowlist are in `app/core/config_app.py`. There is no API-wide prefix in that file; individual routers define `/auth`, `/question`, `/test`, `/topic`, and `/user`.

## Persistence

`app/models/config/database_config.py` creates one SQLAlchemy engine and session factory from `settings.DATABASE_URL`. `init_db()` imports the models and calls `Base.metadata.create_all`; it does not apply versioned migrations. The default database URL in `app/core/settings.py` is in-memory SQLite; Compose overrides it with PostgreSQL.

Questions have many tests (one-to-many) and many topics (many-to-many through `question_topics`). Deleting a question through the ORM relationship declares `all, delete-orphan` for tests, but repository deletion is a bulk query; verify database/ORM cascade behavior before relying on that relationship cascade for bulk deletes.

Repositories accept an optional SQLAlchemy session, which tests use to provide isolated databases. Production services instead construct repositories at module import time, so their sessions are long-lived rather than request-scoped. `UserRepository` additionally closes its session after writes. Treat session lifecycle as an existing architectural risk when changing persistence.

## Authentication flow

`app/services/auth_service.py` loads the Firebase service-account certificate and initializes the Firebase Admin SDK at module import. `verify_token` validates an HTTP Bearer ID token and maps decoded `sub`, `email`, and optional `role` to `TokenProviderData`.

`/auth/signup` requires a verified token and creates a local user; `/user/` reads and updates the user identified by token UID. The question router applies token verification to every endpoint. The test and topic routers currently have no router-level auth dependency; user deletion checks a token but does not enforce an admin role. Do not assume these routes are protected by the codebase's stated intentions.

## Local and container execution

The supported dev container command is `docker compose up` from `tst-backend/`; Compose waits for PostgreSQL health before starting FastAPI. The dev image runs `fastapi dev app/main.py`; the production image runs `fastapi run app/main.py`.

`PATH_FIREBASE_CREDENTIALS` is read from `.env`/the container environment and passed to `credentials.Certificate`. Ensure it points to a credential file available inside the process/container. The README's suggested credential location and Compose's Firebase volume mount are not the same path; reconcile them before changing deployment setup. TODO: confirmar intended canonical Firebase credential mount/path.
