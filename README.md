# ميزان — مصاريفي (Masrofy)

تطبيق ويب عربي (RTL) قابل للتثبيت (PWA) لمتابعة المصاريف الشخصية، من أحمد عزت أحمد. يُنشر من هذا المستودع على GitHub Pages، ويعمل من ملفات ثابتة بدون خادم وبدون خطوة بناء.

An Arabic (RTL), installable PWA for tracking personal expenses by Ahmed Ezzat Ahmed. Published from this repository via GitHub Pages as static files — no server and no build step.

## التشغيل / Run it

افتح رابط GitHub Pages الخاص بالمستودع في المتصفح، ويمكن تثبيته على الشاشة الرئيسية من متصفح الموبايل (Add to Home Screen). محليًا يكفي تقديم مجلد الجذر بأي خادم ملفات ثابت بسيط.

Open the repository's GitHub Pages link in a browser; it can be installed to the home screen from a mobile browser. Locally, serving the root folder with any simple static file server is enough.

## بنية المستودع / Repository layout

- `index.html` — التطبيق نفسه (نقطة الدخول في الجذر).
- `manifest.webmanifest` + `sw.js` — ملفا الـPWA (التثبيت والتحديثات).
- `icon-192.png`، `icon-512.png`، `icon-maskable-512.png`، `apple-touch-icon.png` — الأيقونات.
- ملفات الخطوط `*.woff2` موجودة حاليًا في الجذر مباشرة.
- مجلد `masrofy-pwa/` يحتوي نسخة ثانية مختلفة من التطبيق (ملف `index.html` آخر وخطوط Cairo داخل `fonts/`)؛ النسخة المعتمدة للنشر هي الجذر، والمجلد الفرعي مرشح للأرشفة أو الحذف بعد التأكد أن إعدادات GitHub Pages تشير للجذر حتى لا يحدث التباس بين النسختين.
- `README-ar.txt` نسخة مطابقة لهذا الملف قديمًا؛ هذا الـREADME هو المرجع.

## الخصوصية والبيانات / Privacy & data

التطبيق مصمم ليعمل على جهاز المستخدم، وبيانات المصاريف تُحفظ محليًا على الجهاز (نفس مفتاح التخزين عبر التحديثات، فلا تضيع البيانات عند تحديث التطبيق). قبل أي نشر واسع يُنصح بإضافة سياسة خصوصية قصيرة توضح ذلك صراحة، وبأخذ نسخة احتياطية JSON من داخل التطبيق (الحسابات ← تصدير) قبل حذف اختصار التطبيق من آيفون، لأن حذف الاختصار هناك يمسح بياناته.

The app is designed to run on the user's device, with expense data kept locally (the same storage key across updates, so updates do not wipe data). Before any wide release, adding a short explicit privacy policy is recommended, as is exporting a JSON backup from inside the app before deleting the iPhone home-screen shortcut, since deleting it there also deletes its data.

## روابط / Links

- البورتفوليو / Portfolio: https://ahmedezzat72.github.io/
