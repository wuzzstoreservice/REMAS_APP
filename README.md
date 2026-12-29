# REMAS BAITURRAHMAN v2.1.0 — Super-App Resmi Remaja Masjid Baiturrahman Pagutan

Aplikasi Android resmi **REMAS BAITURRAHMAN** (`id.baiturrahman.remas`) — Production Ready, ditandatangani dengan **Sertifikat Release Resmi REMAS BAITURRAHMAN**.

- **Portal Web & Download:** https://remas-app-private.vercel.app
- **Dashboard Pengurus:** https://remas-app-private.vercel.app/admin

## Download APK Terbaru (v2.1.0 — Backup DB & Optimasi Cloudinary)
- **Versi Ringan ARM64 (Mayoritas HP Modern — 20M):** [RemasBaiturrahman-v2.1.0-arm64.apk](https://github.com/wuzzstoreservice/REMAS_APP/releases/latest/download/RemasBaiturrahman-v2.1.0-arm64.apk)
  - SHA-256: `c9fe424b93c0281c68fe74e1b4f52890d92499b17d34ef18169babf16013f163`
- **Universal APK (Semua HP Android — 52M):** [RemasBaiturrahman-v2.1.0.apk](https://github.com/wuzzstoreservice/REMAS_APP/releases/latest/download/RemasBaiturrahman-v2.1.0.apk)
  - SHA-256: `d20b12fd79cc86ed230fea7a4c23fdf279059ebfd69b2ff8c5dc9d1df17bc9f2`
- **Package ID:** `id.baiturrahman.remas`

## Riwayat Rilis Utama (v1.0.0 – v2.1.0)
- **v2.1.0 (Fase 12 — Backup Database & Optimasi Kuota Cloudinary):**
  - **Backup Penuh Database JSON** (`GET /api/admin/backup`, khusus `SUPER_ADMIN`, nol bocor `passwordHash`) + workflow **GitHub Actions Auto-Backup `pg_dump` Mingguan** (retensi 90 hari).
  - **Kompresi Foto Otomatis `1080px / 78%`** di seluruh form upload Flutter + **Auto-Cleanup `publicId` Cloudinary** saat postingan/nota/bukti izin dihapus atau ditolak.
- **v2.0.0 (Fase 11):** Redesign Frontend Admin Modern (Sidebar + Drawer + Overview KPI + Modal/Toast), Landing Page `/`, Branded Splash, Dark Mode, Font Arab Amiri, & Production Guard.
- **v1.9.0 (Fase 10):** Clean-Architecture modular, Diagnostic Logger, Unit Tests & Live Smoke-Test.
- **v1.8.0 (Fase 9):** Sertifikat Release Resmi RSA-4096, Obfuscation, AES-256-GCM Token, Anti-MITM, Fallback PIN Aplikasi 6 Digit, DB Rate Limit (`HTTP 429`), Security Headers & Magic-Bytes Guard.
- **v1.0.0–v1.7.0 (Fase 1–8):** Offline-First, 1-Request Bootstrap, Absensi 5-Lapis, FCM+In-App, Excel `.xlsx`, Kas/Iuran, Galeri, Multi-Admin, Jadwal Shalat & Kiblat GPS Otomatis, Al-Qur'an 114 Surah.
