# Kasir Toko (PWA offline + online)

## 1. Firebase
1. Buat project di console.firebase.google.com, tambahkan aplikasi Web, salin `firebaseConfig`.
2. Authentication: aktifkan Email/Password, lalu buat akun admin.
3. Firestore Database: buat database, tempel isi `firestore.rules` di tab Rules, Publish.
4. Buat dokumen `users/{UID akun admin}` berisi: nama (string), email (string), role = "admin" (string), aktif = true (boolean).
5. Tempel blok `const firebaseConfig = {...};` ke file `config.js`. Jangan timpa `config.js` saat memperbarui aplikasi.

## 2. GitHub
Buat repository baru, pilih "uploading an existing file", unggah semua file di folder ini (bukan zip-nya), lalu Commit.

## 3. Vercel
Add New > Project > impor repository. Framework Preset: Other. Deploy.
Tambahkan domain Vercel di Firebase > Authentication > Settings > Authorized domains.

## 4. Pasang di Android
Buka alamat Vercel di Chrome, login sekali saat online, lalu menu ⋮ > Install app.

## Uji offline
Aktifkan mode pesawat, buat transaksi, matikan mode pesawat, pastikan statusnya "Tersinkron".

## Hal yang perlu dijaga
- Sinkron berjalan saat aplikasi terbuka dan online.
- Jangan hapus data browser sebelum tersinkron.
- Jangan hapus produk atau nonaktifkan kasir selagi masih ada transaksi offline yang belum terkirim, karena transaksinya bisa ditolak.
- Dua perangkat yang sama-sama offline bisa menjual stok yang sama sehingga stok menjadi minus.
- Setiap mengubah file, naikkan `CACHE` di `sw.js` (kasir-v2, dan seterusnya).
