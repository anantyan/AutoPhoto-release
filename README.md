<p align="center">
  <img src="docs/brand/autophoto-icon.svg" width="112" height="112" alt="Ikon AutoPhoto: bingkai foto perunggu hangat dengan aksen sampanye">
</p>

<h1 align="center">AutoPhoto</h1>

<p align="center">
  <b>Aplikasi Android otomatis untuk membingkai foto ke template PNG transparan secara 100% offline.</b><br>
  Cocok untuk dokumentasi acara, booth foto, dan fotografer lapangan — tanpa laptop,<br>
  tanpa internet, dan tanpa menghapus foto asli di perangkat Anda.
</p>

<p align="center">
  <img alt="Android 8.0+" src="https://img.shields.io/badge/Android-8.0%2B-3ddc84?style=flat-square&logo=android&logoColor=white">
  <img alt="100% Offline · Tanpa Internet" src="https://img.shields.io/badge/Offline-100%25%20Tanpa%20Internet-28665E?style=flat-square">
  <img alt="Distribusi APK Resmi" src="https://img.shields.io/badge/Distribusi-APK%20Resmi%20Bertanda%20Tangan-6B4C2A?style=flat-square">
  <br>
  <a href="https://github.com/anantyan/AutoPhoto-release/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/anantyan/AutoPhoto-release?style=flat-square&color=6B4C2A"></a>
</p>

<p align="center">
  <a href="#panduan-penggunaan">Panduan Penggunaan</a> ·
  <a href="#cara-pemasangan">Cara Pasang</a> ·
  <a href="#fitur-utama">Fitur Utama</a> ·
  <a href="#privasi--izin-aplikasi">Privasi &amp; Izin</a> ·
  <a href="#verifikasi-integritas-apk">Verifikasi APK</a> ·
  <a href="#faq-singkat">FAQ</a> ·
  <a href="#unduh">Unduh</a>
</p>

<br>

> [!NOTE]
> **Seluruh proses berjalan 100% offline di perangkat Anda.** AutoPhoto tidak memiliki akun, tidak mengunggah foto ke cloud, tidak meminta izin internet, dan tidak mengumpulkan telemetri apa pun.
> Repositori ini khusus menyediakan **rilis APK resmi bertanda tangan** untuk distribusi tertutup (*closed-source*).

<br>

<table>
  <tr>
    <td width="25%" valign="top">
      <h3>🖼️ Bingkai Otomatis</h3>
      Mengenali area transparan pada template PNG secara otomatis, bahkan untuk bingkai asimetris, sambil menjaga file foto asli tetap utuh.
    </td>
    <td width="25%" valign="top">
      <h3>📐 Smart Auto-Fit</h3>
      Menyesuaikan orientasi foto dengan cerdas agar foto lanskap mengisi penuh tanpa ruang kosong, sedangkan foto potret tampil rapi dengan latar blur lembut.
    </td>
    <td width="25%" valign="top">
      <h3>⚡ Pantau Latar Belakang</h3>
      Terus bekerja memantau folder masuk selama acara berlangsung, termasuk saat layar mati, lengkap dengan pengaman agar tidak memproses foto dua kali.
    </td>
    <td width="25%" valign="top">
      <h3>🔒 100% Offline &amp; Privat</h3>
      Tanpa koneksi internet, tanpa iklan, tanpa pelacakan, dan mendukung kunci biometrik (sidik jari atau pola/PIN perangkat) untuk menjaga akses aplikasi.
    </td>
  </tr>
</table>

<br>

## Panduan Penggunaan

Ikuti 5 langkah berikut untuk mulai memproses foto otomatis di perangkat Android Anda:

1. **Siapkan Bingkai PNG Transparan:** gunakan bingkai bawaan aplikasi atau siapkan file `.png` khusus dengan area tengah yang transparan untuk tempat foto.
2. **Pilih Folder Sumber & Folder Output:** pada halaman **Beranda**, pilih folder tempat foto baru masuk (sumber) dan folder terpisah untuk menyimpan hasil bingkai (output).
3. **Uji 1 Foto:** gunakan tombol **Uji 1 Foto** terlebih dahulu untuk memastikan posisi foto, mode penyesuaian (`Smart` / `Cover` / `Contain`), ukuran hasil, dan kualitas gambar sudah sesuai kebutuhan.
4. **Jalankan Watcher Latar Belakang:** aktifkan pemantau folder agar setiap foto baru langsung dibingkai otomatis. Agar proses tidak dihentikan sistem saat layar mati, izinkan opsi tanpa pembatasan baterai untuk AutoPhoto di setelan perangkat.
5. **Pantau Riwayat & Setelan:** periksa status setiap foto (berhasil, mode penyesuaian, waktu proses, atau gagal) di tab **Riwayat**, serta atur bahasa, tema, kualitas hasil, dan kunci biometrik di tab **Setelan**.

## Cara Pemasangan

1. Buka halaman **[Releases terbaru](https://github.com/anantyan/AutoPhoto-release/releases/latest)** dan unduh file `AutoPhoto-vX.Y.Z-release.apk`.
2. Ketuk file APK yang telah diunduh. Bila perangkat meminta izin, aktifkan opsi **Izinkan dari sumber ini** untuk browser atau pengelola file Anda.
3. Setelah terpasang, buka AutoPhoto dan izinkan akses **Notifikasi** agar status pemantau latar belakang selalu terlihat dengan jelas.
4. Aplikasi siap digunakan sepenuhnya secara offline.

## Fitur Utama

| Bagian | Kegunaan untuk Pengguna |
| :--- | :--- |
| **Beranda & Watcher** | Menampilkan status pemantau secara langsung, pratinjau bingkai aktif, pemilihan folder sumber/output, statistik ringkas, serta tombol **Uji 1 Foto**. |
| **Framing & Output** | Deteksi otomatis area foto pada bingkai PNG transparan, mode penyesuaian otomatis (**Smart**, **Cover**, **Contain**), pengaturan resolusi output, dan pilihan kualitas JPEG. |
| **Riwayat Pemrosesan** | Daftar hasil foto lengkap dengan ringkasan total, filter kategori (**Semua**, **Cover**, **Contain**, **Gagal**), serta opsi membersihkan tampilan riwayat tanpa menghapus catatan foto yang sudah selesai diproses. |
| **Keamanan & Kenyamanan** | Kunci aplikasi opsional menggunakan sidik jari atau kredensial layar perangkat, tanpa mencadangkan data foto ke cloud. |
| **Bahasa & Tampilan** | Mendukung **Bahasa Indonesia**, **English**, atau mengikuti bahasa sistem, lengkap dengan mode Terang, Gelap, dan penyesuaian warna perangkat. |

## Privasi & Izin Aplikasi

AutoPhoto hanya meminta izin yang benar-benar diperlukan agar aplikasi dapat berjalan di latar belakang:

| Izin / Akses | Mengapa Dibutuhkan |
| :--- | :--- |
| **Akses Folder Terpilih** | Hanya membaca folder sumber, bingkai PNG, dan menulis ke folder output yang Anda pilih sendiri. Foto asli tidak diubah atau dihapus. |
| **Notifikasi** | Menampilkan indikator bahwa pemantau foto sedang aktif, progres pemrosesan, serta pemberitahuan status penting. |
| **Layanan Latar Belakang** | Memungkinkan aplikasi tetap membungkus foto baru secara otomatis meski Anda berpindah aplikasi atau layar mati. |
| **Pengecualian Penghemat Baterai** *(opsional)* | Membantu menjaga pemantau tetap responsif selama acara panjang tanpa dihentikan otomatis oleh manajemen daya perangkat. |
| **Mulai Saat Perangkat Menyala** *(opsional)* | Melanjutkan pemantauan otomatis setelah perangkat dinyalakan ulang jika fitur ini Anda aktifkan di Setelan. |
| **Biometrik / Kunci Layar** *(opsional)* | Mengamankan pembukaan aplikasi bila kunci biometrik diaktifkan. |

> [!TIP]
> AutoPhoto **tidak meminta izin `INTERNET`**, sehingga secara teknis aplikasi tidak dapat mengirim atau mengunggah foto maupun data penggunaan Anda ke luar perangkat.

## Verifikasi Integritas APK

Setiap rilis resmi dilengkapi file `SHA256SUMS.txt` untuk memastikan file APK yang Anda unduh utuh dan tidak dimodifikasi.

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

### 2. Cek Tanda Tangan Resmi APK *(opsional)*

Pastikan nilai `SHA-256 digest` pada sertifikat cocok dengan **Signing Certificate SHA-256** yang tercantum di halaman rilis (bukan `CN=Android Debug`):

```bash
apksigner verify --verbose --print-certs AutoPhoto-vX.Y.Z-release.apk
```

## FAQ Singkat

**Apakah foto asli saya aman atau akan terhapus?**
Aman. AutoPhoto hanya membaca file dari folder sumber dan menyimpan hasil foto berbingkai sebagai file baru di folder output terpisah. File asli tidak pernah ditimpa maupun dihapus.

**Mengapa sebaiknya menonaktifkan penghemat baterai untuk AutoPhoto?**
Pada banyak perangkat Android, penghemat baterai agresif dapat menghentikan sementara aplikasi latar belakang saat layar mati. Menonaktifkan pembatasan baterai membuat pemrosesan foto selama acara tetap berjalan lancar.

**Apakah membersihkan Riwayat akan membuat foto lama diproses ulang?**
Tidak. Opsi bersihkan riwayat hanya menghapus tampilan catatan riwayat sementara, sementara daftar foto yang sudah pernah diproses tetap terjaga agar tidak terjadi duplikasi.

**Apakah aplikasi ini memerlukan koneksi internet?**
Tidak. Seluruh fitur pemantauan, penyesuaian orientasi, dan penyimpanan hasil bekerja 100% offline di perangkat Anda.

## Unduh

Unduh versi terbaru melalui **[Releases terbaru](https://github.com/anantyan/AutoPhoto-release/releases/latest)** atau jelajahi **[semua rilis](https://github.com/anantyan/AutoPhoto-release/releases)**.

| File Rilis | Keterangan |
| :--- | :--- |
| `AutoPhoto-vX.Y.Z-release.apk` | APK rilis resmi bertanda tangan untuk perangkat Android 8.0+. |
| `SHA256SUMS.txt` | Checksum SHA-256 untuk verifikasi keaslian dan keutuhan file APK. |

Hak cipta dilindungi undang-undang (*All Rights Reserved*). Aplikasi ini didistribusikan secara tertutup dalam bentuk biner resmi tanpa kode sumber publik.

<p align="center">
  <img src="docs/brand/autophoto-icon.svg" width="28" height="28" alt="AutoPhoto"><br>
  <sub>AutoPhoto — Rilis Resmi Android · 100% Offline</sub>
</p>
