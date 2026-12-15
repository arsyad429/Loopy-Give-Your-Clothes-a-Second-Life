# Loopy — Give Your Clothes a Second Life ♻️

**Loopy** adalah aplikasi Android untuk mendonasikan pakaian bekas yang masih layak pakai. Pengguna dapat melakukan pemeriksaan awal kondisi pakaian melalui foto dengan bantuan AI, mengajukan penjemputan dari rumah, memantau status donasi, dan menukarkan poin dengan reward.

Dengan semangat **“Give Your Clothes a Second Life”**, Loopy membantu pakaian yang sudah tidak digunakan agar dapat bermanfaat kembali dan mendukung pengurangan limbah tekstil. Aplikasi melayani dua peran: **donatur** yang mengajukan donasi dan **admin** yang meninjau pengajuan serta mengelola penjemputan.

## Demo MVP

Cuplikan berikut menampilkan bagian **Minimum Viable Product (MVP)** pada **01:33–01:56** dari rekaman demo Loopy (durasi 23 detik). Klik cuplikan untuk membuka video sumber di Google Drive.

Demo memperlihatkan alur pemeriksaan pakaian: memilih jenis pakaian, mengambil foto, lalu melihat hasil pemeriksaan AI sebelum mengajukan penjemputan.

[![Demo MVP Loopy — cuplikan video pada 01:33–01:56](docs/assets/loopy-mvp-demo.gif)](https://drive.google.com/file/d/1q8xsUInFQNVhIi9CUZnlSznk62bo3OQH/view?t=93)

**[Tonton video demo Loopy](https://drive.google.com/file/d/1q8xsUInFQNVhIi9CUZnlSznk62bo3OQH/view?t=93)** · [Folder video demo](https://drive.google.com/drive/folders/1wsIqmdGBs2dpYljXjUjVf5QyDXjM06J8)

Jika pemutar tidak langsung menuju bagian MVP, geser ke **01:33** dan tonton hingga **01:56**. Cuplikan GIF di atas diputar tanpa suara; video sumber tersedia melalui tautan.

## Fitur utama

| Fitur | Kegunaan |
| --- | --- |
| Akun dan verifikasi email | Donatur mendaftar, memverifikasi email dengan OTP, lalu masuk untuk mengelola donasi. |
| Pemeriksaan pakaian dengan AI | Foto JPEG/PNG dan jenis pakaian digunakan untuk membantu pemeriksaan awal kelayakan donasi. |
| Pengajuan penjemputan | Donatur mengisi alamat, kontak, jumlah pakaian, dan preferensi jadwal pickup. |
| Pelacakan donasi | Halaman Donasiku menampilkan status pengajuan, jadwal final, dan riwayat donasi. |
| Pengelolaan oleh admin | Admin meninjau pengajuan, menerima atau menolak dengan alasan, menetapkan jadwal, dan memperbarui status. |
| Poin dan rewards | Donasi yang selesai memberi 10 poin per pengajuan; donatur dapat melihat saldo, katalog reward, dan riwayat penukaran. |

Pemeriksaan AI merupakan penilaian awal. Admin tetap meninjau pengajuan sebelum proses penjemputan. Detail kebutuhan produk dan tampilan tersedia di [PRD v2.1](docs/reference/PRD-v2.1.md) dan [peta layar Figma](docs/screen-map.md).

## Alur aplikasi

1. Donatur mulai dari landing, mendaftar dengan verifikasi email, lalu masuk dengan email dan kata sandi untuk kunjungan berikutnya. Admin dibuat lewat CLI dan masuk dari halaman yang sama. [Autentikasi](docs/auth-go.md)
2. Donatur memilih foto JPEG/PNG dan jenis pakaian. Hasil yang berpotensi layak membuka formulir pickup berisi alamat, kontak, jumlah, serta preferensi jadwal. [Pemeriksaan pakaian](android/app/src/main/java/id/ac/loopy/feature/clothingcheck/README.md) · [Form pickup](android/app/src/main/java/id/ac/loopy/feature/pickup/README.md)
3. Admin meninjau pengajuan, menetapkan jadwal atau menolak dengan alasan, lalu menandai pengajuan dijemput dan selesai. Donatur melihat status, jadwal final, dan riwayat di Donasiku. [Alur admin](docs/donation-review-go.md)
4. Penyelesaian memberi 10 poin sekali per pengajuan. Donatur melihat saldo, katalog, dan riwayat penukaran dari API. [Poin dan rewards](docs/completion-rewards.md)

## Teknologi

| Komponen | Teknologi |
| --- | --- |
| Aplikasi Android | Kotlin, Jetpack Compose, Retrofit, dan Room. |
| Backend | Go untuk API, autentikasi, pengajuan donasi, dan transaksi poin. |
| Database | PostgreSQL untuk akun, donasi, dan riwayat transaksi. |
| Pemeriksaan foto | Groq untuk analisis kondisi pakaian melalui foto. |
| Verifikasi email | SMTP untuk pengiriman OTP. |
| Lingkungan pengembangan | Docker Compose untuk menjalankan backend dan database. |

## Menjalankan untuk pengembangan

1. Siapkan Docker Compose, JDK 17, Android SDK Platform 36, dan Build Tools 36.0.0.
2. Siapkan `.env` lokal dari [contoh environment](.env.example). Isi `GROQ_API_KEY` untuk foto dan variabel SMTP untuk OTP. Pengujian lokal tanpa SMTP dapat memakai `AUTH_EMAIL_VERIFICATION_REQUIRED=false`.
3. Jalankan backend dari root repository.

```sh
API_PORT=8082 docker compose -p loopy-go up --build -d --wait db backend
curl -fsS http://127.0.0.1:8082/ready
```

4. Buka `android/` di Android Studio atau jalankan Gradle dari folder itu. Untuk emulator, sesuaikan URL dengan port backend. Untuk HP fisik, jalankan `adb reverse tcp:8082 tcp:8082` di laptop dan gunakan `http://127.0.0.1:8082/` saat build. Properti URL membutuhkan garis miring di akhir.

```sh
cd android
./gradlew assembleDebug testDebugUnitTest lintDebug \
  -PLOOPY_API_BASE_URL=http://10.0.2.2:8082/
```

APK debug ada di `android/app/build/outputs/apk/debug/app-debug.apk`. Untuk VM, ikuti panduan deploy termasuk konfigurasi SMTP, startup, akun admin, dan backup. [Pengembangan Android](android/README.md) · [Deploy LXC](docs/deploy-lxc.md)

## Peta repository

| Lokasi | Isi |
| --- | --- |
| [Android](android/README.md) | UI per fitur, navigasi berdasarkan sesi, Retrofit, Room, dan tes. |
| [Backend](backend/README.md) | API, aturan akses, transaksi, serta migrasi PostgreSQL. |
| [Docker](docker/README.md) | Build backend dan template environment VM. |
| [Dokumentasi](docs/README.md) | Kontrak API, alur deploy, rujukan Figma, dan hasil verifikasi. |
| [Skrip](scripts/README.md) | Build Android dalam container dan pemeriksaan struktur. |
| [Desain](UI%20design/README.md) | Sumber desain Loopy. |
| [GitHub](.github/README.md) | Workflow CI dan template kontribusi. |

[Compose development](compose.yaml) menjalankan API dan database serta profil opsional `tools`. [Compose LXC](compose.lxc.yaml) menjalankan backend dan database di VM. [Dockerfile Android](Dockerfile) membangun image untuk profil `tools`. Ikuti [panduan kontribusi](CONTRIBUTING.md) sebelum membuka PR.

Referensi konsep adalah ReWear, Garuda Hacks 6.0 (2025), oleh Farella Kamala Budianto, Kenlyn Tesalonika Winata, dan Vincentia Belinda Sumartoyo, sesuai atribusi PRD. Katalog dan checksum materi kuliah ada di [rujukan PAPB](docs/reference/README.md). Tim perlu menentukan lisensi source dan desain sebelum distribusi yang lebih luas.
