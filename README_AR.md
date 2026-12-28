# DeveloperBrowserPro

متصفح مطورين احترافي متكامل لنظام أندرويد (Kotlin + WebView + DevTools + Python Console via Chaquopy).

## المميزات الرئيسية في هذه النسخة الكاملة
- **متصفح ويب سريع** مع شريط عنوان ذكي (يدعم البحث المباشر أو فتح الروابط)، وأزرار التنقل (رجوع، للأمام، تحديث، الرئيسية).
- **أدوات المطورين (DevTools) مدمجة**:
  - **Console**: التقاط رسائل `console.log` و `console.warn` و `console.error` وأخطاء JavaScript مع إمكانية تنفيذ كود JS مباشرة داخل الصفحة.
  - **Inspector (Source / DOM)**: استخراج وعرض كود HTML/DOM للصفحة الحالية.
  - **Python Runner**: تشغيل أكواد Python محلياً داخل التطبيق عبر `console_runner.py` (مبني باستخدام Chaquopy).
- **واجهة فاتحة نظيفة وعصرية** بتصميم Material Design لسهولة القراءة والعمل لفترات طويلة.

## طريقة التشغيل والبناء
1. افتح المشروع في **Android Studio**.
2. تأكد من توفر **Python 3.8+** على جهازك (مطلوب لبناء Chaquopy).
3. قم بعمل **Sync Project with Gradle Files**.
4. اضغط **Run** أو قم ببناء APK من: `Build -> Build Bundle(s) / APK(s) -> Build APK(s)`.
