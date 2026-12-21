# 02. Desain UI, Wireframe & Objek UI

Dokumen desain mendefinisikan **5 halaman utama** (`P001`–`P005`) yang merepresentasikan alur *end-to-end* **UC09: Reservasi Penitipan**, termasuk skenario pembatalan oleh penyedia (*Alternative Flow 5a*).

---

## 1. Ringkasan Halaman (Page Overview)

| ID Page | Kode Wireframe | Nama Halaman | Fungsi Utama |
| :--- | :--- | :--- | :--- |
| **P001** | `W-01` | Halaman Beranda, Rekomendasi & Katalog | Halaman utama Pelanggan: navigasi, pencarian cepat lokasi & periode, kategori penyimpanan, rekomendasi otomatis (`FR-18`), filter & sortir (`FR-12`), dan katalog aktif (`FR-05`). |
| **P002** | `W-02` | Halaman Menu Sewa (Pilih Tanggal & Tempat) | Langkah 1 UC09: memilih tanggal mulai–berakhir, mengecek kuota tersedia, dan memilih tempat. Mendukung pengecualian penyedia yang membatalkan pada Alur Alternatif 5a. |
| **P003** | `W-03` | Halaman Form Pemesanan & Harga Otomatis | Langkah 2 UC09: mengisi data diri, detail barang titipan (`FR-06`), melihat ringkasan perhitungan harga otomatis (`FR-07`) dan ketentuan perlindungan (`FR-14`). |
| **P004** | `W-04` | Halaman Pembayaran Payment Gateway (Escrow) | Langkah 3 UC09: memilih metode pembayaran (QRIS, Virtual Account, E-Wallet), melihat total tagihan, menyelesaikan pembayaran (`FR-08`), dan melihat alur pascapembayaran. |
| **P005** | `W-05` | Halaman Riwayat Pemesanan & Pembatalan Penyedia | Menampilkan daftar pesanan Pelanggan, status **"Dibatalkan Penyedia"**, info *refund* 100%, modal alasan pembatalan, dan tombol cari penyedia lainnya. |

---

## 2. Detail Halaman & Objek UI

### `P001`: Halaman Beranda & Katalog (`W-01`)

Struktur visual pada wireframe `W-01` terdiri dari:
- **Top Announcement Bar:** Informasi `[Escrow] Pembayaran Escrow · Verifikasi KTP/KTM · Non Door-to-Door (Antar-Ambil Mandiri)` serta tautan `Bantuan` dan `Beralih ke Mode Penyedia Tempat`.
- **Hero Section:** Judul *"Simpan Barang Kost Aman, Terjangkau & Fleksibel Saat Libur"*, pencarian cepat Lokasi & Periode, serta 3 *trust badges* (`Penyedia Terverifikasi KTP/KTM`, `Dana Ditahan Sistem (FR-08)`, `Bukti Foto Check-In (FR-11)`).
- **Kategori Penyimpanan (01–04):**
  1. `01` Koper & Pakaian (Mulai Rp 25rb/minggu)
  2. `02` Kardus Buku & ATK (Mulai Rp 20rb/minggu)
  3. `03` Elektronik Kost (Rak Kering & Aman)
  4. `04` Paket Libur Semester (Hemat s.d. 30% / bulan)
- **Rekomendasi Otomatis — `FR-18` (Delighter):** Kartu penyedia terbaik berdasarkan riwayat & lokasi terdekat (misal: area Telkom Univ < 2 km).
- **Filter & Sortir (`FR-05` & `FR-12`) + Katalog Ruang Penyimpanan:** Panel filter di sisi kiri dan *grid* kartu ruang penyimpanan aktif di sisi kanan.
- **Banner CTA Penyedia Tempat & Footer:** Ajakan mendaftar sebagai penyedia tempat dan navigasi bantuan.

#### Tabel Objek UI `P001`

| ID Objek | Nama Objek UI | Jenis / Tipe | Keterangan / Fungsi |
| :--- | :--- | :--- | :--- |
| `UI-P001-01` | Navigasi Atas (`Beranda`, `Cari Ruang`, `Pesanan Saya`, `Pesan`) | Navigation Link | Menu navigasi utama Pelanggan untuk berpindah antar halaman; menu `"Cari Ruang"` mengarahkan ke pencarian/sewa ruang. |
| `UI-P001-02` | Badge `"KTP/KTM Terverifikasi"` | Badge / Label | Menampilkan status verifikasi identitas KYC Pelanggan sebagai syarat prekondisi reservasi. |
| `UI-P001-03` | Tombol `"Ajukan Penitipan"` | Button | Tombol aksi utama di *header* untuk langsung masuk ke Halaman Menu Sewa (`P002`). |
| `UI-P001-04` | Kolom Pencarian Lokasi & Periode + Tombol `"Cari Ruang"` | Text Input & Button | Mencari tempat penyimpanan berdasarkan lokasi sekitar kost (misal: Sukabirus, Bojongsoang) dan periode (Minggu/Bulan). |
| `UI-P001-05` | Kartu Kategori Penyimpanan (`01`–`04`) | Category Card | Memfilter ruang berdasarkan kategori barang (Koper & Pakaian, Kardus Buku & ATK, Elektronik Kost, Paket Libur Semester). |
| `UI-P001-06` | Panel `"Filter & Sortir"` + Tombol `"Terapkan Filter"` | Dropdown, Range, Checkbox & Button | Mengurutkan katalog (Jarak Terdekat, Harga, Rating) dan menyaring rentang harga, rating ≥ 4.5, kuota tersedia, CCTV & rak kering, serta menerima elektronik kost. |
| `UI-P001-07` | Kartu Rekomendasi & Katalog Ruang Penyimpanan | Card Grid | Menampilkan foto ruang, sisa kuota/label, rating & ulasan, nama penyedia, jarak, harga per minggu, dan label. |
| `UI-P001-08` | Tombol `"Lihat Detail & Reservasi"` / `"Lihat Detail"` | Button | Membuka detail ruang penyimpanan atau melanjutkan reservasi ke halaman sewa/pemesanan. |

---

### `P002`: Halaman Menu Sewa (`W-02`)

Menampilkan *Progress Stepper* 4 langkah (`1. Pilih Tanggal & Tempat` aktif, `2. Data Diri & Detail Barang`, `3. Halaman Pembayaran`, `4. Status Real-Time`).

#### Tabel Objek UI `P002`

| ID Objek | Nama Objek UI | Jenis / Tipe | Keterangan / Fungsi |
| :--- | :--- | :--- | :--- |
| `UI-P002-01` | Navigasi Atas (`Beranda`, `Sewa`, `Riwayat Pemesanan`, `Pesan`) | Navigation Bar | Navigasi utama dengan menu `"Sewa"` aktif serta badge `"KTP/KTM Verified"`. |
| `UI-P002-02` | Stepper Proses Reservasi (Langkah 1–4) | Progress Stepper | Menampilkan tahapan alur UC09 dengan tahap `"1. Pilih Tanggal & Tempat"` dalam status aktif. |
| `UI-P002-03` | Banner Catatan Alt Flow 5a | Info Alert Banner | Menginformasikan bahwa penyedia yang sebelumnya membatalkan otomatis disembunyikan bila halaman diakses dari `P005`. |
| `UI-P002-04` | Input `"Tanggal Sewa Mulai"` | Date Picker | Memilih tanggal mulai penitipan barang (contoh: `15 Desember 2026`). |
| `UI-P002-05` | Input `"Tanggal Sewa Berakhir"` | Date Picker | Memilih tanggal berakhir penitipan sekaligus menampilkan estimasi durasi (contoh: `12 Januari 2027 — 4 Minggu`). |
| `UI-P002-06` | Tombol `"Tampilkan Tempat Tersedia"` | Button | Memicu `ReservasiController` mengecek ketersediaan kuota dan memuat daftar tempat penyimpanan sesuai rentang tanggal. |
| `UI-P002-07` | Daftar Kartu Tempat Penyimpanan Tersedia | Card Grid | Menampilkan tempat tersedia (misal: Gudang Kost Pak Budi, Ruang Titip Bu Sari, Mini Storage Telekom) beserta sisa slot, rating, jarak, dan tarif mingguan. |
| `UI-P002-08` | Tombol `"Pilih & Isi Detail Barang"` | Button | Memilih tempat penyimpanan terkait dan menavigasi Pelanggan ke Halaman Form Pemesanan (`P003`). |

---

### `P003`: Halaman Form Pemesanan & Ringkasan Harga Otomatis (`W-03`)

Menampilkan *Progress Stepper* dengan tahap `2. Data Diri & Detail Barang` aktif, terbagi menjadi dua kolom: form input di sisi kiri (Langkah 5a & 5b) dan panel ringkasan harga di sisi kanan (Langkah 6).

#### Contoh Perhitungan pada Wireframe `W-03`
- Penyedia: **Gudang Kost Pak Budi** (`15 Des 2026 – 12 Jan 2027` = **4 Minggu**)
- Barang: `Koper Kabin 24"`, dimensi `60 × 40 × 28 cm`, `2 Unit`
- Sewa (`2 Unit × 4 Mgg × Rp 45.000`): `Rp 360.000`
- Tambahan Rak Kering Khusus: `Rp 20.000`
- Diskon Paket ≥ 4 Minggu (`-10%`): `-Rp 36.000`
- **Total Harga Otomatis:** **`Rp 344.000`**

#### Tabel Objek UI `P003`

| ID Objek | Nama Objek UI | Jenis / Tipe | Keterangan / Fungsi |
| :--- | :--- | :--- | :--- |
| `UI-P003-01` | Stepper Proses Reservasi (Langkah 2 Aktif) | Progress Stepper | Menunjukkan Pelanggan berada pada tahap `"2. Data Diri & Detail Barang"`. |
| `UI-P003-02` | Input `"Nama Lengkap"`, `"No. Telepon / WhatsApp"`, `"Alamat Kost Saat Ini"` | Text Input | Mengisi identitas dan kontak Pelanggan untuk pencatatan reservasi serta koordinasi antar-ambil mandiri. |
| `UI-P003-03` | Input `"Perkiraan Jam Antar Mandiri"` | Time Picker | Menentukan estimasi jam pengantaran barang secara mandiri ke lokasi Penyedia Tempat. |
| `UI-P003-04` | Input `"Nama Barang"`, `"Perkiraan Dimensi"`, `"Jumlah Unit"` | Text & Number Input | Mendaftarkan detail barang titipan (misal: `Koper Kabin 24"`, `60 × 40 × 28 cm`, `2 Unit`). |
| `UI-P003-05` | Tombol `"Tambah Barang"` | Button | Menambahkan baris formulir item barang baru jika Pelanggan menitipkan lebih dari satu jenis barang. |
| `UI-P003-06` | Panel `"Ringkasan Harga Otomatis"` | Summary Card / Label | Menampilkan rincian perhitungan otomatis biaya sewa (`unit × durasi × tarif`), tambahan rak kering, diskon paket, dan total harga otomatis. |
| `UI-P003-07` | Informasi `"Ketentuan Perlindungan Barang (FR-14)"` | Info Box / Label | Menampilkan informasi penahanan dana sementara hingga masa penyimpanan selesai. |
| `UI-P003-08` | Tombol `"Pesan & Lanjut ke Pembayaran"` | Button | Menyimpan draf pemesanan & detail barang lalu mengarahkan Pelanggan ke Halaman Pembayaran (`P004`). |

---

### `P004`: Halaman Pembayaran Payment Gateway & Escrow (`W-04`)

Menampilkan *Progress Stepper* dengan tahap `3. Halaman Pembayaran` aktif, pilihan metode pembayaran terintegrasi (`FR-08`), total tagihan *Escrow*, serta ringkasan alur pascapembayaran (Postkondisi UC09).

#### Tabel Objek UI `P004`

| ID Objek | Nama Objek UI | Jenis / Tipe | Keterangan / Fungsi |
| :--- | :--- | :--- | :--- |
| `UI-P004-01` | Stepper Proses Reservasi (Langkah 3 Aktif) | Progress Stepper | Menunjukkan Pelanggan berada pada tahap `"3. Halaman Pembayaran"`. |
| `UI-P004-02` | Pilihan Metode Pembayaran (`QRIS`, `Virtual Account`, `E-Wallet`) | Radio / Option Card | Memilih metode pembayaran pada Payment Gateway terintegrasi (`FR-08`). |
| `UI-P004-03` | Panel `"Total Tagihan"` | Summary Card / Label | Menampilkan ringkasan penyedia terpilih, durasi penitipan, dan total nominal tagihan (misal: `Rp 344.000`). |
| `UI-P004-04` | Tombol `"Kembali"` | Button | Mengembalikan Pelanggan ke Halaman Form Pemesanan (`P003`) untuk meninjau atau mengubah pesanan. |
| `UI-P004-05` | Tombol `"Selesaikan Pembayaran"` | Button | Memicu `PembayaranController` memproses transaksi ke Payment Gateway, menahan dana, dan mencatat reservasi. |
| `UI-P004-06` | Panel `"Alur Setelah Pembayaran"` | Info Card / List | Menampilkan ringkasan postkondisi: pencatatan sistem, penahanan dana, dan penerusan status *real-time* ke Penyedia Tempat. |

---

### `P005`: Halaman Riwayat Pemesanan & Pembatalan Penyedia (`W-05`)

Halaman untuk memantau status pesanan dan menangani Alur Alternatif 5a (ketika Penyedia Tempat membatalkan reservasi).

#### Tabel Objek UI `P005`

| ID Objek | Nama Objek UI | Jenis / Tipe | Keterangan / Fungsi |
| :--- | :--- | :--- | :--- |
| `UI-P005-01` | Navigasi Atas (Menu `"Riwayat Pemesanan"` Aktif) | Navigation Bar | Navigasi utama pelanggan dengan penanda aktif pada halaman Riwayat Pemesanan. |
| `UI-P005-02` | Kartu Order & Badge `"Dibatalkan Penyedia"` | Order Card & Status Badge | Menampilkan nomor order (`#SA-2026-084`), nama penyedia, tanggal sewa, ringkasan barang, badge pembatalan, dan info *refund* dana penuh. |
| `UI-P005-03` | Tombol `"Alasan"` | Button | Membuka modal *pop-up* untuk menampilkan alasan pembatalan dari Penyedia Tempat (Alur Alternatif 5a.3). |
| `UI-P005-04` | Modal `"Alasan Pembatalan"` | Modal Dialog | Menampilkan teks keterangan resmi alasan pembatalan dari Penyedia Tempat (contoh: *"Ruang penyimpanan sedang direnovasi mendadak pada minggu ke-3 Desember."*). |
| `UI-P005-05` | Tombol `"Cari Penyedia Tempat Lainnya"` | Button | Mengarahkan kembali ke Halaman Menu Sewa (`P002`) dengan daftar tempat yang mengecualikan penyedia yang membatalkan (Alur Alternatif 5a.4). |
