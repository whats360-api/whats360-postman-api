# 06 — Running your first request

This is the same path the overview collection walks you through.

1. Open the workspace and fork it (or import the JSON files from `postman/`).
2. Select the `Whats360 — Sandbox` environment.
3. Set `apiKey` to your API token and `deviceId` to one of your devices.
4. Send **`GET {{baseUrl}}/instances`** — this is the first 200 OK. It lists your devices and proves
   the token works.
5. Send **`GET {{baseUrl}}/instances/status?instance_id={{deviceId}}`** to check the device is
   connected.
6. Send **`GET {{baseUrl}}/send-text?instance_id={{deviceId}}&jid={{jid}}&msg=Hello`** to deliver
   your first message.
7. Read the response envelope and compare it with the saved example under the request.

## If step 4 fails

| Response | Meaning | Fix |
|---|---|---|
| `401` | No token, or a token the API does not recognise | Set `apiKey` in the environment. |
| `400` | A required parameter is missing or empty | Check `instance_id`, `jid`, `msg`. |
| `404` | The device id does not exist | Call `/instances` and copy a real id. |

More detail: `docs/en/07-errors-and-responses.md`.
