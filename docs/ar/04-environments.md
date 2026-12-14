# 04 — البيئات

الحزمة فيها بيئتين، والفرق بينهم حاجة واحدة بس: علامة `sandbox`.

| المتغير | Sandbox | Production |
|---|---|---|
| `baseUrl` | `https://whats360.live/api/v1` | `https://whats360.live/api/v1` |
| `apiKey` | *(فاضي)* | *(فاضي)* |
| `deviceId` | *(فاضي)* | *(فاضي)* |
| `campaignId` | *(فاضي)* | *(فاضي)* |
| `jid` | *(فاضي)* | *(فاضي)* |
| `sandbox` | `true` | *(مش موجود)* |

السكرين شوت: `assets/screenshots/04-env-sandbox.png` و`assets/screenshots/05-env-production.png`.

## طريقة الاستخدام

1. استورد `postman/whats360-sandbox.postman_environment.json` و
   `postman/whats360-production.postman_environment.json`.
2. اختار البيئة من القائمة فوق على اليمين.
3. املا `apiKey` و`deviceId` في **النسخة بتاعتك** من البيئة (Current value)، مش في مساحة العمل
   المشتركة.
4. وانت بتجرب استخدم `sandbox=true`: الـAPI بياخدها باراميتر في الطلب، فالنداءات مش بتمس جهاز حقيقي.
