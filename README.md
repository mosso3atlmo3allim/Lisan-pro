# لِسان Pro (Lisan Pro v3)

حزمة جاهزة متكاملة لتعلم اللغات عبر المحادثة الذكية مع وضع صوتي وروبوت غير بشري يصحح الأخطاء نطقاً، ودعم PWA وCapacitor وبناء APK تلقائياً عبر GitHub Actions.

## المحتويات
- `www/index.html` + `www/manifest.json` + `www/sw.js`: التطبيق الكامل مع دعم التخزين المؤقت وتصدير المفردات.
- `package.json` & `capacitor.config.json`: إعداد تغليف أندرويد (`com.lisan.pro`).
- `.github/workflows/build-apk.yml`: فحص الملفات، تثبيت التبعيات، حقن صلاحيات الصوت والإنترنت، وبناء `app-debug.apk`.
- `.gitignore`: استبعاد ملفات البناء المؤقتة والمفاتيح.

## خطوات التشغيل
1. ارفع محتويات الأرشيف إلى فرع `main` في GitHub.
2. افتح **Actions** وانتظر انتهاء `Build Lisan Pro APK`.
3. حمّل `lisan-pro-debug-apk` من **Artifacts**.
