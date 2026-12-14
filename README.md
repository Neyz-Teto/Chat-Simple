# Temu — ruang obrolan sementara

Temu adalah web chat realtime untuk ruang privat berisi beberapa peserta. Halaman memakai GitHub Pages dan Firebase Authentication anonim + Realtime Database.

## Aktifkan chat

1. Di Firebase Console untuk project `chat-simple-895db`, buka **Authentication → Sign-in method** dan aktifkan **Anonymous**.
2. Buka **Authentication → Settings → Authorized domains** dan tambahkan `neyz-teto.github.io`.
3. Buka **Realtime Database → Rules**, ganti rules yang ada dengan isi `database.rules.json`, lalu klik **Publish**.
4. Di GitHub, buka **Settings → Pages** dan pilih **GitHub Actions** sebagai sumber publikasi.
5. Setelah workflow **Deploy Pages** selesai, buka `https://neyz-teto.github.io/Chat-Simple/`.

Rules mengunci database secara default. Hanya akun anonim yang telah menjadi anggota ruang dapat membaca data. ID ruang dibuat acak 192-bit; siapa pun yang mendapat tautannya dapat bergabung, jadi bagikan hanya ke peserta yang dimaksud.

## Cara kerja privasi

- Profil (nama dan avatar) tersimpan di browser. Isi pesan tidak ditaruh di localStorage atau riwayat chat lokal.
- Pesan realtime berada di Realtime Database selama sesi pengirim aktif. Firebase menghapus pesan dari tab pengirim saat koneksi tab itu terputus. Tombol **Keluar** menghapus pesan dari sesi tersebut saat itu juga.
- Pemilik dapat **Akhiri ruang** untuk menghapus ruang dan semua isi untuk seluruh peserta. Jika peserta terakhir keluar dengan normal, ruang juga dihapus.
- Jika semua tab tertutup karena browser/crash, Firebase menjalankan operasi hapus pesan saat mendeteksi koneksi putus. Metadata ruang yang tertinggal dibersihkan ketika tautannya dibuka kembali setelah 12 jam tidak aktif.
- Tidak ada email atau kata sandi. Nama tampilan tidak diverifikasi dan akun anonim terikat pada browser/perangkat.
- Gambar JPEG/PNG/WebP dikompres di browser, maksimum 220 KB setelah kompresi. Database membatasi ruang hingga 100 pesan.

Firebase tetap menerima data untuk mengirim pesan realtime. Penghapusan dari database bukan jaminan bahwa layanan tidak memiliki log operasional atau salinan cadangan sesuai kebijakan provider.

## Menjalankan rules melalui Firebase CLI (opsional)

Pasang Firebase CLI, lalu jalankan dari repo ini:

```sh
firebase login
firebase deploy --only database
```

`.firebaserc` menunjuk ke project yang sudah dipakai aplikasi. Jangan pernah menambahkan service account/admin key ke repo publik. API key Firebase Web yang ada di `index.html` adalah konfigurasi client; akses database dibatasi oleh Authentication dan Realtime Database Rules.
