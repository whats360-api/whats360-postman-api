# 04 — Environments

Two environments ship with the package. They differ in one thing only: the `sandbox` flag.

| Variable | Sandbox | Production |
|---|---|---|
| `baseUrl` | `https://whats360.live/api/v1` | `https://whats360.live/api/v1` |
| `apiKey` | *(empty)* | *(empty)* |
| `deviceId` | *(empty)* | *(empty)* |
| `campaignId` | *(empty)* | *(empty)* |
| `jid` | *(empty)* | *(empty)* |
| `sandbox` | `true` | *(absent)* |

Screenshots: `assets/screenshots/04-env-sandbox.png`, `assets/screenshots/05-env-production.png`.

## How to use them

1. Import `postman/whats360-sandbox.postman_environment.json` and
   `postman/whats360-production.postman_environment.json`.
2. Pick the environment in the top-right selector.
3. Fill `apiKey` and `deviceId` in **your own copy** of the environment (Current value), not in the
   shared workspace.
4. Send requests with `sandbox=true` while testing: the API takes it as a request parameter, so the
   calls do not touch a live device.
