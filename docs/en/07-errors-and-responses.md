# 07 — Errors and response shape

## Envelope

Every documented endpoint answers with the same JSON envelope:

```json
{ "success": true, "message": "OK", "response": { } }
```

`success` is the field to branch on. `message` carries a human-readable line, and `response` holds
the payload (an object, an array, or `null`).

## Codes covered in the collection

| Code | When | Where to see it |
|---|---|---|
| `200` | The call worked | Saved example on every request |
| `400` | A required parameter is missing or empty | `Common errors` folder in the overview collection |
| `401` | Missing token, or a token the API rejects | `Common errors` folder, and the auth folder |
| `404` | The device / resource id does not exist | `Common errors` folder |

Each of these has a saved response example, so you can see the exact body without making a failing
call.

## Not covered

Anything beyond the codes above (rate limiting, server-side failures, per-endpoint validation
messages) is not documented in the sources this package was built from, so it is **not** invented
here. See `README.md` -> "Needs confirmation".
