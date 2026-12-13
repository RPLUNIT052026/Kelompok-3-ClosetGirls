# PENGUJIAN BLACK BOX DAN WHITE BOX — CLOSET GIRLS THRIFTSHOP (SPRINT 5)

**Proyek:** Closet Girls ThriftShop (Kelompok 3)  
**Repository:** `RPLUNIT052026/kelompok-3_sprint-2` (branch `main`)  
**URL Web:** `https://rplunit052026.github.io/kelompok-3_sprint-2/`  
**Acuan Struktur Proyek:** `index.html`, `Sprint 3/`, `Sprint 4/`, dan `Testing/Hasil-Testing.md`[cite: 14]

---

## 1. Tujuan Sprint 5
Melakukan pengujian dan evaluasi kualitas aplikasi web **Closet Girls ThriftShop** melalui dua metode:
1. **Black Box Testing:** Menguji perilaku antarmuka, validasi input, navigasi, kalkulasi harga/struk, dan alur pemesanan pengguna dari sisi luar tanpa bergantung pada struktur kode internal.
2. **White Box Testing:** Meninjau struktur berkas, pembagian modul, percabangan kondisi, serta alur logika kode pada `index.html` dan `Sprint 3/` agar selaras dengan fungsi aplikasi.

---

## 2. Pengujian Black Box

| ID | Fitur / Alur | Input / Langkah Uji | Output Aktual / Hasil yang Diharapkan | Status |
|---|---|---|---|---|
| `BB-01` | Header & Navigasi | Klik menu `Koleksi`, `Mix & Match`, `Tentang`, `Cara pesan`, cek sapaan sesi & tombol `Keluar`, serta klik `Keranjang` | Navigasi bergerak ke bagian/halaman tujuan, status sesi tampil sesuai, dan tombol `Keranjang` merespons. | `PASS` |
| `BB-02` | Hero & Katalog Koleksi | Tinjau banner *"Baju bekas, gaya baru!"*, *countdown*, pilih filter kategori (`Semua`, `Atasan`, `Bawahan`, `Dress`, `Outer`, `+ Favorit`) & `Ukuran`, lalu klik favorit / `Tambah ke keranjang` | Katalog menyaring item sesuai pilihan; kartu item menampilkan ukuran, kondisi, harga `Rp...`, serta memperbarui favorit/keranjang. | `PASS` |
| `BB-03` | Mix & Match Outfit | Pilih atau acak padanan atasan dan bawahan lalu periksa `Total outfit` dan tombol tambah *outfit* | Atasan dan bawahan tampil berdampingan, `Total outfit` terhitung otomatis, dan item dapat dimasukkan ke keranjang. | `PASS` |
| `BB-04` | Keranjang & Struk Thrift | Buka `Keranjang` dengan barang terpilih, uji tombol hapus (`x`), dan periksa bagian `STRUK THRIFT` | Daftar barang (*1 of 1*) tampil lengkap, jumlah pcs dan subtotal/total terhitung, ongkir tertera dihitung admin, dan tombol `Checkout` berfungsi. | `PASS` |
| `BB-05` | Checkout & Pesan WhatsApp | Klik `Checkout`, cek ringkasan item & subtotal, isi `Nama penerima`, `Nomor WhatsApp`, `Alamat lengkap`, pilih `Cara bayar`, lalu klik `Kirim pesanan` | Data ringkasan dan input tampil jelas; setelah `Kirim pesanan`, muncul format pesan otomatis (`CG...`) beserta tombol `Buka aplikasi` dan `Lanjutkan ke WhatsApp Web`. | `PASS` |
| `BB-06` | Tentang, Cara Pesan & FAQ | Gulir ke bagian *Tentang Closet Girls*, *Kata-kata thrift*, *Kamus thrift*, *Kenapa thrift*, 5 langkah *Cara pesan*, dan *Pertanyaan umum* | Seluruh bagian informasi tampil rapi dan item FAQ *accordion* dapat dibuka/ditutup. | `PASS` |

---

## 3. Pengujian White Box

### A. Struktur Berkas & Tanggung Jawab Modul
- **`index.html`:** Halaman utama aplikasi web yang memuat struktur antarmuka beranda, katalog, fitur *Mix & Match*, informasi toko, FAQ, serta tautan ke gaya dan skrip.
- **`Sprint 3/pages/`:** Berkas tampilan fitur terpisah (`home.html`, `catalog.html`, `product-detail.html`, `cart.html`, `checkout.html`, `login.html`, `register.html`, `logout.html`, `profile.html`, `search.html`).
- **`Sprint 3/js/`:**
  - `app.js` & `navigation.js`: Inisialisasi aplikasi serta pengaturan navigasi/perpindahan tampilan dan bagian.
  - `data/products.js` & `search.js`: Penyimpanan data katalog produk *thrift* serta logika pencarian dan penyaringan item.
  - `cart.js`: Pengelolaan item keranjang, penghitungan subtotal/ringkasan belanja, serta pembentukan data *checkout* dan format pesan pesanan.
  - `auth.js`: Pengelolaan status sesi pengguna (`login`, `register`, `logout`, profil/sapaan).
- **`Sprint 3/css/`:** Pengaturan tata letak dan gaya visual (`main.css`, `components.css`, `auth.css`).
- **`Sprint 3/assets/`:** Aset ikon (`icons/`) dan gambar produk (`images/`, `images/products/`).

### B. Pemeriksaan Alur Logika & Kondisi Percabangan
| ID | Modul / Berkas | Alur Logika & Kondisi yang Diperiksa | Hasil Evaluasi |
|---|---|---|---|
| `WB-01` | `cart.js` & Alur Checkout | Penambahan item, penghapusan item, penjumlahan subtotal/jumlah pcs, penanganan barang *1 of 1*, serta penyusunan string pesan pesanan (`CG...`) | Alur perhitungan dan penyusunan ringkasan pesanan berjalan konsisten sesuai item dan input penerima. |
| `WB-02` | `products.js` & `search.js` | Kondisi penyaringan berdasarkan kategori, ukuran, favorit, atau kata kunci pencarian serta tampilan saat hasil kosong/tidak cocok | Percabangan filter dan pencarian memetakan properti produk dengan tepat. |
| `WB-03` | `auth.js` & `navigation.js` | Kondisi status pengguna aktif vs. belum masuk serta sinkronisasi tampilan *header* dan keranjang | Transisi status sesi dan navigasi berjalan tanpa *error* konsol yang menghambat. |
| `WB-04` | Struktur Repository (`index.html`, `Sprint 3/`, `Sprint 4/`, `Sprint 5/`, `Testing/`) | Pemisahan berkas per tahap/sprint dan kejelasan rujukan dokumentasi | Struktur direktori terorganisir per folder sprint dan pengujian. |

---

## 4. Ringkasan Perbandingan Black Box & White Box

| Aspek | Black Box Testing | White Box Testing |
|---|---|---|
| **Fokus Pengujian** | Perilaku UI, input-output, navigasi, struk belanja, dan alur *checkout* ke WhatsApp | Struktur modul (`js/`, `css/`, `pages/`), logika percabangan, dan keteraturan berkas |
| **Hasil Utama** | Seluruh alur utama (`BB-01` s.d. `BB-06`) berjalan sesuai harapan | Struktur kode dan alur logika terpetakan serta selaras dengan fitur yang diuji |

---

## 5. Catatan Pemeliharaan
- Pastikan nomor WhatsApp admin pada alur konfirmasi pesanan selalu menggunakan nomor aktif resmi **Closet Girls**.
- Jaga konsistensi nama folder dan berkas di repository agar mudah ditelusuri pada setiap sprint.
```[cite: 14]
