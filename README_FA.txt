پروژه اندروید کارن - آماده ساخت APK

این پوشه یک پروژه Android Studio است که نسخه فعلی وب‌اپ کارن را در یک WebView آفلاین اجرا می‌کند.

ساخت APK با Android Studio:
1) Android Studio را نصب کنید.
2) این پوشه را با گزینه Open باز کنید.
3) صبر کنید Gradle Sync کامل شود و Android SDK 35 نصب شود.
4) از منوی Build گزینه Build Bundle(s) / APK(s) و سپس Build APK(s) را بزنید.
5) فایل خروجی در مسیر app/build/outputs/apk/debug/app-debug.apk ساخته می‌شود.

ساخت بدون نصب Android Studio از GitHub:
1) محتویات این پوشه را در یک repository جدید GitHub آپلود کنید.
2) وارد تب Actions شوید.
3) workflow با نام Build Karen APK را اجرا کنید.
4) پس از پایان موفق، از بخش Artifacts فایل Karen-debug-apk را دانلود کنید.

نکته: APK خروجی debug است و برای نصب آزمایشی مناسب است. برای انتشار عمومی باید نسخه release امضاشده ساخته شود.
داده‌های برنامه فعلاً در حافظه محلی WebView همان گوشی ذخیره می‌شوند. قبل از استفاده واقعی، پشتیبان‌گیری را آزمایش کنید.
