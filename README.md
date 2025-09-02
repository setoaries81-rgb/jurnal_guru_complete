# Jurnal Guru — Complete (Upload-ready)

Isi package ini siap di-upload ke GitHub dan dibuild di Codemagic untuk menghasilkan:
- APK Android (app-release.apk)
- Web build (folder build/web)

## Langkah singkat
1. Ekstrak `jurnal_guru_complete.zip` → folder `jurnal_guru_complete`.
2. **(Opsional, lokal)**: jika punya Flutter di komputer, jalankan:
   ```bash
   cd jurnal_guru_complete
   flutter pub get
   flutter run       # atau flutter run -d chrome untuk web
   ```
3. Upload **seluruh isi folder** (`jurnal_guru_complete/*`) ke repository GitHub baru (nama repo: jurnal_guru).
4. Di Codemagic: hubungkan GitHub → pilih repo `jurnal_guru` → jalankan workflow `build-android-web`.
   - Workflow akan menjalankan `flutter create .` (men-generate platform folders bila belum ada)
   - Build APK release dan build web
5. Setelah build sukses, ambil artifacts di tab **Artifacts**: `app-release.apk` dan `build/web`.

## Catatan
- Data aplikasi saat ini tersimpan di memory (DataService). Untuk produksi, sambungkan ke database (Firebase/Supabase).
- Export CSV harian/bulanan: tersedia di menu Admin -> Export CSV.
