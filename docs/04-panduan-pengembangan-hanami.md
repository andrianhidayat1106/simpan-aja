# 04. Panduan Pengembangan di Hanami (`simpan_aja`)

Repositori `/Users/miniboy/Documents/simpan_aja` saat ini merupakan proyek **Hanami** (Ruby) yang masih dalam kondisi kerangka awal (*scaffold*). Dokumen ini memetakan seluruh desain dari `Stefani Amelia Daviera_PROJECT#5.pdf` ke struktur proyek Hanami agar siap dikembangkan secara bertahap.

---

## 1. Pemetaan Arsitektur PDF ke Struktur Hanami

| Komponen Desain (BCE) | Lokasi di Hanami | Keterangan Implementasi |
| :--- | :--- | :--- |
| **Entity** (`Pelanggan`, `PenyediaTempat`, `TempatPenyimpanan`, `TarifPenyimpanan`, `Pemesanan`, `BarangTitipan`, `Pembayaran`) | `config/db/migrate/`<br>`app/relations/`<br>`app/structs/`<br>`app/repos/` | Skema tabel SQLite dibuat melalui migrasi ROM/Hanami DB, diikuti definisi *Relation*, *Struct*, dan *Repo* untuk masing-masing entitas. |
| **Controller** (`ReservasiController`, `PerhitunganBiayaController`, `PembayaranController`, `NotifikasiController`) | `app/actions/`<br>`app/operations/` (berbasis `app/operation.rb`) | *HTTP handling* ditangani oleh `Hanami::Action` di `app/actions/`, sedangkan logika bisnis (cek kuota, hitung biaya, proses escrow/refund, notifikasi) ditempatkan di *Operations* agar mudah diuji secara terisolasi. |
| **Boundary UI** (`P001`–`P005`) | `config/routes.rb`<br>`app/views/`<br>`app/templates/`<br>`app/assets/` | Rute didefinisikan di `config/routes.rb`, *view object* di `app/views/`, dan *template* HTML ERB di `app/templates/` mengikuti struktur wireframe `W-01` s.d. `W-05`. |
| **Boundary Eksternal** (`PaymentGatewayInterface`) | `lib/payment_gateway/` atau `app/services/` | *Interface*/adapter untuk metode pembayaran `QRIS`, `Virtual Account`, `E-Wallet`, serta simulasi/integrasi *hold* (Escrow) dan *refund* 100%. |

---

## 2. Rancangan Rute (`config/routes.rb`) untuk `P001`–`P005`

| Halaman | Rute yang Disarankan | Action Hanami |
| :--- | :--- | :--- |
| `P001` Beranda & Katalog | `GET /` | `actions.home.index` (atau `actions.katalog.index`) |
| `P002` Menu Sewa (Pilih Tanggal & Tempat) | `GET /sewa` | `actions.sewa.index` (mendukung query `exclude_provider_id` untuk Alt Flow 5a.4) |
| `P003` Form Pemesanan & Harga Otomatis | `GET /pemesanan/new` & `POST /pemesanan` | `actions.pemesanan.new` & `actions.pemesanan.create` |
| Kalkulasi Harga Otomatis (AJAX/Turbo) | `POST /pemesanan/hitung_biaya` | `actions.pemesanan.calculate` |
| `P004` Halaman Pembayaran Escrow | `GET /pemesanan/:id/pembayaran` & `POST /pemesanan/:id/pembayaran` | `actions.pembayaran.show` & `actions.pembayaran.create` |
| `P005` Riwayat Pemesanan | `GET /riwayat-pemesanan` | `actions.riwayat_pemesanan.index` |
| Aksi Pembatalan Penyedia (Alt Flow 5a.1) | `POST /penyedia/pemesanan/:id/batalkan` | `actions.penyedia.pemesanan.cancel` |

---

## 3. Rancangan Skema Database Awal (`config/db/migrate/`)

Berikut kolom inti yang dibutuhkan berdasarkan skenario `UC09` dan wireframe `W-01`–`W-05`:

1. **`pelanggans`**
   - `id`, `nama_lengkap`, `email`, `no_telepon`, `alamat_kost`, `status_kyc` (`pending`/`verified`/`rejected`), `timestamps`
2. **`penyedia_tempats`**
   - `id`, `nama_penyedia`, `email`, `no_telepon`, `status_kyc`, `timestamps`
3. **`tempat_penyimpanans`**
   - `id`, `penyedia_tempat_id` (FK), `nama_tempat`, `lokasi_area` (mis. Sukabirus, Bojongsoang), `jarak_km`, `kuota_total`, `kuota_tersedia`, `rating`, `jumlah_ulasan`, `fasilitas_rak_kering` (boolean), `fasilitas_cctv` (boolean), `terima_elektronik` (boolean), `is_active` (boolean), `timestamps`
4. **`tarif_penyimpanans`**
   - `id`, `tempat_penyimpanan_id` (FK), `tarif_mingguan`, `biaya_rak_kering`, `diskon_paket_persen` (mis. `10` untuk ≥ 4 minggu), `min_minggu_diskon` (mis. `4`), `is_active` (boolean), `timestamps`
5. **`pemesanans`**
   - `id`, `kode_order` (unik, mis. `#SA-2026-084`), `pelanggan_id` (FK), `tempat_penyimpanan_id` (FK), `tanggal_mulai`, `tanggal_berakhir`, `durasi_minggu`, `jam_antar_mandiri`, `total_harga`, `status` (`menunggu_pembayaran`, `menunggu_konfirmasi`, `dikonfirmasi`, `dibatalkan_penyedia`, `selesai`), `alasan_pembatalan`, `timestamps`
6. **`barang_titipans`**
   - `id`, `pemesanan_id` (FK), `nama_barang`, `perkiraan_dimensi`, `jumlah_unit`, `kategori`, `timestamps`
7. **`pembayarans`**
   - `id`, `pemesanan_id` (FK), `metode_pembayaran` (`qris`, `virtual_account`, `e_wallet`), `nominal`, `status_escrow` (`pending`, `ditahan`, `dilepas`, `refunded`), `gateway_ref`, `timestamps`

---

## 4. Urutan Fase Pengembangan yang Disarankan

### Fase 1: Fondasi Data & Seed (`db` + `relations` + `repos`)
- Membuat migrasi untuk ke-7 tabel entitas di atas.
- Menambahkan *seed data* di `config/db/seeds.rb` sesuai contoh pada wireframe (`Gudang Kost Pak Budi`, `Ruang Titip Bu Sari`, `Mini Storage Telekom`, dll.) agar tampilan katalog langsung realistis.

### Fase 2: Katalog & Pencarian (`P001` & `P002`)
- Implementasi `HalamanBerandaKatalogUI (P001)` beserta filter & sortir (`FR-05`, `FR-12`) dan rekomendasi otomatis (`FR-18`).
- Implementasi `HalamanMenuSewaUI (P002)` dan `ReservasiController` untuk pengecekan kuota aktif berdasarkan tanggal serta dukungan parameter `exclude_provider_id` untuk Alur Alternatif 5a.4.

### Fase 3: Form Pemesanan & Perhitungan Biaya (`P003`)
- Implementasi `PerhitunganBiayaController` sebagai *Operation* Hanami:
  $$\text{Total} = (\text{Unit} \times \text{Durasi Minggu} \times \text{Tarif Mingguan}) + \text{Biaya Tambahan} - \text{Diskon Paket}$$
- Implementasi `HalamanFormPemesananUI (P003)` dengan input dinamis `+ Tambah Barang` (`FR-06`) dan panel `Ringkasan Harga Otomatis` (`FR-07`).

### Fase 4: Pembayaran Escrow & Riwayat (`P004` & `P005`)
- Implementasi `PaymentGatewayInterface` dan `PembayaranController` untuk `HalamanPembayaranUI (P004)` (`QRIS`, `Virtual Account`, `E-Wallet`, penahanan dana *Escrow*).
- Implementasi `NotifikasiController` dan `HalamanRiwayatPemesananUI (P005)` lengkap dengan aksi pembatalan oleh penyedia (*Refund 100%*), modal **Alasan Pembatalan**, dan tombol **Cari Penyedia Tempat Lainnya**.

### Fase 5: Pengujian Otomatis (`spec/`)
- **Unit spec (`spec/operations/`):** Menguji perhitungan biaya otomatis, validasi kuota, dan logika *refund* 100%.
- **Request/Feature spec (`spec/requests/` & `spec/features/`):** Menguji alur lengkap `P001` → `P002` → `P003` → `P004` serta Alur Alternatif `5a.1`–`5a.4` di `P005`.
- Menjalankan seluruh suite pengujian dengan `bundle exec rake`.
