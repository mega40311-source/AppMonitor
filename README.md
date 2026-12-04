# App Monitor
1. Buka folder ini di Android Studio (Koala / terbaru), tunggu Gradle sync.
2. Run ke HP (USB debugging aktif) atau Build > Build APK(s).
3. Di app: tap "Buka pengaturan" -> aktifkan Usage Access untuk App Monitor.
4. Mode lengkap (sekali saja, dari PC):
   adb shell pm grant com.example.appmonitor android.permission.DUMP
   lalu buka ulang app.

## Build APK tanpa Android Studio
Upload folder ini ke repo GitHub baru -> tab Actions -> "Build APK" -> setelah selesai,
download artifact "AppMonitor-apk" (app-debug.apk) lalu install di HP.
