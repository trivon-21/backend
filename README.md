# Airlux backend

Express API for Airlux in the Trivon organization.

## Stack

- Node.js 24.22.3, npm 11.21.2, and Express 5
- MongoDB with Mongoose 9
- JWT-based sessions and Firebase Admin for Google and phone verification

## Development

Use the Node.js version from `.nvmrc`. Copy `.env.example` to `.env`, set `MONGO_URI` and `MONGO_DB_NAME` for a development database, and set a strong `JWT_SECRET`. Configure `FRONTEND_URL` with the allowed frontend origin or origins.

```sh
npm ci
npm run dev
```

Use `dev` for integration and `main` for releases. The API reports readiness at `/healthz`, which returns HTTP 200 once MongoDB is connected.

## Checks

The required backend workflow runs `npm run test:hosting` on `dev`. It covers environment validation, readiness and CORS, recurring jobs, and demo mail. Run `npm test` for the legacy and domain suites. GitHub Actions also offers an on-demand **Existing suite diagnostics** workflow for those suites.

## Hosting and demos

Set the API configuration on the hosting platform using the variables in `.env.example`. To enable Google sign-in and phone verification, set `FIREBASE_SERVICE_ACCOUNT_PATH` to the server-side Firebase Admin credential file. Point the frontend at the deployed HTTPS API base ending in `/api`.

Demo mode disables recurring jobs and uses a non-delivering mail transport. For an isolated demo database, set `DEMO_PASSWORD` to at least 12 characters and run `npm run seed:demo` to create synthetic accounts and dispatch records.
