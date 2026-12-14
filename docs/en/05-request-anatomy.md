# 05 — Anatomy of a request

Screenshot: `assets/screenshots/08-request-send-text.png` (the send-text request open in the
collection).

Every request in the reference collection has the same shape:

1. **URL** — `{{baseUrl}}/send-text?instance_id={{deviceId}}&jid={{jid}}&msg=...`. Variables are
   visible in the URL, so you can see what will be substituted before you send.
2. **Params** — the query parameters listed one by one, with a description for each.
3. **Authorization** — inherited from the collection (`token` -> `{{apiKey}}` on the query string).
4. **Headers** — nothing required beyond Postman's defaults.
5. **Body** — used only by the campaign `POST` endpoints (JSON).
6. **Docs tab** — an Arabic description of what the request does, its parameters, and two saved
   response examples: one success, one failure.
7. **Saved examples** — under the request in the sidebar; clicking one shows the real envelope:
   `{"success": true, "message": "...", "response": {...}}`.

## Conventions used in the collection

- Message-sending endpoints are `GET` with query parameters — that is how the API is built, not a
  documentation shortcut.
- Device and campaign endpoints that change state say so in their description, and the destructive
  ones (`/instances/delete`, `/campaigns/delete`) say so in the request name.
- Example values in URLs (`example.com/image.jpg`, `example-device-01`) are placeholders. Nothing in
  them is a real address, number or key.
