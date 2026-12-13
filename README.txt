نوا - پروژه ساخت APK (کپسیتر)

روش بدون کامپیوتر (پیشنهاد):
1. در github.com یک ریپو جدید بساز
2. محتویات همین پوشه nava-android را آپلود کن (www + package.json + capacitor.config.json + .github)
3. تب Actions -> Build Nava APK -> Run workflow
4. بعد از 3-5 دقیقه، فایل app-debug.apk را از بخش Artifacts دانلود کن
5. روی گوشی نصب کن. برای کافه‌بازار نسخه release لازم است (در Android Studio: Build > Generate Signed Bundle).

روش با کامپیوتر:
npm install
npx cap add android
npx cap sync android
npx cap open android  (باز شدن در Android Studio -> Run)

امضای انتشار:
برای انتشار عمومی باید keystore بسازی (در Android Studio: Build > Generate Signed App Bundle).
فایل debug برای تست شخصی کافی است.
