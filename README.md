# APEX NITRO 3D — حزمة كاملة جاهزة لبناء APK على GitHub

تم تضمين جميع ملفات التعريف والإعدادات المطلوبة لبناء ملف **APK** مباشرةً دون أي نقص:

- `package.json`: تعريف الحزم والاعتماديات (`@capacitor/core`, `@capacitor/android`, `@capacitor/cli`).
- `capacitor.config.json`: ملف تعريف تطبيق الأندرويد (`appId`, `appName`, `webDir`).
- `www/index.html` و `www/manifest.json`: ملفات اللعبة وبيانات تطبيق الويب التقدمي.
- `.github/workflows/build-apk.yml`: مسار البناء التلقائي لـ GitHub Actions.

## خطوات التشغيل

1. ارفع جميع الملفات الموجودة داخل هذا الأرشيف إلى مستودعك على **GitHub**.
2. افتح تبويب **Actions** ثم اختر **Build Apex Nitro 3D APK** (أو انتظر التشغيل التلقائي عند الرفع).
3. بعد اكتمال البناء، نزّل **`Apex-Nitro-3D-APK`** من قسم **Artifacts** في أسفل الصفحة.
