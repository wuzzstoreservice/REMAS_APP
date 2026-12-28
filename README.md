# REMAS BAITURRAHMAN (REMAS_APP)

Aplikasi resmi keanggotaan, notifikasi pengumuman, keamanan perangkat biometrik, dan absensi kegiatan **Remaja Masjid Baiturrahman Pagutan**.

## Unduh Aplikasi Android (APK)

- **Nama Aplikasi:** `REMAS BAITURRAHMAN`
- **Package ID:** `id.baiturrahman.remas`
- **Versi Terbaru:** `v1.3.0` (`53M`)
- **Direct Download (GitHub Release):** [Download RemasBaiturrahman-v1.3.0.apk](https://github.com/wuzzstoreservice/REMAS_APP/releases/latest/download/RemasBaiturrahman-v1.3.0.apk)
- **File di Repo:** [`apk/RemasBaiturrahman-v1.3.0.apk`](./apk/RemasBaiturrahman-v1.3.0.apk)
- **SHA-256:** `1f5480ccb0618141ee94cff553fb8e9bccd74a495c91fc2b436856da96dc47c9`

## Fitur Lengkap v1.3.0
- **Branding Resmi:** Package `id.baiturrahman.remas`, nama **REMAS BAITURRAHMAN**, ikon resmi Android/iOS/Web.
- **Fase 1 (Pendaftaran & Approval Admin):** Form biodata lengkap + status domisili kondisional + upload foto maks. 2 MB (Cloudinary) + persetujuan Admin.
- **Fase 2 (Keamanan Perangkat & Anti Titip Absen):** Prioritas **Sidik Jari -> Vermuk -> PIN/Password HP**, kunci **ECDSA P-256 (AndroidKeyStore)**, ikatan 1 akun = 1 HP, & alur Reset HP.
- **Fase 3 (Absensi Kegiatan Masjid):** Daftar kegiatan masjid real-time + Absen Hadir & Pulang 5 lapis (Akun Aktif + Device Terikat + ECDSA + Anti-Fake GPS + Geofencing) + Riwayat & Rekap CSV.
- **Fase 4 (Notifikasi Ganda — FCM Push + In-App):**
  - **FCM Push Notification** langsung masuk ke bar notifikasi HP (termasuk saat aplikasi ditutup).
  - **In-App Notification Center** (ikon lonceng + badge unread + banner pengumuman di beranda).
  - Notifikasi otomatis saat pendaftaran disetujui/ditolak atau ada kegiatan masjid baru.

## Catatan Instalasi v1.3.0
Karena package name berubah menjadi `id.baiturrahman.remas`, Anda dapat meng-uninstall versi lama (`id.remas.remas_absensi`) terlebih dahulu lalu menginstal **RemasBaiturrahman-v1.3.0.apk**.
