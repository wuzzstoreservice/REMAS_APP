# Aplikasi Remaja Masjid Baiturrahman Pagutan (REMAS_APP)

Aplikasi resmi pendaftaran keanggotaan, keamanan perangkat biometrik, dan absensi kegiatan **Remaja Masjid Baiturrahman Pagutan**.

## Unduh Aplikasi Android (APK)

- **Versi Terbaru:** `v1.2.1` (`52M`)
- **Direct Download (GitHub Release):** [Download RemasAbsensi-v1.2.1.apk](https://github.com/wuzzstoreservice/REMAS_APP/releases/latest/download/RemasAbsensi-v1.2.1.apk)
- **File di Repo:** [`apk/RemasAbsensi-v1.2.1.apk`](./apk/RemasAbsensi-v1.2.1.apk)
- **SHA-256:** `6c67b61cd9ebd7e53d239dda4a1c2e8c56c0948398117ef1e3b4407afa5298b3`

## Fitur Lengkap v1.2.1
- **Branding Resmi:** Ikon aplikasi Android (Adaptive Icon), iOS, logo Login, & favicon Dashboard Admin resmi Remaja Masjid Baiturrahman Pagutan.
- **Fase 1 (Pendaftaran & Approval Admin):** Form biodata lengkap + status domisili kondisional + upload foto maks. 2 MB (Cloudinary) + persetujuan Admin.
- **Fase 2 (Keamanan Perangkat & Anti Titip Absen):** Verifikasi prioritas **Sidik Jari -> Vermuk -> PIN/Password HP**, kunci kriptografi **ECDSA P-256 (AndroidKeyStore)**, ikatan 1 akun = 1 HP, & alur Reset HP oleh Admin.
- **Fase 3 (Absensi Kegiatan Masjid):** Daftar kegiatan masjid real-time + Absen Hadir & Pulang 5 lapis (Akun Aktif + Device Terikat + ECDSA + Anti-Fake GPS + Geofencing) + Riwayat & Rekap CSV.

## Cara Instalasi di Android
1. Unduh **RemasAbsensi-v1.2.1.apk** melalui tautan di atas.
2. Instal langsung dari File Manager (bisa menimpa versi sebelumnya tanpa uninstall).
3. Login -> izinkan akses **Lokasi (GPS)** -> aktivasi biometrik/PIN -> pilih kegiatan masjid dan tekan **Absen Hadir**.
