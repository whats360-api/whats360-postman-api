# 01 — مساحة العمل والظهور

الحزمة كلها جوه مساحة عمل واحدة على Postman، ومساحة العمل **عامة**: `Whats360 WhatsApp API`.

- مساحة العمل: https://www.postman.com/whats360team-7003697/whats360-whatsapp-api/overview
- النوع: **Public** — أي حد معاه اللينك يقدر يقرأ المجموعات والتوثيق.
- README مساحة العمل مثبت كـoverview، فأول حاجة الزائر يشوفها هي الشرح بالعربي والإنجليزي،
  والـBase URL، وملاحظة المصادقة.
- القائمة الجانبية فيها مجموعتين وبيئتين:

| العنصر | إيه هو |
|---|---|
| `Whats360 WhatsApp API — API Reference` | طلب لكل endpoint موثق (22 طلب). |
| `Whats360 WhatsApp API — Overview (ابدأ من هنا)` | أول 200 OK، والمصادقة، وسيناريو كامل، والأخطاء الشائعة. |
| `Whats360 — Sandbox` | بيئة فيها `sandbox=true`. |
| `Whats360 — Production` | نفس المتغيرات من غير `sandbox`. |

السكرين شوت: `assets/screenshots/06-workspace-overview.png` للصفحة العامة،
و`assets/screenshots/07-workspace-settings.png` لنوع مساحة العمل واختيار README.

## ليه عامة

الـAPI منتج عام: المطوّر لازم يقرأ المرجع قبل ما يبقى عنده حساب. ومفيش أي حاجة خاصة جوه مساحة
العمل — مفيش مفاتيح ولا توكنات ولا أرقام تليفونات ولا بيانات عملاء. كل credential عبارة عن متغير
فاضي المستخدم بيملاه في Postman عنده.
