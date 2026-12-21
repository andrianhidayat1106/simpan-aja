# 03. Arsitektur Objek (BCE) & Model Data

Desain sistem SimpanAja menggunakan pendekatan **Boundary–Controller–Entity (BCE)** untuk memisahkan lapisan antarmuka/integrasi, logika pemrosesan, dan penyimpanan data.

---

## 1. Daftar 17 Object pada Use Case Scenario `UC09`

### A. Boundary Objects (6 Object)
Bertanggung jawab sebagai antarmuka interaksi antara aktor/sistem eksternal dengan sistem SimpanAja.

| No | Nama Object | Peran |
| :-: | :--- | :--- |
| 1 | `HalamanBerandaKatalogUI (P001)` | Antarmuka beranda, pencarian cepat, kategori, rekomendasi otomatis, dan katalog ruang penyimpanan. |
| 2 | `HalamanMenuSewaUI (P002)` | Antarmuka pemilihan rentang tanggal sewa dan tampilan daftar tempat penyimpanan yang tersedia. |
| 3 | `HalamanFormPemesananUI (P003)` | Antarmuka pengisian identitas pemesan, daftar barang titipan, dan tampilan ringkasan harga otomatis. |
| 4 | `HalamanPembayaranUI (P004)` | Antarmuka pemilihan metode pembayaran dan eksekusi pembayaran *Escrow*. |
| 5 | `HalamanRiwayatPemesananUI (P005)` | Antarmuka riwayat pemesanan, status pesanan, modal alasan pembatalan, dan navigasi cari penyedia lain. |
| 6 | `PaymentGatewayInterface` | Antarmuka integrasi ke layanan *Payment Gateway* eksternal (QRIS, Virtual Account, E-Wallet, serta *refund*). |

### B. Controller Objects (4 Object)
Bertanggung jawab mengatur alur bisnis, validasi, perhitungan, dan orkestrasi antar entitas.

| No | Nama Object | Tanggung Jawab Utama |
| :-: | :--- | :--- |
| 7 | `ReservasiController` | Mengecek kuota & tarif aktif (`P002`), menyimpan data pemesanan & barang titipan (`P003`), mengelola pembatalan oleh penyedia (`5a.1`), serta menyaring penyedia yang dikecualikan saat *re-search* (`5a.4`). |
| 8 | `PerhitunganBiayaController` | Menghitung estimasi biaya otomatis berdasarkan jumlah unit, durasi sewa, tarif aktif, biaya tambahan (misal rak kering), dan diskon paket (`P003`). |
| 9 | `PembayaranController` | Memproses transaksi pembayaran melalui `PaymentGatewayInterface`, mencatat `Pembayaran`, menahan dana sementara (*Escrow*), memperbarui status pemesanan, dan memproses *Refund 100%* jika dibatalkan penyedia. |
| 10 | `NotifikasiController` | Meneruskan pengajuan reservasi *real-time* ke `PenyediaTempat` dan mengirimkan notifikasi pembatalan ke `Pelanggan`. |

### C. Entity Objects (7 Object)
Merepresentasikan data persisten di basis data.

| No | Nama Object | Deskripsi Data |
| :-: | :--- | :--- |
| 11 | `Pelanggan` | Data akun pelanggan, status verifikasi KTP/KTM (KYC), nomor telepon/WhatsApp, dan alamat kost saat ini. |
| 12 | `PenyediaTempat` | Data akun penyedia tempat, status verifikasi KYC, dan profil penyedia. |
| 13 | `TempatPenyimpanan` | Data ruang penyimpanan (nama tempat, lokasi/alamat, jarak, kuota total/tersedia, rating, jumlah ulasan, fasilitas seperti CCTV/rak kering/loker/elektronik, status aktif/visibilitas). |
| 14 | `TarifPenyimpanan` | Data tarif aktif per minggu/bulan, biaya tambahan fasilitas (misal rak kering khusus), dan aturan diskon paket (misal diskon 10% untuk ≥ 4 minggu). |
| 15 | `Pemesanan` | Data transaksi reservasi (kode order seperti `#SA-2026-084`, relasi ke pelanggan & tempat, tanggal mulai & berakhir, durasi minggu, jam antar mandiri, total harga, status pemesanan, alasan pembatalan). |
| 16 | `BarangTitipan` | Daftar item barang pada suatu `Pemesanan` (nama barang, perkiraan dimensi, jumlah unit, kategori). |
| 17 | `Pembayaran` | Data transaksi pembayaran (relasi ke `Pemesanan`, metode pembayaran, nominal, status *Escrow* seperti tertahan/dilepas/refund, referensi *Payment Gateway*). |

---

## 2. Relasi Antar Entitas (Conceptual ERD)

```mermaid
erDiagram
    PELANGGAN ||--o{ PEMESANAN : "mengajukan"
    PENYEDIA_TEMPAT ||--o{ TEMPAT_PENYIMPANAN : "memiliki"
    TEMPAT_PENYIMPANAN ||--o{ TARIF_PENYIMPANAN : "memiliki"
    TEMPAT_PENYIMPANAN ||--o{ PEMESANAN : "dipesan pada"
    PEMESANAN ||--|{ BARANG_TITIPAN : "berisi"
    PEMESANAN ||--|| PEMBAYARAN : "memiliki"
```

---

## 3. Siklus Status Pemesanan & Dana Escrow

```mermaid
stateDiagram-v2
    [*] --> MenungguPembayaran: "Simpan Draf Pemesanan (P003)"
    MenungguPembayaran --> MenungguKonfirmasiPenyedia: "Pembayaran Sukses & Dana Ditahan (Escrow)"
    MenungguKonfirmasiPenyedia --> DikonfirmasiPenyedia: "Penyedia Menerima (UC05)"
    MenungguKonfirmasiPenyedia --> DibatalkanPenyedia: "Penyedia Membatalkan + Alasan (5a.1)"
    DibatalkanPenyedia --> [*]: "Refund 100% ke Pelanggan"
    DikonfirmasiPenyedia --> SedangDititipkan: "Check-In & Bukti Foto (UC06)"
    SedangDititipkan --> Selesai: "Masa Simpan Berakhir & Dana Escrow Dilepas ke Penyedia"
    SedangDititipkan --> Sengketa: "Laporan Sengketa (UC15)"
    Sengketa --> Selesai: "Penyelesaian Admin (UC16)"
```
