# 02 — Collection authorization

Both collections carry the same collection-level authorization, so a single edit covers every
request inside them.

| Field | Value |
|---|---|
| Auth type | `API Key` |
| Key | `token` |
| Value | `{{apiKey}}` |
| Add to | `Query Params` |

Screenshot: `assets/screenshots/02-collection-auth.png`.

## Why `token` and why query params

The Whats360 API authenticates with a **query-string parameter named `token`** (`?token=...`), not
an `Authorization` header. The Postman `API Key` auth type is used only as a carrier: it puts
`token=<value>` on the query string exactly the way the API expects.

If you would rather be explicit, you can drop the auth helper and add `token` as a normal query
parameter on each request — the result on the wire is the same.

## What is not stored

`{{apiKey}}` is never given a saved value in the workspace. The reader supplies their own token in
their environment (or in the collection variable) and Postman substitutes it at send time.
