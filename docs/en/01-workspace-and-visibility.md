# 01 — Workspace and visibility

The package lives in one **public** Postman workspace: `Whats360 WhatsApp API`.

- Workspace: https://www.postman.com/whats360team-7003697/whats360-whatsapp-api/overview
- Workspace type: **Public** — anyone with the link can read the collections and the docs.
- The workspace README is pinned as the workspace overview, so the first thing a visitor sees is the
  Arabic + English description, the base URL and the authentication note.
- The left sidebar holds two collections and two environments:

| Item | What it is |
|---|---|
| `Whats360 WhatsApp API — API Reference` | One request per documented endpoint (22 requests). |
| `Whats360 WhatsApp API — Overview (ابدأ من هنا)` | The "first 200 OK" path, auth, one full scenario, common errors. |
| `Whats360 — Sandbox` | Environment with `sandbox=true`. |
| `Whats360 — Production` | Same variables, no `sandbox`. |

Screenshots: `assets/screenshots/06-workspace-overview.png` (public page),
`assets/screenshots/07-workspace-settings.png` (workspace type + README selection).

## Why public

The API is a public product surface: developers need to read the reference before they have an
account. Nothing private is in the workspace — no keys, no tokens, no phone numbers, no customer
data. Every credential is an empty variable that the reader fills in their own Postman.
