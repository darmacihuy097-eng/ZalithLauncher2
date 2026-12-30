# Catatan modifikasi

Vloex Launcher adalah modifikasi dari Zalith Launcher 2 (https://github.com/ZalithLauncher/ZalithLauncher2). Proyek asli dirilis di bawah GNU General Public License v3.0, dan lisensi itu juga berlaku untuk modifikasi ini. Lihat file LICENSE.

Perubahan pada 31 Desember 2026:
- Nama tampilan aplikasi diubah menjadi Vloex Launcher (ZalithLauncher/gradle.properties, launcher_app_name).
- applicationId diubah menjadi com.vloex.launcher supaya bisa terpasang berdampingan dengan versi resmi (ZalithLauncher/build.gradle.kts).
- ID debug pada JvmExclusiveProcessTest disesuaikan dengan applicationId baru.

Catatan build:
- Tanpa LEGAL_DOCS_TOKEN, build tetap berjalan, tetapi dokumen legal milik proyek asli tidak ikut di-bundle.
- Nama "Zalith Launcher" di layar About dan teks sponsor sengaja tidak diubah, karena itu bagian dari atribusi proyek asli.

Proyek ini bukan produk resmi ZalithLauncher dan tidak berafiliasi dengan Mojang Studios atau Microsoft. Minecraft adalah merek dagang Mojang Studios dan Microsoft.
