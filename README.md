# Asralak Updates

مستودع التحديثات التلقائية لتطبيق **Asralak** (أندرويد).

## رابط فحص التحديثات المدمج داخل التطبيق:
`https://raw.githubusercontent.com/Zain9iq/asralak-updates/main/update.json`

## طريقة إرسال تحديث جديد للفنيين:
1. ابنِ نسخة APK جديدة موقّعة بنفس مفتاح التوقيع (`asralak-release.jks`) مع زيادة `versionCode` (مثلاً من `1` إلى `2`) و `versionName` (مثلاً `1.1`).
2. ارفع ملف الـ APK في قسم **Releases** بوسم جديد مثل `v1.1`.
3. عدّل ملف `update.json`:
   - `versionCode`: رقم الإصدار الجديد (رقم صحيح أكبر من السابق).
   - `versionName`: اسم الإصدار (مثل `"1.1"`).
   - `apkUrl`: رابط التحميل المباشر لملف الـ APK من الـ Release.
   - `notes`: الملاحظات التي تظهر للفني داخل رسالة التحديث.
   - `force`: اجعلها `true` للتحديث الإجباري أو `false` للاختياري.