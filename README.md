# REMAS BAITURRAHMAN — Super-App Resmi Remaja Masjid Baiturrahman Pagutan

Aplikasi Android resmi **REMAS BAITURRAHMAN** (`id.baiturrahman.remas`) untuk absensi biometrik + GPS, transparansi kas & iuran, notulensi rapat & galeri kegiatan, pengumuman push, manajemen keanggotaan, serta modul ibadah harian lengkap.

> **Penting (Migrasi Sertifikat Resmi v1.8.0):** Mulai `v1.8.0`, APK ditandatangani dengan **Sertifikat Release Resmi REMAS BAITURRAHMAN**. Jika sebelumnya memasang versi `<= v1.7.0`, silakan **uninstall versi lama 1x** lalu pasang `v1.8.0` (semua update selanjutnya tinggal timpa langsung).

## Download APK Terbaru (v1.8.0 — Security Hardening & Sertifikat Resmi)
- **Versi Ringan ARM64 (Mayoritas HP Modern — 20M):** [RemasBaiturrahman-v1.8.0-arm64.apk](https://github.com/wuzzstoreservice/REMAS_APP/releases/latest/download/RemasBaiturrahman-v1.8.0-arm64.apk)
  - SHA-256: `f27200599ad22b353a98b19f840070ecc726d60bfdad7480f64226bb2fafa60c`
- **Universal APK (Semua HP Android — 52M):** [RemasBaiturrahman-v1.8.0.apk](https://github.com/wuzzstoreservice/REMAS_APP/releases/latest/download/RemasBaiturrahman-v1.8.0.apk)
  - SHA-256: `fb5cc12b84a890ce162bc2f309c36cad531bde84d2562b0068fe3dfc4bff4aee`
- **Package ID:** `id.baiturrahman.remas`

## Fitur Lengkap (v1.0.0 – v1.8.0)
- **v1.8.0 (Fase 9 — Security Hardening, Rate Limit & Fallback PIN 6 Digit):**
  - **Sertifikat Release Resmi REMAS BAITURRAHMAN** (RSA-4096) + Obfuscation Dart + R8 Shrinking.
  - **Enkripsi Token JWT (`AndroidKeyStore` AES-256-GCM)**, `allowBackup="false"`, `usesCleartextTraffic="false"`, & Anti-MITM `network_security_config`.
  - **Fallback PIN Aplikasi 6 Digit (Prioritas 4 Lapis):** Sidik Jari → Vermuk → PIN HP → PIN Aplikasi REMAS 6 Digit (khusus HP tanpa kunci layar OS, tetap dikunci ECDSA + GPS).
  - **DB-Backed Rate Limiter**, Security Headers (`HSTS`, `X-Frame-Options`, `nosniff`), Validasi *Magic-Bytes* Gambar, Anti-Enumeration & RBAC ketat.
- **v1.7.0 (Fase 8):** Mode Offline-First, 1-Request `/api/bootstrap`, HTTP Keep-Alive & Auto-Retry, Hemat Baterai Ibadah, Crash Shield, DB Indexes.
- **v1.6.0–v1.6.1 (Fase 7):** Jadwal Shalat & Kompas Kiblat otomatis lokasi GPS terkini + nama wilayah, Al-Qur'an 114 Surah offline, Navigasi 4-Tab, Modal Popup Keluar & Logout.
- **v1.5.0 (Fase 6):** Transparansi Kas & Iuran (+ Ekspor Excel Kas `.xlsx`), Notulensi & Galeri, Kelola Akun, Multi-Admin & Audit Log.
- **v1.4.0 (Fase 5):** Izin/Sakit digital, Statistik Keaktifan, Pengingat H-1 otomatis, Ekspor Excel `.xlsx`, Cek Update in-app.
- **v1.0.0–v1.3.0 (Fase 1–4):** Pendaftaran Approval Admin, 1 Akun = 1 HP ECDSA, Absensi 5-Lapis, & Notifikasi Ganda (FCM + In-App).
