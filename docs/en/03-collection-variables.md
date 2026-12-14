# 03 — Collection variables

Screenshot: `assets/screenshots/03-collection-variables.png`.

| Variable | Initial value | Meaning |
|---|---|---|
| `baseUrl` | `https://whats360.live/api/v1` | API root. Every request URL starts with it. |
| `apiKey` | *(empty)* | The `token` value. Filled by the reader. |
| `deviceId` | *(empty)* | The device / instance id used by most endpoints. |
| `campaignId` | *(empty)* | Campaign id, used by the campaign endpoints. |
| `jid` | *(empty)* | Recipient address in WhatsApp JID form. |

Rules followed in this package:

1. `baseUrl` is the only variable with a value, because it is public product information.
2. `apiKey`, `deviceId`, `campaignId` and `jid` are empty on purpose. No real key, no real device id
   and **no phone number** appears anywhere in the workspace, the repo or the PDF.
3. Environments override the same names, so the same request works against sandbox or production
   without editing it.
