RUANGSALDO - PAKET SUMBER APLIKASI ANDROID

Isi:
- app/src/main/assets/index.html : aplikasi web RuangSaldo
- MainActivity.java              : pembungkus Android WebView
- konfigurasi Gradle             : proyek Android Studio

CARA MEMBUAT APK:
1. Ekstrak ZIP ini.
2. Buka Android Studio, pilih Open, lalu pilih folder RuangSaldo-Android.
3. Tunggu Gradle Sync selesai. Pastikan Android SDK 35 dan Android Gradle Plugin dapat diunduh.
4. Pilih Build > Build Bundle(s) / APK(s) > Build APK(s).
5. APK debug biasanya ada di app/build/outputs/apk/debug/app-debug.apk.

Catatan:
- ZIP ini adalah proyek sumber untuk dibuild menjadi APK, bukan APK yang sudah jadi.
- Gunakan Android Studio versi yang mendukung Android Gradle Plugin 8.7.3.
- Data aplikasi tersimpan lokal pada WebView perangkat tersebut.
