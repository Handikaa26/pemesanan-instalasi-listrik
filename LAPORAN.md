# Laporan Sistem Pemesanan Jasa Instalasi Listrik
**PT. Eksavindo Mitra Mandiri**

---

## 1. Ringkasan Sistem & Arsitektur

Aplikasi **Pemesanan Jasa Instalasi Listrik** adalah sistem informasi berbasis web yang dibangun menggunakan **PHP Native** dengan arsitektur MVC ringan, terhubung ke database **TiDB Cloud Serverless (MySQL-compatible dengan TLS/SSL)**, dan di-deploy ke **Vercel Serverless (`vercel-php@0.7.3`)**.

Fitur unggulan sistem meliputi:
- Katalog paket instalasi listrik dengan filter kategori & pencarian.
- Keranjang belanja, manajemen alamat pemasangan, dan checkout multi-metode.
- **Dynamic EMVCo QRIS Generator** (`generate_qris_payload`) yang mengunci nominal tagihan secara otomatis pada Tag `54` beserta checksum `CRC16-CCITT` sehingga e-wallet (DANA, GoPay, BCA, OVO, ShopeePay, Livin' Mandiri) membaca nominal persis sesuai total pesanan.
- Pembayaran transfer bank manual dengan unggah bukti transfer.
- Cetak kuitansi / invoice PDF otomatis.
- Panel Administrator untuk verifikasi pembayaran, penjadwalan teknisi, serta manajemen produk, kategori, bank, dan promo diskon.

---

## 2. Matriks Pengguna (Role & Hak Akses)

Sistem membagi pengguna ke dalam **3 entitas aktor**:

| Fitur / Modul | Guest (Publik) | Konsumen (`id_role = 2`) | Administrator (`id_role = 1`) |
| :--- | :---: | :---: | :---: |
| Melihat Beranda & Katalog Layanan | ✅ | ✅ | ✅ |
| Pencarian & Filter Kategori Layanan | ✅ | ✅ | ✅ |
| Registrasi & Login Akun | ✅ | ✅ | ✅ |
| Menambah / Mengubah Keranjang Belanja | ❌ | ✅ | ❌ |
| Mengelola Daftar Alamat Pemasangan | ❌ | ✅ | ❌ |
| Melakukan Checkout & Pemesanan | ❌ | ✅ | ❌ |
| Membayar via GoPay QRIS Dinamis | ❌ | ✅ | ❌ |
| Membayar via Transfer Bank + Upload Bukti | ❌ | ✅ | ❌ |
| Melihat Riwayat Pesanan & Status Teknisi | ❌ | ✅ | ✅ |
| Cetak Kuitansi / Invoice PDF | ❌ | ✅ (Milik Sendiri) | ✅ (Semua Pesanan) |
| Dashboard Statistik & Omzet | ❌ | ❌ | ✅ |
| Verifikasi Pembayaran & Jadwal Teknisi | ❌ | ❌ | ✅ |
| Kelola Produk/Layanan (CRUD) | ❌ | ❌ | ✅ |
| Kelola Kategori, Bank & Diskon Promo | ❌ | ❌ | ✅ |

---

## 3. Matriks Entitas Database (CRUD & Relasi)

Berikut adalah matriks operasi **Create, Read, Update, Delete (CRUD)** serta relasi antar 12 entitas tabel pada database `pemesanan_instalasi_listrik` di TiDB Cloud:

| No | Nama Entitas (Tabel) | Primary Key | Foreign Key / Relasi | Konsumen (CRUD) | Administrator (CRUD) | Keterangan |
| :---: | :--- | :--- | :--- | :---: | :---: | :--- |
| 1 | `role` | `id_role` | - | `R` | `R` | Master hak akses (`1: Admin`, `2: Konsumen`) |
| 2 | `user` | `id_user` | `id_role -> role` | `C, R, U` (Profil) | `C, R, U, D` | Data akun pengguna & kredensial |
| 3 | `kategori` | `id_kategori` | - | `R` | `C, R, U, D` | Kategori layanan instalasi listrik |
| 4 | `produk` | `id_produk` | `id_kategori -> kategori` | `R` | `C, R, U, D` | Daftar paket & jasa instalasi listrik |
| 5 | `diskon` | `id_diskon` | `id_produk -> produk` | `R` | `C, R, U, D` | Potongan harga / promo aktif per produk |
| 6 | `alamat` | `id_alamat` | `id_user -> user` | `C, R, U, D` | `R` | Lokasi pemasangan milik konsumen |
| 7 | `bank` | `id_bank` | - | `R` | `C, R, U, D` | Rekening bank resmi tujuan transfer |
| 8 | `keranjang` | `id_keranjang` | `id_user`, `id_produk` | `C, R, U, D` | `-` | Keranjang sementara sebelum checkout |
| 9 | `favorit` | `id_favorit` | `id_user`, `id_produk` | `C, R, D` | `-` | Daftar layanan favorit konsumen |
| 10 | `pesanan` | `id_pesanan` | `id_user`, `id_produk`, `id_alamat`, `id_bank` | `C, R` | `R, U` | Header transaksi, jadwal & status pemasangan |
| 11 | `detail_pesanan` | `id_detail` | `id_pesanan`, `id_produk` | `C, R` | `R` | Rincian item, harga satuan & subtotal |
| 12 | `transaksi_gateway` | `id_gateway` | `id_pesanan -> pesanan` | `C, R` | `R, U` | Log pembayaran QRIS / Payment Gateway |

---

## 4. Penambahan 20 Data Dummy

Untuk keperluan pengujian beban, simulasi dashboard admin, serta verifikasi alur pembayaran di berbagai wilayah dan paket layanan, telah ditambahkan **20 data dummy** ke database TiDB Cloud yang mencakup:
- **20 Akun Konsumen Dummy** (`andi.wijaya@gmail.com` s.d. `indah.permata@gmail.com`, password default: `password123`).
- **20 Alamat Pemasangan** tersebar di Kota Metro, Bandar Lampung, Pringsewu, Lampung Tengah, Lampung Timur, dan Lampung Selatan.
- **20 Transaksi Pesanan (`ORD-20261126-DM01` s.d. `ORD-20261126-DM20`)** beserta `detail_pesanan` dan `transaksi_gateway` dengan variasi metode pembayaran (`payment_gateway` / QRIS dan `transfer_bank`), status pembayaran (`Lunas` dan `Menunggu Verifikasi`), serta status pengerjaan teknisi (`Pending`, `Diproses`, `Selesai`).

---

## 5. Deployment & Repositori

- **Repositori GitHub:** `https://github.com/Handikaa26/pemesanan-instalasi-listrik`
- **Database Cloud:** TiDB Cloud Serverless (`gateway01.ap-southeast-1.prod.aws.tidbcloud.com:4000`)
- **Hosting:** Vercel Serverless (`vercel.json` + `api/index.php`)
