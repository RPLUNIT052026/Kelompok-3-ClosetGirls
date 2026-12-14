# Dokumentasi Hasil Testing — Closet Girls Thriftshop
 
*Disusun oleh Claude · 14 Desember 2026 · berkas yang diuji: `index__4_.html`*
 
## Ringkasan
 
Dari **26 skenario**, **16 lulus dan 10 gagal**. Alur utama (katalog, keranjang, daftar/masuk, checkout ke WhatsApp) berjalan tanpa error JavaScript pada data normal. Yang sebaiknya diperbaiki sebelum dipakai pembeli: klaim harga yang tidak sesuai, data pembeli sebelumnya yang masih tampil di form checkout, dan barang “1 of 1” yang bisa dipesan ulang.
 
Dokumen pengujian lama (folder `js/`, 60 test `npm test`, Virtual Account, QRIS, ongkir Rp10.000) menjelaskan aplikasi dengan struktur yang berbeda. Hasilnya **tidak berlaku** untuk berkas ini dan tidak dipakai di sini.
 
## Analisis kode
 
Aplikasi ini berupa satu berkas HTML (963 baris) berisi CSS dan JavaScript tanpa backend.
 
| Bagian | Cara kerja |
|---|---|
| Katalog | 34 produk ditulis langsung di array `PRODUCTS`; filter kategori, urut harga, favorit |
| Mix & Match | Memadukan atasan/outer dengan bawahan |
| Keranjang | Tiap barang maksimal 1; disimpan di `localStorage` |
| Akun | Daftar/masuk hanya di browser; sandi disimpan sebagai hash SHA-256 |
| Checkout | Validasi nama, nomor, alamat; pesanan dikirim lewat tautan `wa.me` ke admin |
 
## Lingkungan dan metode
 
Pengujian dijalankan otomatis dengan Playwright 1.63.0 di Chromium 158.0.8127.107, lewat server lokal. `window.open` diganti tiruan, sehingga tidak ada pesan WhatsApp yang benar-benar dikirim.
 
## Skenario yang lulus
 
| ID | Skenario | Hasil aktual | Status |
|---|---|---|---|
| TC-01 | Tampil katalog | 34 produk tampil | ✅ |
| TC-02 | Filter kategori | Atasan 10, Bawahan 10, Dress 5, Outer 9 | ✅ |
| TC-03 | Urutkan harga | Termurah mulai Rp50.000, Termahal mulai Rp110.000, Terbaru kembali ke urutan awal | ✅ |
| TC-04 | Favorit | Tersimpan setelah refresh; bisa dibatalkan; ada pesan saat kosong | ✅ |
| TC-05 | Tambah/hapus dari katalog | Label tombol dan angka keranjang ikut berubah | ✅ |
| TC-06 | Isi keranjang | Subtotal benar; setelah dikosongkan, tombol Checkout nonaktif | ✅ |
| TC-07 | Refresh halaman | Isi keranjang tetap ada | ✅ |
| TC-08 | Mix & Match | Total benar, panah berputar, barang tidak ganda | ✅ |
| TC-09 | Validasi pendaftaran | Email salah, sandi < 6, dan nama kosong ditolak | ✅ |
| TC-10 | Email sudah terdaftar | Ditolak, termasuk jika beda huruf besar/kecil | ✅ |
| TC-11 | Masuk | Sandi salah ditolak; sandi benar diterima | ✅ |
| TC-12 | Checkout tanpa login | Diminta masuk atau daftar dulu | ✅ |
| TC-13 | Validasi checkout | Alamat kosong ditolak; nomor `123`, `---------`, 16 digit, dan `+08…` ditolak | ✅ |
| TC-14 | Kirim pesanan | Pesanan tersimpan, keranjang kosong, isi pesan WhatsApp sesuai | ✅ |
| TC-15 | Hitung mundur | Benar tepat sebelum dan sesudah Jumat 18.00 | ✅ |
| TC-16 | Tampilan ponsel 375 px | Tidak bisa digeser ke samping; menu Mix & Match dan Tentang disembunyikan sesuai CSS | ✅ |
 
## Skenario yang gagal
 
| ID | Skenario | Hasil aktual | Bug |
|---|---|---|---|
| TC-17 | Harga sesuai klaim “mulai Rp25.000” | Harga termurah Rp50.000 | BUG-01 |
| TC-18 | Ganti akun, lalu buka checkout | Nomor dan alamat pengguna sebelumnya masih terisi | BUG-02 |
| TC-19 | Pesan ulang barang yang sudah dipesan | Masih bisa ditambahkan ke keranjang | BUG-03 |
| TC-20 | Tutup dialog login dengan Esc, lalu daftar dari header | Checkout terbuka sendiri | BUG-04 |
| TC-21 | Keranjang terpisah per akun | Akun baru melihat keranjang akun sebelumnya | BUG-05 |
| TC-22 | Tambah barang di dua tab | Barang dari tab pertama tertimpa | BUG-06 |
| TC-23 | Data `localStorage` rusak | Katalog kosong dan muncul error pada `cg_cart`, `cg_fav`, `cg_session` | BUG-07 |
| TC-24 | Gaya label ukuran/kondisi | Tertimpa gaya label pembayaran (padding `4px 14px`, seharusnya `0 9px`) | BUG-08 |
| TC-25 | Keranjang tertutup tidak bisa difokus | Tombol di dalamnya masih menerima fokus | BUG-09 |
| TC-26 | Format email `a@@b.c` | Lolos pola validasi | BUG-10 |
 
## Temuan bug dan saran perbaikan
 
Tingkat keparahan adalah penilaian penguji.
 
| ID | Keparahan | Lokasi (baris) | Saran perbaikan |
|---|---|---|---|
| BUG-01 | Tinggi | 335, 397, 412, 429, 661; harga di 576–611 | Samakan teks promosi dengan harga asli. Komentar kode menyebut harga masih contoh. |
| BUG-02 | Tinggi (privasi) | 891, 912–922 | Panggil `$('coForm').reset()` saat pengguna keluar. |
| BUG-03 | Tinggi | 929–949 | Beri penanda `sold` pada produk. Agar berlaku untuk semua pembeli, perlu data di server atau diubah manual oleh admin. |
| BUG-04 | Sedang | 849–855, 904–908 | Kosongkan `afterLogin` pada event `cancel` milik `authDlg`. |
| BUG-05 | Sedang | 619–620 | Simpan keranjang dan favorit per email, atau kosongkan saat keluar. |
| BUG-06 | Sedang | 790–793 | Dengarkan event `storage` lalu muat ulang keranjang. |
| BUG-07 | Rendah | 619–621 | Periksa `Array.isArray` dan pastikan `session.name` ada. |
| BUG-08 | Rendah | 297–298 | Ubah selektor menjadi `.tipbox .chips` dan `.tipbox .chips span`. |
| BUG-09 | Rendah (aksesibilitas) | 474, 818–823 | Pasang atribut `inert` pada drawer saat tertutup. |
| BUG-10 | Rendah | 862 | Pakai pola `^[^\s@]+@[^\s@]+\.[^\s@]+$`. |
 
## Risiko dan batasan
 
- Keranjang dikosongkan dan muncul “Pesanan terkirim” sebelum pembeli benar-benar menekan kirim di WhatsApp. Jika batal, admin tidak menerima pesanan.
- Riwayat pesanan hanya tersimpan di browser pembeli.
- Akun hanya simulasi di browser, bukan pengamanan yang sebenarnya.
- Foto produk diambil dari tautan GitHub luar, padahal komentar kode menyebut `kolase.jpg`. Jika tautan mati, semua foto hilang.
 
**Belum diuji:** tampilan foto dan font (akses luar diblokir saat pengujian), pengiriman WhatsApp sungguhan, Firefox, Safari, perangkat fisik, dan performa.
 
## Kesimpulan
 
Fungsi dasar toko sudah berjalan. Prioritas perbaikan: **BUG-01, BUG-02, dan BUG-03**, lalu BUG-04 sampai BUG-06. Setelah diperbaiki, ulangi TC-17 sampai TC-26 beserta alur utama.
 
