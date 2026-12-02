# NSK Bearings (Android)

تطبيق أندرويد بسيط (WebView) بيشغل داش بورد بيرنجات NSK (Deep Groove / Double-Row Angular Contact / Self-Aligning) من كتالوج NSK E1103b. بيشتغل بدون إنترنت.

## بناء الـ APK على GitHub
1. ارفع المشروع على repo جديد (الفرع `main`).
2. افتح تبويب **Actions** → **Build APK** → تأكد إنه اشتغل (أو Run workflow).
3. نزّل الـ APK من **Artifacts** (`nsk-bearings-apk`) في صفحة الـ run.
4. لإصدار على صفحة Releases: `git tag v1.0 && git push origin v1.0`، والـ APK هيتضاف تلقائياً.

الـ APK ده Debug (موقّع بمفتاح debug) ويتثبت على الموبايل مباشرة بعد السماح بالتثبيت من مصادر غير معروفة.

## تعديل الداش بورد
استبدل `app/src/main/assets/index.html` بالنسخة الجديدة وارفع التغيير.
