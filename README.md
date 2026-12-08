# Promo Member

Alat kasir untuk promo tanggal kembar (1.1, 2.2, … 12.12) Sumber Abadi Motor:

- **Kirim**: pesan siap salin untuk Siaran WhatsApp Business, atau kirim satu per satu lewat tombol WA dengan tanda "Terkirim".
- **Member**: tambah member manual atau impor CSV dari iSeller (hanya grup "Member").
- **Pengaturan**: nama toko, diskon, jadwal pengingat (H-3, H-1, Hari H), dan isi pesan.

Data disimpan di Firebase Firestore dan tersinkron **realtime** ke semua yang membuka halaman.

## Menyambungkan Firebase (sekali saja)

1. Buka https://console.firebase.google.com, **Add project**, beri nama (mis. `promo-member-sam`). Google Analytics boleh dimatikan.
2. Menu **Build > Firestore Database > Create database**, pilih lokasi `asia-southeast2 (Jakarta)`, mode **production**.
3. Tab **Rules**: tempel isi `firestore.rules` dari repo ini, lalu **Publish**.
4. **Project settings** (ikon gerigi) > **Your apps** > ikon **Web `</>`**, daftarkan app, salin objek `firebaseConfig`.
5. Isi nilai-nilai itu ke `firebase-config.js`.

## Login karyawan (email + PIN)

Halaman hanya bisa dipakai setelah masuk dengan email dan PIN. Akun dibuat oleh pemilik toko, bukan oleh karyawan sendiri.

1. Firebase Console > **Security > Authentication > Get started** > **Sign-in method** > **Email/Password** > aktifkan (Enable), Save.
2. **Authentication > Settings > User actions**: matikan **Enable create (sign-up)** supaya orang lain tidak bisa membuat akun sendiri. Save.
3. **Authentication > Users > Add user**: isi email karyawan dan PIN (minimal 6 angka). Ulangi untuk tiap karyawan.
4. **Firestore Database > Rules**: tempel isi `firestore.rules` terbaru, Publish.

Menghapus akses karyawan: Authentication > Users > titik tiga > Disable/Delete account.
Ganti PIN: Authentication > Users > titik tiga > Reset password (dikirim ke email), atau hapus lalu buat ulang akunnya.
