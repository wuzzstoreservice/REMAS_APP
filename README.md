# REMAS BAITURRAHMAN — Super-App Resmi Remaja Masjid Baiturrahman Pagutan

Aplikasi Android resmi **REMAS BAITURRAHMAN** (`id.baiturrahman.remas`) untuk absensi biometrik + GPS, transparansi kas & iuran, notulensi rapat & galeri kegiatan, pengumuman push, manajemen keanggotaan, serta modul ibadah harian lengkap.

## Download APK Terbaru (v1.7.0 — Stabilitas & Performa Turbo)
- **Universal APK (Semua HP Android — 55M):** [RemasBaiturrahman-v1.7.0.apk](https://github.com/wuzzstoreservice/REMAS_APP/releases/latest/download/RemasBaiturrahman-v1.7.0.apk)
  - SHA-256: `cfcd76d9e286973663644a50cf9c5bc72b126c5e0a5d4c7f82581cbcbcf3748a`
- **Versi Ringan ARM64 (Mayoritas HP Modern — 21M):** [RemasBaiturrahman-v1.7.0-arm64.apk](https://github.com/wuzzstoreservice/REMAS_APP/releases/latest/download/RemasBaiturrahman-v1.7.0-arm64.apk)
  - SHA-256: `6a3a02edf4f3740d2cb906386a72d863063be0177641b8bff7188a1a73ca376a`
- **Package ID:** `id.baiturrahman.remas`

## Fitur Lengkap (v1.0.0 – v1.7.0)
- **v1.7.0 (Fase 8 — Stabilitas, Offline-First & Performa Turbo):**
  - **Mode Offline-First:** Buka aplikasi tanpa sinyal tetap masuk Beranda (Al-Qur'an, Jadwal Shalat, Kompas Kiblat & cache data terakhir tetap bisa diakses; tidak tertendang ke Login).
  - **1-Request `/api/bootstrap`:** Menggabungkan 5 panggilan API awal menjadi 1 request paralel (loading ~3x lebih cepat & hemat 80% kuota server).
  - **HTTP Keep-Alive & Auto-Retry:** Koneksi persisten + retry otomatis saat cold-start/sinyal tidak stabil + pesan error bahasa Indonesia ramah.
  - **Hemat Baterai Ibadah:** Memoize hitungan astronomi `adhan` + widget countdown terisolasi otomatis berhenti saat aplikasi di background.
  - **Global Crash Shield, Safe Network Images, DB Indexes & R8 APK Shrinking.**
- **v1.6.0–v1.6.1 (Fase 7):** Jadwal Shalat & Kompas Kiblat otomatis lokasi GPS terkini + nama wilayah, Al-Qur'an 114 Surah offline, Navigasi 4-Tab, Modal Popup Keluar & Logout.
- **v1.5.0 (Fase 6):** Transparansi Kas & Iuran (+ Ekspor Excel Kas `.xlsx`), Notulensi & Galeri, Kelola Akun (Lupa Password/Ganti Email/WA via Approval Admin), Multi-Admin & Audit Log.
- **v1.4.0 (Fase 5):** Izin/Sakit digital, Statistik Keaktifan, Pengingat H-1 otomatis, Ekspor Excel `.xlsx`, Cek Update in-app.
- **v1.3.0 (Fase 4):** Notifikasi Ganda (FCM Push + In-App Banner & Badge).
- **v1.2.0 (Fase 3):** Absensi Hadir/Pulang 5-lapis (Biometrik/PIN, ECDSA AndroidKeyStore, Anti-Fake GPS, Geofencing).
- **v1.1.0 (Fase 2):** Pengikatan 1 Akun = 1 HP & Reset Perangkat via Admin.
- **v1.0.0 (Fase 1):** Pendaftaran Anggota & Persetujuan Admin.
