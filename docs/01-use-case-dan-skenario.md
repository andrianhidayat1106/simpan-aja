# 01. Use Case Diagram & Skenario Desain

## 1. Aktor Sistem

Berdasarkan Use Case Diagram **Sistem SimpanAja**, terdapat 3 aktor utama:

1. **Pelanggan** — Penghuni kost yang membutuhkan jasa penitipan barang sementara (misalnya saat libur semester atau pindah kost).
2. **Penyedia Tempat** — Pemilik kost atau penyedia ruang penyimpanan yang menyewakan ruang kosong/loker/gudang miliknya.
3. **Admin** — Pengelola platform SimpanAja yang bertugas memverifikasi identitas pengguna dan menangani sengketa serta penahanan dana.

---

## 2. Daftar Use Case (UC01 – UC16)

| Kode | Nama Use Case | Aktor Terkait | Relasi & Keterangan |
| :--- | :--- | :--- | :--- |
| **UC01** | Registrasi, Login & Unggah KTP/KTM | Pelanggan | Autentikasi akun dan pengajuan dokumen identitas KYC. |
| **UC02** | Verifikasi Identitas KTP/KTM | Admin | Memvalidasi dokumen KTP/KTM yang diunggah Pelanggan/Penyedia. |
| **UC03** | Kelola Profil & Aturan Tempat | Penyedia Tempat | Mengatur profil tempat, tarif, aturan barang, dan fasilitas. |
| **UC04** | Atur Visibilitas Ruangan | Penyedia Tempat | Mengaktifkan/menonaktifkan ketersediaan ruangan di katalog. |
| **UC05** | Konfirmasi Pengajuan Reservasi | Penyedia Tempat | Menerima atau menolak/membatalkan pengajuan reservasi dari Pelanggan. Berelasi `<<include>>` dari `UC09`. |
| **UC06** | Unggah Bukti Fisik Check-In | Penyedia Tempat | Mengunggah foto bukti kondisi fisik barang saat serah terima (*check-in*). |
| **UC07** | Cari Katalog Penitipan | Pelanggan | Mencari ruang penitipan pada katalog berdasarkan lokasi dan periode. |
| **UC08** | Filter & Urutkan Tempat | Pelanggan | Berelasi `<<extend>>` ke `UC07` untuk menyaring (harga, rating, kuota, fasilitas) dan mengurutkan hasil katalog. |
| **UC09** | **Reservasi Penitipan** | Pelanggan | **Use Case inti** pemesanan penitipan barang dari pemilihan tanggal hingga pembayaran. |
| **UC10** | Input Daftar Barang & Durasi | Pelanggan | Berelasi `<<include>>` dari `UC09` untuk mengisi data barang titipan dan durasi sewa. |
| **UC11** | Hitung Estimasi Biaya Otomatis | Sistem / Pelanggan | Berelasi `<<include>>` dari `UC09` untuk menghitung biaya sewa, tambahan fasilitas, dan diskon secara otomatis. |
| **UC12** | Pembayaran via Payment Gateway | Pelanggan | Berelasi `<<include>>` dari `UC11` untuk memproses pembayaran melalui QRIS, Virtual Account, atau E-Wallet dengan sistem *Escrow*. |
| **UC13** | Chat & Koordinasi Jadwal | Pelanggan, Penyedia Tempat | Komunikasi langsung untuk koordinasi antar-ambil mandiri barang. |
| **UC14** | Beri Rating & Ulasan | Pelanggan | Memberikan penilaian dan ulasan setelah masa penitipan selesai. |
| **UC15** | Ajukan Laporan Sengketa Barang | Pelanggan | Melaporkan ketidaksesuaian atau kerusakan barang selama/setelah penitipan. |
| **UC16** | Tangani Sengketa & Penahanan Dana | Admin | Memproses laporan sengketa dan mengatur pencairan atau pengembalian dana *Escrow*. |

---

## 3. Use Case Scenario Versi Desain: `UC09 — Reservasi Penitipan`

### Deskripsi
Pelanggan mendaftarkan daftar barang titipan beserta perkiraan dimensi barang dan estimasi durasi, melihat perhitungan otomatis total estimasi biaya sewa, serta mengajukan reservasi dan menyelesaikan pembayaran melalui *payment gateway* yang terintegrasi.

### Prekondisi
1. Pelanggan telah melakukan autentikasi akun.
2. Dokumen identitas resmi (KTP/KTM) milik Pelanggan telah diverifikasi.
3. Pelanggan telah memilih ruang penyimpanan dari katalog.

### Alur Utama (Main Flow)

| No | Aktor / Sistem | Aktivitas |
| :-: | :--- | :--- |
| **1** | Pelanggan | Berada pada `HalamanBerandaKatalogUI (P001)` dan ingin melakukan pemesanan penitipan barang. |
| **2** | Pelanggan → Sistem | Menekan menu navigasi **"Cari Ruang"** / **"Sewa"** atau tombol **"Ajukan Penitipan"** (atau **"Lihat Detail & Reservasi"** pada kartu katalog) di `P001`. Sistem melalui `ReservasiController` menampilkan `HalamanMenuSewaUI (P002)`. |
| **3** | Pelanggan | Pada `P002`, memilih **Tanggal Sewa Mulai** hingga **Tanggal Sewa Berakhir** (contoh: `15 Desember 2026 – 12 Januari 2027`), lalu menekan tombol **"Tampilkan Tempat Tersedia"**. |
| **4** | Sistem | `ReservasiController` memeriksa kuota aktif pada entitas `TempatPenyimpanan` beserta tarif aktif pada entitas `TarifPenyimpanan`, kemudian menampilkan daftar kartu tempat penyimpanan yang bisa disewa (sisa slot, rating, lokasi, dan tarif mingguan) pada `P002`. |
| **5** | Pelanggan → Sistem | Memilih salah satu tempat penyimpanan (contoh: *Gudang Kost Pak Budi*) dengan menekan tombol **"Pilih & Isi Detail Barang"** pada `P002`. Sistem memuat detail tempat dan menampilkan `HalamanFormPemesananUI (P003)`. |
| **6** | Pelanggan | Pada `P003`, melengkapi form **Data Diri Pelanggan** (Nama Lengkap, No. Telepon/WhatsApp, Alamat Kost Saat Ini, Perkiraan Jam Antar Mandiri) serta **Detail Barang yang Akan Dititipkan** (Nama Barang, Perkiraan Dimensi, Jumlah Unit; dapat menambah item via tombol **"Tambah Barang"**) yang berelasi dengan entitas `Pelanggan` dan `BarangTitipan`. |
| **7** | Sistem | `PerhitunganBiayaController` menghitung estimasi biaya secara otomatis berdasarkan data `BarangTitipan`, durasi sewa, dan `TarifPenyimpanan` (termasuk biaya tambahan dan diskon paket), lalu menampilkannya pada panel **Ringkasan Harga Otomatis** beserta ketentuan perlindungan di `P003`. |
| **8** | Pelanggan → Sistem | Menekan tombol **"Pesan & Lanjut ke Pembayaran"** pada `P003`. `ReservasiController` menyimpan data `Pemesanan` dan `BarangTitipan`, lalu menampilkan `HalamanPembayaranUI (P004)`. |
| **9** | Pelanggan → Sistem | Pada `P004`, memilih metode pembayaran (**QRIS**, **Virtual Account**, atau **E-Wallet**) dan menekan tombol **"Selesaikan Pembayaran"**. `PembayaranController` memproses transaksi melalui `PaymentGatewayInterface`, menyimpan data `Pembayaran`, menahan dana sementara (*Escrow*), memperbarui status `Pemesanan` secara *real-time*, serta melalui `NotifikasiController` meneruskan pengajuan reservasi kepada `PenyediaTempat` untuk dikonfirmasi. |

### Alur Alternatif (Alternative Flow 5a — Pembatalan oleh Penyedia Tempat)

| No | Aktor / Sistem | Aktivitas |
| :-: | :--- | :--- |
| **5a.1** | Penyedia Tempat → Sistem | `PenyediaTempat` tidak mengonfirmasi dan melakukan pembatalan pesanan dengan menyertakan alasan pembatalan. `ReservasiController` mengubah status entitas `Pemesanan` menjadi **"Dibatalkan Penyedia"** dan `PembayaranController` memproses pengembalian dana penuh (**Refund 100%**) pada entitas `Pembayaran`. |
| **5a.2** | Sistem → Pelanggan | `NotifikasiController` mengirimkan pemberitahuan pembatalan kepada Pelanggan. Pelanggan membuka `HalamanRiwayatPemesananUI (P005)` melalui menu navigasi **"Riwayat Pemesanan"**, di mana sistem menampilkan kartu pesanan terkait dengan status **"Dibatalkan Penyedia"** dan keterangan pengembalian dana. |
| **5a.3** | Pelanggan → Sistem | Menekan tombol **"Alasan"** pada kartu pesanan di `P005`. Sistem menampilkan modal *pop-up* **"Alasan Pembatalan"** yang memuat alasan pembatalan dari Penyedia Tempat. |
| **5a.4** | Pelanggan → Sistem | Pelanggan yang ingin mencari tempat penitipan lain menekan tombol **"Cari Penyedia Tempat Lainnya"** pada `P005`. `ReservasiController` mengarahkan kembali ke `HalamanMenuSewaUI (P002)` dan menampilkan daftar `TempatPenyimpanan` yang tersedia dengan **mengecualikan** Penyedia Tempat yang sebelumnya membatalkan pesanan. |

### Postkondisi
1. Pengajuan reservasi penitipan dan pembayaran melalui *payment gateway* terintegrasi berhasil tercatat di dalam sistem.
2. Dana pembayaran ditahan sementara (*Escrow*) dan baru masuk ke rekening Penyedia setelah masa penyimpanan selesai.
3. Sistem mengubah status pemesanan secara *real-time* dan meneruskan pengajuan reservasi kepada Penyedia Tempat untuk dikonfirmasi.
