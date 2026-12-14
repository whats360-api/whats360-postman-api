# Secrets index

Where each secret lives. **Paths only — no values are written anywhere in this repository.**

| Secret | Where it lives | Notes |
|---|---|---|
| Postman account password (`info@whats360.live`) | Vault entry `Postman — Whats360` | Sites: postman.com, getpostman.com. Never in this repo. |
| Whats360 webmail password (`info@whats360.live`) | Vault entry `Whats360 webmail (info@whats360.live)` | Used only to read the Postman sign-in and GitHub verification mail. |
| Whats360 API token (the `token` query parameter) | Not stored anywhere by this package | The reader supplies it as `{{apiKey}}` in their own Postman environment. |
| GitHub account access for `whats360-api` | Vault entries `GitHub (Whats360)` / `GitHub whats360-api` | The temporary token used to upload this repository was revoked after the upload. |
| Device ids, campaign ids, recipient JIDs | Not stored | `deviceId`, `campaignId` and `jid` are empty variables. |

## Rules kept in this package

- No key, token, password or session cookie appears in any file, commit or screenshot.
- No real phone number appears anywhere, including the business number.
- Screenshots were taken from the live public pages and show only empty variables.
