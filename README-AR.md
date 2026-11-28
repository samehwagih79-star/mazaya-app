# تطبيق مزايا – آيفون

التطبيق غلاف رسمي لـ https://mazayatech.com.sa/app/ (نفس التطبيق المنشور على المتجر)،
مع شاشة افتتاح، أيقونة مزايا، إشعارات Push، وشاشة عند انقطاع الإنترنت.

## خطوات صاحب الحساب (مرة وحدة)
1. App Store Connect: إنشاء تطبيق جديد باسم «مزايا» ومعرّف الحزمة sa.com.mazayatech.app
2. App Store Connect: Users and Access ← Integrations ← إنشاء مفتاح API (App Manager)
3. Codemagic: تسجيل دخول بحساب GitHub، ثم Teams/Personal ← Integrations ← App Store Connect
   وإضافة المفتاح باسم: mazaya_asc
4. ربط هذا المستودع في Codemagic وتشغيل workflow: ios-release
النتيجة: نسخة تجريبية على TestFlight، ثم الإرسال للمراجعة من App Store Connect.
