# Aplikasi Remaja Masjid (REMAS_APP)

Aplikasi resmi pendaftaran keanggotaan, keamanan perangkat biometrik, dan absensi digital **Remaja Masjid**.

## Unduh Aplikasi Android (APK)

- **Versi Terbaru:** `v1.1.0` (`51M`)
- **Direct Download (GitHub Release):** [Download RemasAbsensi-v1.1.0.apk](https://github.com/wuzzstoreservice/REMAS_APP/releases/latest/download/RemasAbsensi-v1.1.0.apk)
- **File di Repo:** [`apk/RemasAbsensi-v1.1.0.apk`](./apk/RemasAbsensi-v1.1.0.apk)
- **SHA-256:** `7cd104d2ad94708e5994312d07de24b1149a9ac5526c9aff0fc6b3937d531264`

## Fitur Terbaru v1.1.0 (Fase 1 + Fase 2)
- **Fase 1 (Pendaftaran & Approval Admin):** Form biodata lengkap + status domisili kondisional + upload foto maks. 2 MB (Cloudinary) + persetujuan Admin.
- **Fase 2 (Keamanan Perangkat & Anti Titip Absen):**
  - Verifikasi prioritas **Sidik Jari → Verifikasi Wajah (Vermuk) → Fallback PIN / Pola / Password HP**.
  - **Device Binding ECDSA P-256 ()**: 1 akun = 1 HP aktif, Kunci Publik tersimpan di Supabase.
  - **Uji Verifikasi Kriptografi ECDSA** langsung ke server.
  - **Alur Ganti / Reset HP** dengan persetujuan Admin di Dashboard Web.

## Cara Instalasi di Android
1. Unduh file **RemasAbsensi-v1.1.0.apk** melalui tautan di atas.
2. Instal langsung dari File Manager (bisa menimpa v1.0.0 tanpa uninstall).
3. Login → jika akun sudah disetujui Admin, ketuk **Aktivasi Biometrik / PIN & Ikat HP Ini**.
