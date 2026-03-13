# Implementation Plan: Fix Remote Access for Self-hosted Mobvibe

## Objective
Allow accessing the Mobvibe instance from a remote machine by making the Gateway URL configurable and improving the environment setup.

## Implementation Steps

### 1. Update `docker-compose.yml`
- Change `VITE_GATEWAY_URL` build argument to use an environment variable from the `.env` file, defaulting to an empty string to enable auto-detection based on the browser's hostname.
- Ensure `webui` service can be rebuilt easily with the correct URL if needed.

### 2. Update `.env` Template
- Add `VITE_GATEWAY_URL` to the root `.env` file.
- Add comments explaining how to configure `SITE_URL`, `GATEWAY_CORS_ORIGINS`, and `VITE_GATEWAY_URL` for remote access.
- Suggest setting `VITE_GATEWAY_URL` to the public IP/Domain if auto-detection on port 3005 is not desired.

### 3. Update Nginx Configuration (Optional but Recommended)
- Consider adding a reverse proxy for `/api` and `/socket.io` in the `webui` container to allow running everything on a single port.
- For now, we will focus on making the two-port setup work correctly with remote IPs.

## Verification
1. Update `.env` with the machine's local IP (e.g., `192.168.1.50`).
2. Run `docker compose build webui`.
3. Run `docker compose up -d`.
4. Access `http://<IP>:8080` from another machine and verify it connects to `http://<IP>:3005`.
