# Implementation Plan: Support Custom Gateway and Headers in Mobvibe CLI

## Objective
Enable the Mobvibe CLI and daemon to connect to a self-hosted gateway and support custom HTTP headers (e.g., Cloudflare Access headers).

## Implementation Steps

### 1. Update `apps/mobvibe-cli/src/config.ts`
- Add `extraHeaders: Record<string, string>` to `CliConfig`.
- In `getCliConfig`, parse `MOBVIBE_EXTRA_HEADERS` environment variable (expecting a JSON string).

### 2. Update `apps/mobvibe-cli/src/auth/login.ts`
- Use the `extraHeaders` from the config in all `fetch` calls.

### 3. Update `apps/mobvibe-cli/src/daemon/socket-client.ts`
- Pass `extraHeaders` to the `io()` call (Socket.io client options).

### 4. Update `apps/mobvibe-cli/src/registry/registry-client.ts`
- Pass `extraHeaders` to the `fetch` call when fetching from the registry (if it's on the gateway).

## Verification
1. Set `MOBVIBE_GATEWAY_URL` and `MOBVIBE_EXTRA_HEADERS` in the shell.
2. Run `npx @mobvibe/cli login` and verify it hits the correct gateway with the correct headers.
3. Start the daemon and verify it connects successfully.
