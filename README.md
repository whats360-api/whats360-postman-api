# Whats360 WhatsApp API — Postman package

The publishing package for the Whats360 WhatsApp API on the Postman API Network: two collections,
two environments, the documentation pages, the live screenshots and the deployment log.

Live workspace: https://www.postman.com/whats360team-7003697/whats360-whatsapp-api/overview

- Base URL: `https://whats360.live/api/v1`
- Auth: query parameter `token` (carried in Postman by the collection `API Key` auth, key `token`,
  value `{{apiKey}}`, add to `Query Params`)
- No key, token, device id or phone number appears in this repository. Every credential is an empty
  variable.

## What is in here

| Path | What it is |
|---|---|
| `MANIFEST.json` | Machine-readable manifest: version, links, files, counts, checks. |
| `postman/whats360-api-reference.postman_collection.json` | 22 requests, one per documented endpoint, with an Arabic description and saved response examples. |
| `postman/whats360-overview.postman_collection.json` | The start-here collection: first 200 OK, authentication, one full scenario, common errors. |
| `postman/whats360-sandbox.postman_environment.json` | Environment with `sandbox=true`. |
| `postman/whats360-production.postman_environment.json` | Same variables, no `sandbox`. |
| `docs/en/01..07-*.md` | Screen-by-screen explanation in English. |
| `docs/ar/01..07-*.md` | The same pages in Arabic. |
| `docs/whats360-postman-package.pdf` | The full package explained, one screenshot per setting, Arabic captions. |
| `assets/screenshots/01..10-*.png` | The live screenshots the PDF and the docs refer to. |
| `DEPLOY-LOG.md` | Deployment block: date, platform, account, version, links. |
| `SECRETS-INDEX.md` | Where each secret lives (path only, never a value). |

## The documentation pages

| # | Page | Covers |
|---|---|---|
| 01 | Workspace and visibility | Public workspace, pinned README, what sits in the sidebar. |
| 02 | Collection authorization | `API Key` / `token` / `{{apiKey}}` / `Query Params`, and why. |
| 03 | Collection variables | `baseUrl`, `apiKey`, `deviceId`, `campaignId`, `jid`. |
| 04 | Environments | Sandbox vs Production, the `sandbox` flag, where to fill your own values. |
| 05 | Anatomy of a request | URL, params, auth, headers, body, docs tab, saved examples. |
| 06 | Running your first request | The first 200 OK, then status, then send-text. |
| 07 | Errors and response shape | The `success`/`message`/`response` envelope, 200/400/401/404. |

## What the API coverage is

**Messages (5):** `send-text`, `send-image`, `send-video`, `send-audio`, `send-doc`.

**Devices (8):** `instances`, `instances/create`, `instances/connect`, `instances/disconnect`,
`instances/status`, `instances/qr`, `instances/qr-page`, `instances/delete` (destructive).

**Campaigns (9):** `campaigns`, `campaigns/create`, `campaigns/recipients`, `campaigns/start`,
`campaigns/pause`, `campaigns/resume`, `campaigns/stop`, `campaigns/status`, `campaigns/delete`.

## What is not covered

Endpoints that are not confirmed in the official sources are deliberately left out rather than
guessed. They are listed under "Needs confirmation" in the package README that ships with the
workspace, together with the sources used. If the API docs add them, they can be added to
`postman/whats360-api-reference.postman_collection.json` in one place.

Also not covered: response codes beyond 200/400/401/404, rate limits, and per-endpoint validation
messages, because the source documentation does not define them.

## Sources this package was built from

- `https://github.com/whats360-api/whats360-api-docs` — `api-reference.md`, `campaigns.md`,
  `errors.md`, `known-gaps.md`, `openapi.yaml`
- `https://github.com/whats360-api/whats360-postman-collection`
- `https://github.com/whats360-api/whats360-plugins-info`
- `https://github.com/whats360-api/whats360-wordpress-plugin` — `class-w360n-api.php`, `docs/api-integration.md`
- `https://whats360.live/developers` and `https://affiegy.com/whats360-plugins/developer-docs/api/`

---

# بالعربي

حزمة نشر Whats360 WhatsApp API على Postman API Network: مجموعتين، وبيئتين، وصفحات التوثيق،
والسكرين شوت من الصفحة الحية، وسجل النشر.

مساحة العمل الحية: https://www.postman.com/whats360team-7003697/whats360-whatsapp-api/overview

- الـBase URL: `https://whats360.live/api/v1`
- المصادقة: باراميتر في الـquery اسمه `token` (وPostman بيوصّله عن طريق `API Key` على مستوى
  المجموعة، الـKey = `token`، الـValue = `{{apiKey}}`، Add to = `Query Params`)
- مفيش أي مفتاح ولا توكن ولا معرّف جهاز ولا رقم تليفون في المستودع ده. كل credential متغير فاضي.

## إيه اللي جوه

| المسار | إيه هو |
|---|---|
| `MANIFEST.json` | مانيفست مقروء للماكينة: الإصدار واللينكات والملفات والأعداد والفحوصات. |
| `postman/` | المجموعتين والبيئتين كـJSON جاهزين للاستيراد. |
| `docs/en/` و`docs/ar/` | شرح صفحة بصفحة، إنجليزي وعربي. |
| `docs/whats360-postman-package.pdf` | شرح الحزمة كامل، سكرين شوت لكل إعداد، بتعليقات عربية. |
| `assets/screenshots/` | نفس السكرين شوت اللي الـPDF والتوثيق بيشاوروا عليها. |
| `DEPLOY-LOG.md` | بلوك النشر: التاريخ والمنصة والحساب والإصدار واللينكات. |
| `SECRETS-INDEX.md` | مكان كل سر (المسار بس، مش القيمة). |

## التغطية

**الرسائل (5):** `send-text`، `send-image`، `send-video`، `send-audio`، `send-doc`.

**الأجهزة (8):** `instances`، `instances/create`، `instances/connect`، `instances/disconnect`،
`instances/status`، `instances/qr`، `instances/qr-page`، `instances/delete` (مدمّر).

**الحملات (9):** `campaigns`، `campaigns/create`، `campaigns/recipients`، `campaigns/start`،
`campaigns/pause`، `campaigns/resume`، `campaigns/stop`، `campaigns/status`، `campaigns/delete`.

## اللي مش مغطى

أي endpoint مش متأكد منه في المصادر الرسمية اتساب برّه عن قصد بدل ما نخمّنه. وهو مدرج تحت
«محتاج تأكيد» في README الحزمة اللي جوه مساحة العمل، ومعاه المصادر المستخدمة.

وكمان مش مغطى: أكواد الرد غير 200/400/401/404، والـrate limits، ورسائل التحقق الخاصة بكل
endpoint، لأن التوثيق المصدر مش معرّفها.
