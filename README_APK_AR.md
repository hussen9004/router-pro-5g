# دليل تحويل تطبيق "راوتر برو 5G" إلى ملف APK

هذا المجلد جاهز بالكامل لتحويل واجهة التطبيق (`www/index.html`) إلى تطبيق أندرويد `APK` أو `AAB` (للنشر على متجر Google Play) عبر **Capacitor**.

## الطريقة 1: البناء التلقائي عبر GitHub Actions (بدون تثبيت Android Studio)
1. أنشئ مستودعاً جديداً (Repository) على GitHub.
2. ارفع جميع الملفات داخل هذا المجلد إليه (بما فيها مجلد `.github/workflows/build-apk.yml`).
3. ادخل إلى تبويب **Actions** وشغّل **Build Android APK**.
4. بعد اكتمال البناء، حمّل ملف `app-debug.apk` مباشرةً من قسم **Artifacts**.

## الطريقة 2: البناء محلياً عبر Android Studio
تأكد من تثبيت **Node.js 20+** و **Android Studio**، ثم نفّذ الأوامر التالية داخل المجلد:
```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```
من داخل Android Studio:
- لتوليد ملف **APK للتجربة**: اختر `Build > Build Bundle(s) / APK(s) > Build APK(s)`.
- لتوليد ملف **AAB للنشر على Google Play**: اختر `Build > Generate Signed Bundle / APK`.

## ملاحظات مهمة قبل النشر على متجر Google Play
- **الاشتراكات والدفع**: تشترط سياسات Google Play استخدام **Google Play Billing** للمنتجات الرقمية والاشتراكات داخل التطبيق.
- **قاعدة البيانات والمصادقة**: النسخة الحالية تحفظ الحسابات محلياً في `localStorage`؛ لنسخة المتجر يُنصح بربطها بـ Firebase Auth أو Supabase.
- **الأذونات (Permissions)**: أضف صلاحية الموقع (`ACCESS_FINE_LOCATION`) في `AndroidManifest.xml` إذا أردت عمل تحديد موقع العميل على خريطة الأبراج داخل APK.
