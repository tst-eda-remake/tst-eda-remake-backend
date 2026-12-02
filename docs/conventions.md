# Conventions and implementation gotchas

## Commands and verification

Run backend commands from `tst-backend/`. CI uses Python 3.13 and executes:

```bash
uv sync --frozen
uv run pytest
```

Run a focused test by passing its path, for example:

```bash
uv run pytest tests/questions_test/question_service_test.py
```

Repository tests create SQLite in-memory engines and schema fixtures; service tests generally mock module-level repository instances. They do not prove that the full app starts with Firebase/PostgreSQL configured.

## Changes that need care

- Services instantiate repositories at import time. Tests patch those module-level objects (for example, `app.services.question_service.question_repository`); patch the reference used by the service, not only the repository class.
- Question update uses `model_dump(exclude_unset=True)`, preserving omitted fields. Do not assume that a missing optional field means “clear it”; explicit `null` and omitted values have different semantics.
- Question reads with `tests=true` expose only public tests. Keep that filter if changing response construction, pagination, or schemas.
- Firebase credentials are loaded and the Admin SDK initialized during import of `auth_service`; importing routes that depend on it can fail before startup if the credential path is unset or inaccessible.
- `init_db()` creates tables but no migration framework/configuration is present. Schema changes need an explicit deployment/data migration plan; `create_all` does not evolve existing tables.
- Repository methods have inconsistent transaction/error handling and session cleanup. Some catch broad exceptions; `UserRepository` closes after writes, while other repositories do not. Check the calling service and tests before changing lifecycle or return-value assumptions.
- The test and topic routers do not currently attach `verify_token`; do not treat the existence of the auth dependency in other routers as global protection.
- Compose injects PostgreSQL connection settings and mounts `./config/firebase` at `/home/node/config/firebase`; the root README describes a different credential file location. The effective certificate path is configured by `PATH_FIREBASE_CREDENTIALS`. TODO: confirmar which deployment path is canonical before editing either source.
