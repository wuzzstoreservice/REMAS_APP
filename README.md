# Aplikasi Remaja Masjid (REMAS_APP)

Aplikasi resmi pendaftaran keanggotaan, keamanan perangkat biometrik, dan absensi kegiatan **Remaja Masjid**.

## Unduh Aplikasi Android (APK)

- **Versi Terbaru:** `v1.2.0` (`51M`)
- **Direct Download (GitHub Release):** [Download RemasAbsensi-v1.2.0.apk](https://github.com/wuzzstoreservice/REMAS_APP/releases/latest/download/RemasAbsensi-v1.2.0.apk)
- **File di Repo:** [`apk/RemasAbsensi-v1.2.0.apk`](./apk/RemasAbsensi-v1.2.0.apk)
- **SHA-256:** `86a372998f94531ca9788a7e052d5798f5413e914d346e2414c20f558cb666bd`

## Fitur Lengkap v1.2.0 (Fase 1 + Fase 2 + Fase 3)
- **Fase 1 (Pendaftaran & Approval Admin):** Form biodata lengkap + status domisili kondisional + upload foto maks. 2 MB (Cloudinary) + persetujuan Admin.
- **Fase 2 (Keamanan Perangkat & Anti Titip Absen):** Verifikasi prioritas **Sidik Jari -> Vermuk -> PIN/Password HP**, kunci kriptografi **ECDSA P-256 (AndroidKeyStore)**, ikatan 1 akun = 1 HP, & alur Reset HP oleh Admin.
- **Fase 3 (Absensi Kegiatan Masjid):**
  - Daftar kegiatan masjid dari Dashboard Admin lengkap dengan jarak real-time & status radius geofence.
  - **Absen Hadir & Absen Pulang** tervalidasi **5 lapis**: Akun Aktif + Device Terikat + Challenge ECDSA + **Anti-Fake GPS** + **Geofencing Server**.
  - Tab **Riwayat Kehadiran** di aplikasi & **Rekap + Export CSV** di Dashboard Admin.

## Cara Instalasi di Android
1. Unduh **RemasAbsensi-v1.2.0.apk** melalui tautan di atas.
2. Instal langsung dari File Manager (bisa menimpa versi sebelumnya tanpa uninstall).
3. Login -> izinkan akses **Lokasi (GPS)** -> aktivasi biometrik/PIN -> pilih kegiatan masjid dan tekan **Absen Hadir**.
