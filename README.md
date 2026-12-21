# Spring-React-Starter

A full-stack authentication starter built with Spring Boot and React. It includes JWT-based authentication, OTP verification, and password recovery.

## Project structure

- `v1/` — Spring Boot REST API
- `Web-UI/web-ui/` — React + TypeScript frontend (Vite)

## Run locally

Start the backend from `v1/`:

```bash
./mvnw spring-boot:run
```

Start the frontend from `Web-UI/web-ui/`:

```bash
npm install
npm run dev
```

Configure database and email settings with the `DB_USERNAME`, `DB_PASSWORD`, `MAIL_USERNAME`, and `MAIL_PASSWORD` environment variables. Do not commit credentials.
