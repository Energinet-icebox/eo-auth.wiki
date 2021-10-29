# Requirements
- Python 3.8
- `pipenv`
- Docker

## Windows
- Ubuntu on WSL2

# pipenv
If `pipenv` is not available from the global path, instead use:
```powershell
python -m pipenv <command>
```

# Platform
You might need to clone https://github.com/Energy-Track-and-Trace/ett-platform-utils in a sibling folder.

# Database
1. Start PostgreSQL on `localhost:5432`, for example:
    ```powershell
    docker run --name some-postgres -e POSTGRES_PASSWORD=1234 -d -p 5432:5432 postgres:13.4
    ```

    **Note** If on Windows, start from WSL2 Ubuntu.
1. Delete `auth` database
    ```sql
    DROP DATABASE "auth";
    ```
1. Create `auth` database
    ```sql
    CREATE DATABASE "auth";
    ```
1. Run migrations from `src/migrations`
    ```powershell
    pipenv run alembic upgrade head
    ```

# Environment variables
For local development, create a `.env` file in the root folder with content similar to the following:
```
SERVICE_URL=http://127.0.0.1:9096
INTERNAL_TOKEN_SECRET=12345
SSN_ENCRYPTION_KEY=12345
SQL_URI=postgresql://postgres:1234@localhost:5432/auth
TOKEN_COOKIE_DOMAIN=127.0.0.1
OIDC_CLIENT_ID=<UUID>
OIDC_CLIENT_SECRET=<Base64-encoded string>
OIDC_AUTHORITY_URL=https://pp.netseidbroker.dk/op
```

# Service
1. Start `auth_api` service from `src`
    ```powershell
    pipenv run python -m auth_api
    ```
