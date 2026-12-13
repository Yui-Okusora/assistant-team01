
# PoseXimi

PoseXimi is a browser-based pose photography assistant delivered as a Progressive Web App (PWA). It guides users through preparing a scene, choosing poses, capturing photos, and reviewing results. Its backend provides account and email verification flows, PostgreSQL persistence, and an optional AI pipeline for image validation and pose recommendations.

## Features

- Responsive PWA with camera/capture, pose library, and session flows.
- Email-verified accounts, login sessions, password reset, and PostgreSQL storage.
- Optional FastAPI AI service, reached through the Node.js gateway.
- Security-focused request handling and deployment examples for Nginx and systemd.

## Run locally

Requirements: Node.js **22.12 or later**. PostgreSQL and SMTP are needed for the real account flows; the AI service has separate Python/model requirements.

1. Install dependencies and create/configure a PostgreSQL database. Follow [Backend setup](BACKEND_SETUP.md) for database, SMTP, environment, and AI instructions.
2. Create a `.env` file in the repository root and set at least `DATABASE_URL`, `OTP_SECRET`, and working SMTP values. Do not commit secrets.
3. Apply database migrations and start the web/API server:

   ```sh
   npm install
   npm run db:migrate
   npm start
   ```

4. Open <http://localhost:5500>.

The AI service is optional for basic app serving, but AI-dependent workflows require it and the configured model services. See [Backend setup](BACKEND_SETUP.md).

## Useful commands

| Command | Purpose |
| --- | --- |
| `npm start` | Start the Node.js web/API gateway |
| `npm run start:ai` | Start the FastAPI AI service |
| `npm run db:migrate` | Apply SQL migrations in `backend/sql/` |
| `npm test` | Run the project test suite |
| `npm run test:auth` | Run backend authentication tests |
| `npm run test:ai` | Run AI gateway integration tests |
| `npm run check` | Run source checks |

## Project layout

- `index.html`, `js/`, `css/` — PWA frontend.
- `backend/` — Node.js API, authentication, database migrations, and AI proxy/service.
- `backend/ai/` — FastAPI AI pipeline and its Python requirements.
- `deploy/` — Nginx, systemd, and deployment verification examples.
- `tests/` — automated Node.js and Python tests.

## Documentation

- [Backend setup and configuration](BACKEND_SETUP.md)
- [Contributing](CONTRIBUTING.md)
