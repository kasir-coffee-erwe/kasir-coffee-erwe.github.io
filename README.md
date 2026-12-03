# Coffee eR wE — Kasir & Nota Digital (PWA)

Aplikasi kasir ringan berbasis web (PWA) khusus **Coffee eR wE Espresso Pouch** untuk mencatat pesanan, memantau daftar **Belum Lunas**, serta membuat dan mengirim **Nota Digital PNG** lengkap dengan nomor rekening & gambar **QRIS** ke WhatsApp.

## Isi Paket
- `index.html` — Aplikasi kasir & generator nota digital (mandiri, bisa berjalan 100% offline)
- `manifest.json` — Konfigurasi PWA (ikon, nama aplikasi, mode layar penuh)
- `sw.js` — Service Worker untuk dukungan akses offline
- `icons/` — Ikon aplikasi berlogo asli Coffee eR wE (Android, Maskable, iOS, Favicon)

## Cara Upload ke GitHub Pages (Gratis)
1. Buka akun GitHub kamu lalu buat repository baru (misalnya `kasir-coffee-erwe`, pilih **Public**).
2. Ekstrak file ZIP ini, lalu unggah seluruh isi di dalamnya (`index.html`, `manifest.json`, `sw.js`, dan folder `icons/`) ke root repository tersebut, kemudian klik **Commit changes**.
3. Masuk ke menu **Settings > Pages**.
4. Pada bagian **Build and deployment > Branch**, pilih `main` dan folder `/ (root)`, lalu klik **Save**.
5. Tunggu 1–2 menit hingga tautan `https://<username>.github.io/kasir-coffee-erwe/` aktif.

## Cara Pasang ke Layar Utama HP
- **Android (Chrome):** Buka tautan GitHub Pages di Chrome, ketuk tombol **+ Pasang** di kanan atas (atau menu `⋮` → **Tambahkan ke layar utama**).
- **iPhone (Safari):** Buka tautan di Safari, ketuk tombol **Share**, lalu pilih **Tambahkan ke Layar Utama**.

## Langkah Awal Setelah Terpasang
1. Buka tab **Pengaturan**.
2. Isi **Bank / E-Wallet**, **Nomor Rekening**, **Atas Nama**, dan unggah **Gambar QRIS** kamu.
3. Ketuk **Simpan Semua Pengaturan**.
4. Siap dipakai di tab **Kasir** — setiap selesai antar pesanan yang belum dibayar, buat nota dengan status **BELUM LUNAS** lalu ketuk **Kirim / Share Gambar Nota** langsung ke WhatsApp pembeli.
