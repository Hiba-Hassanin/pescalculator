# PES Calculator — تطبيق الهاتف

حاسبة هندسية بتصميم PES (كسور طبيعية، محول وحدات، أدوات إنشائية، اختصارات).
Powered by PES-Cost.

## أولًا: تطبيق أندرويد (APK) — بناء تلقائي على GitHub

1. أنشئ مستودعًا جديدًا (Repository) على GitHub.
2. ارفع **كل محتويات** هذا المجلد (بما فيها المجلد المخفي `.github`) إلى المستودع على الفرع `main`.
   - من الموبايل أو المتصفح: Add file → Upload files (اسحب الملفات والمجلدات).
   - تأكد أن الملف `.github/workflows/android.yml` ظهر في المستودع.
3. افتح تبويب **Actions** ← **Build Android APK** ← **Run workflow**
   (أو سيعمل تلقائيًا بعد كل رفع).
4. بعد نحو 5–8 دقائق افتح التشغيل المكتمل ونزّل **PES-Calculator-APK** من قسم Artifacts، ثم فك الضغط.
5. انقل `app-debug.apk` إلى الهاتف وثبّته (فعّل «التثبيت من مصادر غير معروفة» إن طُلب).

## ثانيًا: آيفون وأندرويد كتطبيق ويب (بدون APK)

1. في المستودع: **Settings → Pages → Source: GitHub Actions**.
2. شغّل **Deploy web app (GitHub Pages)** من تبويب Actions.
3. افتح الرابط الناتج على الهاتف:
   - آيفون (Safari): مشاركة ← **Add to Home Screen**.
   - أندرويد (Chrome): القائمة ← **Install app / Add to Home screen**.

يعمل التطبيق بدون إنترنت بعد أول فتح.

## بناء محلي (اختياري)

```bash
npm install
npx cap add android
npm run assets
npx cap sync android
npx cap open android   # Android Studio
```

## ملاحظات

- ملف الـ APK الناتج **debug** مناسب للتجربة والتوزيع المباشر. للنشر على Google Play يلزم توقيع إصدار release (مفتاح توقيع خاص بك).
- لتغيير الاسم أو الرقم التعريفي للحزمة عدّل `capacitor.config.json` (`appName`, `appId`).
- الشاشة الرئيسية للتطبيق هي `www/index.html` (ملف واحد مستقل يعمل بدون إنترنت).
- آيفون كتطبيق مثبّت من App Store يحتاج جهاز Mac وحساب Apple Developer؛ استخدم خيار PWA أعلاه كبديل.
