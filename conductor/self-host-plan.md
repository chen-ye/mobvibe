# Implementation Plan: Self-hosted Mobvibe via Docker Compose

## Objective
Set up a self-hosted instance of the Mobvibe Gateway and WebUI on the current machine using Docker Compose.

## Key Files & Context
- `docker-compose.yml` (New)
- `apps/webui/Dockerfile` (New)
- `apps/webui/nginx.conf` (New)
- `.env` (New, for Docker Compose)

## Background & Motivation
To enable easy setup, isolation, and teardown, deploying via Docker Compose is the preferred method for running a complete instance (database, backend, and frontend) on a single machine.

## Implementation Steps

### 1. Create WebUI Dockerfile (`apps/webui/Dockerfile`)
Create a multi-stage Docker build for the React Vite application.
- Use `node:22-alpine` to build the app (with `pnpm`).
- Copy the workspace context and dependencies.
- Build `@mobvibe/shared` and `webui`.
- Use `nginx:alpine` to serve the static files.

### 2. Create Nginx Configuration (`apps/webui/nginx.conf`)
Create a simple Nginx configuration to serve the SPA and fallback routes to `index.html` to support client-side routing.

### 3. Create Root `docker-compose.yml`
Create a composition with the following services:
- **db**: PostgreSQL 15 container with persistent volume.
- **gateway**: Built from `apps/gateway/Dockerfile`. Configured with `DATABASE_URL` pointing to the `db` service. Maps port `3005`.
- **webui**: Built from `apps/webui/Dockerfile`. Configured with `VITE_GATEWAY_URL` pointing to the gateway (usually `http://localhost:3005` for the browser). Maps port `80` to an available port, e.g., `5173` or `8080`.

### 4. Setup `.env` Configuration
Provide a `.env` file at the root to supply necessary environment variables such as `DATABASE_URL`, `BETTER_AUTH_SECRET`, and `VITE_GATEWAY_URL`.

## Verification & Testing
1. Run `docker compose up -d --build`.
2. Check logs for the gateway to ensure database migrations apply correctly (`docker compose logs gateway`).
3. Verify that the Gateway API is accessible at `http://localhost:3005`.
4. Verify that the WebUI is accessible at `http://localhost:8080` (or the configured port).
5. Attempt logging in/signing up to verify end-to-end functionality.
