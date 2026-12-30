# AutoPhoto — Rilis Resmi Android (APK)

Repositori ini hanya menampung **rilis biner resmi (APK bertanda tangan)** untuk aplikasi **AutoPhoto** (*close-source distribution* — kode sumber berada di repositori privat).

## Unduh APK Terbaru

Buka halaman **[Releases](https://github.com/anantyan/AutoPhoto-release/releases)** untuk mengunduh:
- `AutoPhoto-vX.Y.Z-release.apk` — APK rilis resmi teroptimasi (R8 minify & shrink resources)
- `SHA256SUMS.txt` — checksum SHA-256 resmi

## Fitur Utama

- **Photo-in-Frame Otomatis**: Deteksi lubang transparan dinamis pada bingkai PNG asimetris (`+2 px` bleed, non-destruktif terhadap foto asli).
- **Smart Auto-Fit**: Foto landscape & persegi selalu full-bleed `Cover` tanpa ruang atas/bawah; foto portrait otomatis `Contain` dengan latar blur halus.
- **Mesin Performa Tinggi**: Pure Kotlin + Skia/`libjpeg-turbo` dengan buffer pooling, antrean serial, dan single-transaction Room checkpoint.
- **Keamanan & Privasi**: **100% offline-first** — tanpa izin `android.permission.INTERNET`, tanpa telemetri, `allowBackup="false"`, dukungan Kunci Layar Biometrik (`BiometricPrompt`).
- **Universal Android Native**: Mendukung antarmuka Bahasa Indonesia, English, atau mengikuti bahasa sistem.

## Verifikasi Integritas File

### 1. Cek Checksum SHA-256

**Linux / macOS / Git Bash:**
```bash
sha256sum -c SHA256SUMS.txt
```

**Windows PowerShell:**
```powershell
Get-FileHash .\AutoPhoto-vX.Y.Z-release.apk -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

### 2. Cek Tanda Tangan Resmi APK (`apksigner`)

Pastikan `SHA-256 digest` sertifikat cocok dengan nilai **Signing Certificate SHA-256** yang tercantum di catatan rilis (bukan `CN=Android Debug`):

```bash
apksigner verify --verbose --print-certs AutoPhoto-vX.Y.Z-release.apk
```
