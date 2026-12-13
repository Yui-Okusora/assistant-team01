# Backend setup

PoseXimi's backend consists of a Node.js gateway serving the frontend and API, PostgreSQL for accounts and sessions, SMTP for email verification/reset codes, and an optional Python FastAPI AI service. The gateway listens on `127.0.0.1:5500` by default.

## Requirements

- Node.js **22.12 or later** (see `package.json`).
- PostgreSQL **13 or later**.
- An SMTP account for real registration and password-reset email flows.
- Optional AI service: Python dependencies in `backend/ai/requirements.txt` and access to the configured model services. Hardware/model requirements depend on the selected models.

## 1. Configure PostgreSQL and environment

Create a database, for example:

```sql
CREATE DATABASE poseximi;
```

Create `.env` in the repository root. The Node backend loads this file automatically. Example settings:

```dotenv
NODE_ENV=development
HOST=127.0.0.1
PORT=5500
DATABASE_URL=postgresql://poseximi_user:YOUR_DB_PASSWORD@localhost:5432/poseximi
PGSSLMODE=disable

SMTP_HOST=smtp.example.com
SMTP_PORT=465
SMTP_SECURE=true
SMTP_USER=your-account@example.com
SMTP_PASS=your-smtp-password
MAIL_FROM="PoseXimi <your-account@example.com>"

OTP_SECRET=PASTE_A_RANDOM_SECRET_AT_LEAST_32_CHARACTERS
APP_ORIGIN=http://localhost:5500
```

Generate a suitable OTP secret with:

```sh
node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
```

Keep the secret stable across restarts and private. For Gmail, use an App Password when 2-step verification is enabled. Never commit `.env`. Use a least-privilege PostgreSQL account outside local development.

For PostgreSQL requiring TLS, configure `PGSSLMODE=require`; the current pool configuration verifies the server certificate. The `PGSSLMODE` setting is not a substitute for provider-specific CA configuration where required.

## 2. Install, migrate, and start

From the repository root:

```sh
npm install
npm run db:migrate
npm start
```

Then open <http://localhost:5500>. `node server.mjs` is also a supported entry point. Do not open `index.html` with `file://` or use a static-only development server when testing API, database, or email features.

Migrations in `backend/sql/` are applied by `backend/migrate.mjs` in filename order. They create/update the user, image metadata, session, password reset, email verification, benchmark, and audit-log schema. For an existing production database, review migration behavior and back up data before applying schema changes. Existing `.local-data/users.json` accounts are not imported automatically.

## 3. Optional AI service

Install the Python dependencies from the repository root:

```sh
python -m pip install -r backend/ai/requirements.txt
```

Configure the AI settings needed by your deployment in the same root `.env`. The AI service defaults to `127.0.0.1:8001`; the Node gateway proxies AI endpoints to it. The setup has historically used settings such as:

```dotenv
AI_BACKEND_URL=http://127.0.0.1:8001
AI_HOST=127.0.0.1
AI_PORT=8001
ROUTER_URL=http://127.0.0.1:8000
DB_DSN=postgresql://poseximi_user:YOUR_DB_PASSWORD@localhost:5432/poseximi
```

Model IDs and additional options are pipeline/deployment-specific; consult `backend/ai/pose_pipeline_plugin.py` and your model-serving configuration rather than assuming the example model names are installed. Start both services in separate terminals:

```sh
npm run start:ai
```

```sh
npm start
```

The Node gateway exposes the AI service under `/api/v1/`. Endpoints include `GET /api/v1/health` and pipeline operations such as `POST /api/v1/validate-upload`, `/api/v1/pose-candidates`, `/api/v1/preview`, and `/api/v1/similarity`. AI-dependent functionality requires the AI service and its model dependencies to be available.

In production, configure `AI_REQUIRE_AUTH=1` (the default when `NODE_ENV=production`) to require a verified account session for AI routes; the health endpoint remains accessible. Keep the AI service bound to loopback/private networking rather than exposing it directly to the public internet.

## 4. Authentication behavior and API

Verification/reset codes expire after 10 minutes, are single-use, and are stored as HMACs rather than plaintext. The API enforces failed-attempt and resend limits. Passwords use `scrypt`; session tokens are stored hashed in PostgreSQL.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/api/auth/register` | Register and send email verification code |
| `POST` | `/api/auth/verify-email` | Verify an email address |
| `POST` | `/api/auth/resend-verification` | Send another verification code |
| `POST` | `/api/auth/login` | Sign in with username/email and password |
| `GET` | `/api/auth/me` | Get the current session account |
| `POST` | `/api/auth/logout` | End the current session |
| `POST` | `/api/auth/forgot-password` | Request a password-reset code |
| `POST` | `/api/auth/reset-password` | Reset password and revoke old sessions |

The frontend and API are served on the same origin; no CORS setup is needed for the normal deployment.

## 5. Tests

```sh
npm run test:auth
npm run test:ai
npm test
```

Automated authentication tests use test doubles for database and mail behavior; passing them does not verify live PostgreSQL or SMTP credentials. Real end-to-end authentication requires both services. AI tests include gateway/service checks; actual model-backed behavior requires the corresponding runtime and models.

## 6. Production checklist

- Set `NODE_ENV=production` and `APP_ORIGIN=https://your-domain`. The server rejects production configuration without an HTTPS origin.
- Terminate HTTPS at a trusted reverse proxy and configure `TRUST_HTTPS=1` where required so secure-cookie handling recognizes forwarded HTTPS.
- Set strong, private database and SMTP credentials, and a stable random `OTP_SECRET` of at least 32 characters.
- Keep PostgreSQL and the AI service off public interfaces; use TLS and provider-specific CA settings where appropriate.
- Keep AI authentication enabled unless the routes are protected by an equivalent trusted layer.
- Review the example Nginx and systemd configuration under `deploy/`; adapt paths, users, and domain names before use.
- Plan cleanup of expired sessions and one-time codes, and backups/retention for user data and audit logs.
