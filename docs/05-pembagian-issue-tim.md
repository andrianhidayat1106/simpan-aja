# 05. Pembagian Issue Bertahap (Tim 2 Orang) — Design System shadcn/ui

Dokumen ini memecah pengembangan **SimpanAja** (fokus utama **UC09: Reservasi Penitipan** beserta `P001`–`P005` dan Alur Alternatif `5a.1`–`5a.4`) menjadi **20 issue kecil, bertahap, dan siap pakai** untuk GitHub/GitLab Issues, dibagi merata untuk **2 orang**.

---

## Pembagian Peran (Anti Konflik Merge)

| Peran | Fokus Utama | Area File Utama | Jumlah Issue |
| :--- | :--- | :--- | :-: |
| **Dev A** | **Backend, Database, Operations & Payment/Escrow** | `config/db/`, `app/relations/`, `app/repos/`, `app/structs/`, `app/operations/`, `lib/`, `app/actions/` (logic/POST), `spec/operations/`, `spec/requests/` | **10 Issue** |
| **Dev B** | **Frontend, shadcn/ui Design System, Views & Interaksi** | `package.json`, `config/assets.js`, `app/assets/`, `app/views/`, `app/templates/`, `spec/features/` | **10 Issue** |

### Catatan Penerapan Design System [shadcn/ui](https://ui.shadcn.com) di Hanami
Karena proyek ini menggunakan **Hanami + ERB + esbuild**, penerapan **shadcn/ui** dilakukan dengan:
1. Menginstal **Tailwind CSS** + **Lucide Icons** (ikon standar shadcn/ui).
2. Menggunakan **CSS Variables & Design Tokens resmi shadcn/ui** (tema `Zinc` / `Neutral`, `--background`, `--foreground`, `--card`, `--primary`, `--secondary`, `--muted`, `--destructive`, `--border`, `--ring`, `--radius: 0.5rem`).
3. Membangun ulang komponen inti shadcn/ui sebagai **ERB Partial / View Helper** yang konsisten (`Button`, `Card`, `Badge`, `Input`, `Label`, `Select`, `Checkbox`, `RadioGroup`, `Alert`, `Dialog`, `Separator`, `Stepper`).

---

## Peta Tahapan (5 Tahap Paralel)

| Tahap | Dev A (Backend) | Dev B (Frontend / shadcn/ui) |
| :--- | :--- | :--- |
| **Tahap 1: Fondasi** | `#01` Migrasi DB (7 Entitas)<br>`#02` Relations, Structs, Repos & Seeds | `#03` Setup Tailwind CSS + Token shadcn/ui<br>`#04` Layout App, Navbar & Komponen Dasar shadcn/ui |
| **Tahap 2: Katalog & Sewa (`P001`, `P002`)** | `#05` Query Katalog, Filter/Sortir & Rekomendasi (`FR-05`, `FR-12`, `FR-18`)<br>`#06` Operation Cek Kuota & Filter Pengecualian (`P002`, Alt `5a.4`) | `#07` UI `P001` Beranda, Kategori, Rekomendasi & Katalog<br>`#08` UI `P002` Menu Sewa, Stepper & Date Picker |
| **Tahap 3: Pemesanan & Harga (`P003`)** | `#09` `PerhitunganBiayaController` Operation (`FR-07`)<br>`#10` Action & Operation Simpan Draf Pemesanan + Barang (`FR-06`) | `#11` UI `P003` Form Data Diri & Dynamic Input Barang<br>`#12` UI `P003` Panel Ringkasan Harga Live & Info Perlindungan (`FR-14`) |
| **Tahap 4: Pembayaran Escrow (`P004`)** | `#13` `PaymentGatewayInterface` Adapter & Simulasi Escrow (`FR-08`)<br>`#14` `PembayaranController` & `NotifikasiController` Operation | `#15` UI `P004` Halaman Pembayaran Escrow & Pilihan Metode<br>`#16` Integrasi Form `P004` + Feedback Postkondisi & State Loading |
| **Tahap 5: Riwayat, Alt Flow 5a & QA (`P005`)** | `#17` Operation Pembatalan Penyedia + Refund 100% (`5a.1`)<br>`#19` Unit & Request Spec RSpec (Backend Coverage) | `#18` UI `P005` Riwayat Pemesanan, Modal Alasan & Redirect `5a.4`<br>`#20` Feature/E2E Spec & Polish Responsif shadcn/ui |

---

## Detail Issue per Tahap

### Tahap 1: Fondasi Sistem & Design System

#### `[ISSUE #01]` Setup Skema Database & Migrasi 7 Entitas Inti
- **Assignee:** Dev A
- **Dependensi:** Tidak ada (mulai pertama)
- **Label:** `backend`, `database`, `tahap-1`
- **Deskripsi:** Membuat migrasi SQLite di `config/db/migrate/` untuk 7 entitas dari desain BCE: `pelanggans`, `penyedia_tempats`, `tempat_penyimpanans`, `tarif_penyimpanans`, `pemesanans`, `barang_titipans`, dan `pembayarans`.
- **Checklist Tugas:**
  - [ ] Buat migrasi tabel `pelanggans` (`nama_lengkap`, `email`, `no_telepon`, `alamat_kost`, `status_kyc`).
  - [ ] Buat migrasi tabel `penyedia_tempats` (`nama_penyedia`, `email`, `no_telepon`, `status_kyc`).
  - [ ] Buat migrasi tabel `tempat_penyimpanans` (`penyedia_tempat_id`, `nama_tempat`, `lokasi_area`, `jarak_km`, `kuota_total`, `kuota_tersedia`, `rating`, `jumlah_ulasan`, `fasilitas_rak_kering`, `fasilitas_cctv`, `terima_elektronik`, `is_active`).
  - [ ] Buat migrasi tabel `tarif_penyimpanans` (`tempat_penyimpanan_id`, `tarif_mingguan`, `biaya_rak_kering`, `diskon_paket_persen`, `min_minggu_diskon`, `is_active`).
  - [ ] Buat migrasi tabel `pemesanans` (`kode_order`, `pelanggan_id`, `tempat_penyimpanan_id`, `tanggal_mulai`, `tanggal_berakhir`, `durasi_minggu`, `jam_antar_mandiri`, `total_harga`, `status`, `alasan_pembatalan`).
  - [ ] Buat migrasi tabel `barang_titipans` (`pemesanan_id`, `nama_barang`, `perkiraan_dimensi`, `jumlah_unit`, `kategori`).
  - [ ] Buat migrasi tabel `pembayarans` (`pemesanan_id`, `metode_pembayaran`, `nominal`, `status_escrow`, `gateway_ref`).
  - [ ] Jalankan `bundle exec hanami db migrate` dan pastikan tidak ada error.
- **Acceptance Criteria:** Semua 7 tabel beserta *foreign key* dan *index* terbentuk di `db/simpan_aja.sqlite`.

---

#### `[ISSUE #02]` Implementasi Relations, Structs, Repos & Seed Data Wireframe
- **Assignee:** Dev A
- **Dependensi:** `#01`
- **Label:** `backend`, `database`, `tahap-1`
- **Deskripsi:** Membuat layer data Hanami DB (`app/relations/`, `app/structs/`, `app/repos/`) dan mengisi `config/db/seeds.rb` dengan data realistis sesuai wireframe PDF.
- **Checklist Tugas:**
  - [ ] Buat relation + asosiasi (`belongs_to`, `has_many`, `has_one`) untuk ke-7 tabel di `app/relations/`.
  - [ ] Buat repo dasar (`app/repos/`) dengan method query umum (`find`, `all`, `create`, `update`).
  - [ ] Isi `config/db/seeds.rb` dengan:
    - 1 Pelanggan terverifikasi KYC (`Raka Pratama`, `0812-3456-7890`, `Jl. Telekomunikasi No. 12, Sukabirus`).
    - 6 Penyedia & Tempat Penyimpanan sesuai wireframe (`Gudang Kost Pak Budi` Rp 45.000/mgg, `Ruang Titip Bu Sari` Rp 40.000/mgg, `Mini Storage Telekom` Rp 55.000/mgg, `Kost Amanah Storage` Rp 38.000/mgg, `Gudang Mahasiswa Ciganitri` Rp 42.000/mgg, `Titip Cepat Podomoro` Rp 50.000/mgg).
    - 1 sampel order dibatalkan (`#SA-2026-084`) untuk memudahkan pengujian `P005`.
  - [ ] Jalankan `bundle exec hanami db seed` (pastikan *idempotent*).
- **Acceptance Criteria:** `hanami db seed` berhasil mengisi data tanpa duplikasi jika dijalankan ulang, dan repo dapat mengambil relasi tempat + tarif aktif.

---

#### `[ISSUE #03]` Setup Tailwind CSS & Token Design System shadcn/ui
- **Assignee:** Dev B
- **Dependensi:** Tidak ada (paralel dengan `#01`)
- **Label:** `frontend`, `design-system`, `tahap-1`
- **Deskripsi:** Mengonfigurasi Tailwind CSS pada `hanami-assets` (`esbuild`) serta menerapkan CSS Variables & tipografi resmi **shadcn/ui** (`https://ui.shadcn.com`).
- **Checklist Tugas:**
  - [ ] Tambahkan Tailwind CSS (v4 atau v3 + PostCSS/CLI) & font `Inter` / `Geist` pada proyek.
  - [ ] Tambahkan CSS variables shadcn/ui tema `Zinc` di `app/assets/css/app.css` (`--background`, `--foreground`, `--card`, `--card-foreground`, `--primary`, `--primary-foreground`, `--secondary`, `--muted`, `--muted-foreground`, `--accent`, `--destructive`, `--border`, `--input`, `--ring`, `--radius`).
  - [ ] Integrasikan **Lucide Icons** (via SVG helper atau `lucide` npm package).
  - [ ] Verifikasi `bin/dev` dan `hanami assets compile` membangun CSS dengan benar.
- **Acceptance Criteria:** Kelas utility Tailwind dan token warna/radius shadcn/ui aktif dan dirender di `http://localhost:2300`.

---

#### `[ISSUE #04]` Layout Global, Navbar, Footer & Komponen UI Dasar shadcn/ui
- **Assignee:** Dev B
- **Dependensi:** `#03`
- **Label:** `frontend`, `design-system`, `tahap-1`
- **Deskripsi:** Membuat *layout* utama (`app/templates/layouts/app.html.erb`) dan kumpulan *partial* komponen bergaya **shadcn/ui** agar semua halaman `P001`–`P005` seragam.
- **Checklist Tugas:**
  - [ ] Buat *partial* komponen shadcn/ui di `app/templates/shared/ui/`:
    - `_button.html.erb` (variant: `default`, `secondary`, `outline`, `ghost`, `destructive`; size: `sm`, `default`, `lg`)
    - `_card.html.erb` (`Card`, `CardHeader`, `CardTitle`, `CardDescription`, `CardContent`, `CardFooter`)
    - `_badge.html.erb` (variant: `default`, `secondary`, `outline`, `destructive`, `success`)
    - `_input.html.erb` & `_label.html.erb`
    - `_alert.html.erb` (info/warning untuk Alt Flow 5a & FR-14)
    - `_stepper.html.erb` (4 tahap proses reservasi UC09: `1. Pilih Tanggal & Tempat`, `2. Data Diri & Detail Barang`, `3. Halaman Pembayaran`, `4. Status Real-Time`)
    - `_dialog.html.erb` (modal pop-up bergaya shadcn/ui Dialog untuk Alasan Pembatalan)
  - [ ] Buat Top Announcement Bar (`Escrow · Verifikasi KTP/KTM · Non Door-to-Door`), Navbar (`SA SimpanAja`, `Beranda`, `Cari Ruang`/`Sewa`, `Riwayat Pemesanan`, `Pesan`, badge `KTP/KTM Terverifikasi`, tombol `Ajukan Penitipan`), dan Footer.
- **Acceptance Criteria:** Layout dan komponen dasar tampil rapi, responsif (mobile & desktop), dan sesuai estetika minimalis shadcn/ui.

---

### Tahap 2: Halaman Beranda/Katalog (`P001`) & Menu Sewa (`P002`)

#### `[ISSUE #05]` Backend Katalog, Filter/Sortir (`FR-05`, `FR-12`) & Rekomendasi (`FR-18`)
- **Assignee:** Dev A
- **Dependensi:** `#02`
- **Label:** `backend`, `P001`, `tahap-2`
- **Deskripsi:** Membuat query repo & action `GET /` (`P001`) untuk menampilkan daftar ruang penyimpanan aktif, rekomendasi otomatis, serta filter dan pengurutan.
- **Checklist Tugas:**
  - [ ] Tambahkan method query di `TempatPenyimpananRepo`:
    - `recommended` (filter `is_active: true`, jarak `< 2.0 km`, urut rating tertinggi, limit 3 — `FR-18`).
    - `search_and_filter(params)` mendukung: pencarian teks `lokasi`, `kategori`, rentang harga (`min_price`, `max_price`), `min_rating` (`>= 4.5`), `only_available` (`kuota_tersedia > 0`), `cctv`, `rak_kering`, `elektronik`.
    - Pengurutan (`sort`): `jarak_terdekat`, `harga_termurah`, `rating_tertinggi` (`FR-12`).
  - [ ] Daftarkan rute `GET /` di `config/routes.rb` dan buat action + view exposure datanya.
- **Acceptance Criteria:** Request `GET /?lokasi=Sukabirus&sort=harga_termurah&min_rating=4.5` mengembalikan data tempat yang sesuai dan hanya yang `is_active: true`.

---

#### `[ISSUE #06]` Backend `ReservasiController` — Cek Kuota & Pengecualian Penyedia (`P002`)
- **Assignee:** Dev A
- **Dependensi:** `#02`
- **Label:** `backend`, `P002`, `tahap-2`
- **Deskripsi:** Membuat operation & action `GET /sewa` (`P002`) untuk mengecek ketersediaan tempat berdasarkan rentang tanggal sewa dan mendukung pengecualian penyedia pada Alur Alternatif `5a.4`.
- **Checklist Tugas:**
  - [ ] Buat operation `App::Operations::Reservasi::CekKetersediaan`:
    - Validasi `tanggal_mulai` & `tanggal_berakhir` (`tanggal_berakhir > tanggal_mulai`).
    - Hitung estimasi `durasi_minggu` (pembulatan ke atas per 7 hari).
    - Ambil `TempatPenyimpanan` yang aktif dan memiliki `kuota_tersedia > 0` beserta `TarifPenyimpanan` aktif.
    - Jika ada parameter `exclude_provider_id`, kecualikan tempat milik penyedia tersebut (Alur Alternatif `5a.4`).
  - [ ] Daftarkan rute `GET /sewa` di `config/routes.rb` dan expose hasil ke view `P002`.
- **Acceptance Criteria:** Mengakses `/sewa?tanggal_mulai=2026-12-15&tanggal_berakhir=2027-01-12&exclude_provider_id=1` menghitung durasi `4 Minggu` dan menyembunyikan tempat milik penyedia ID `1`.

---

#### `[ISSUE #07]` Frontend `P001` — Halaman Beranda, Kategori, Rekomendasi & Katalog
- **Assignee:** Dev B
- **Dependensi:** `#04`, `#05`
- **Label:** `frontend`, `P001`, `shadcn-ui`, `tahap-2`
- **Deskripsi:** Membangun UI `HalamanBerandaKatalogUI (P001)` sesuai wireframe `W-01` dan tabel `UI-P001-01` s.d. `UI-P001-08` menggunakan komponen shadcn/ui.
- **Checklist Tugas:**
  - [ ] **Hero Section:** Headline, subheadline, *search bar* Lokasi & Periode + tombol `"Cari Ruang"` (`UI-P001-04`), dan 3 *trust badges*.
  - [ ] **Kategori Penyimpanan (01–04):** 4 kartu kategori interaktif (`UI-P001-05`) yang memfilter katalog.
  - [ ] **Rekomendasi Otomatis (`FR-18`):** 3 kartu rekomendasi dengan badge (`Sisa X Kuota`, `Rekomendasi`, `Verified KYC`), rating, jarak, tarif/minggu, dan tombol `"Lihat Detail & Reservasi"` (`UI-P001-07`, `UI-P001-08`).
  - [ ] **Sidebar Filter & Sortir (`UI-P001-06`) + Grid Katalog:** Dropdown urutkan, input rentang harga, checkbox (`Rating >= 4.5`, `Kuota Tersedia`, `CCTV & Rak Kering`, `Menerima Elektronik`), tombol `"Terapkan Filter"`.
  - [ ] **CTA Banner Penyedia Tempat** di bagian bawah sebelum footer.
- **Acceptance Criteria:** Semua 8 objek UI `UI-P001-01` s.d. `UI-P001-08` terpasang, filter/sortir berfungsi mengirim query ke `GET /`, dan tombol reservasi mengarah ke `/sewa`.

---

#### `[ISSUE #08]` Frontend `P002` — Halaman Menu Sewa, Stepper & Daftar Tempat Tersedia
- **Assignee:** Dev B
- **Dependensi:** `#04`, `#06`
- **Label:** `frontend`, `P002`, `shadcn-ui`, `tahap-2`
- **Deskripsi:** Membangun UI `HalamanMenuSewaUI (P002)` sesuai wireframe `W-02` dan tabel `UI-P002-01` s.d. `UI-P002-08`.
- **Checklist Tugas:**
  - [ ] Tampilkan Stepper UC09 dengan langkah `"1. Pilih Tanggal & Tempat"` aktif (`UI-P002-02`).
  - [ ] Tampilkan komponen shadcn/ui `Alert` untuk **Banner Catatan Alt Flow 5a** (`UI-P002-03`) secara kondisional saat `exclude_provider_id` aktif.
  - [ ] Buat form `Date Picker` untuk `"Tanggal Sewa Mulai"` (`UI-P002-04`) dan `"Tanggal Sewa Berakhir"` (`UI-P002-05`) dengan tampilan estimasi durasi minggu otomatis + tombol `"Tampilkan Tempat Tersedia"` (`UI-P002-06`).
  - [ ] Render grid kartu tempat tersedia (`UI-P002-07`) dengan sisa slot, rating, lokasi/jarak, tarif mingguan, dan tombol `"Pilih & Isi Detail Barang"` (`UI-P002-08`) yang mengarah ke `/pemesanan/new` membawa `tempat_id`, `tanggal_mulai`, `tanggal_berakhir`.
- **Acceptance Criteria:** Semua 8 objek UI `UI-P002-01` s.d. `UI-P002-08` berfungsi; *empty state* tampil rapi jika tidak ada tempat tersedia.

---

### Tahap 3: Form Pemesanan & Perhitungan Harga Otomatis (`P003`)

#### `[ISSUE #09]` Backend `PerhitunganBiayaController` Operation (`FR-07`)
- **Assignee:** Dev A
- **Dependensi:** `#02`
- **Label:** `backend`, `P003`, `tahap-3`
- **Deskripsi:** Mengimplementasikan logika perhitungan biaya otomatis yang akurat untuk `P003` dan endpoint JSON untuk *live preview* harga.
- **Checklist Tugas:**
  - [ ] Buat operation `App::Operations::Biaya::HitungEstimasi`:
    - Input: `tempat_penyimpanan_id`, `durasi_minggu`, `total_unit`, `pakai_rak_kering` (boolean).
    - Rumus:
      - `biaya_sewa = total_unit * durasi_minggu * tarif_mingguan`
      - `biaya_tambahan = pakai_rak_kering ? tarif.biaya_rak_kering : 0`
      - `diskon = durasi_minggu >= tarif.min_minggu_diskon ? (biaya_sewa * tarif.diskon_paket_persen / 100) : 0`
      - `total_harga = biaya_sewa + biaya_tambahan - diskon`
    - Validasi kasus contoh wireframe: `2 Unit × 4 Mgg × Rp 45.000 = Rp 360.000`, `+ Rp 20.000`, `- Rp 36.000` → **`Rp 344.000`**.
  - [ ] Buat endpoint `POST /pemesanan/hitung_biaya` yang mengembalikan JSON rincian biaya.
- **Acceptance Criteria:** Endpoint JSON mengembalikan rincian harga yang tepat sesuai kasus contoh di wireframe `W-03`.

---

#### `[ISSUE #10]` Backend Simpan Draf Pemesanan & Detail Barang (`P003`, `FR-06`)
- **Assignee:** Dev A
- **Dependensi:** `#09`
- **Label:** `backend`, `P003`, `tahap-3`
- **Deskripsi:** Membuat action `GET /pemesanan/new` dan `POST /pemesanan` untuk menyimpan data `Pemesanan` beserta banyak `BarangTitipan` dalam satu transaksi database.
- **Checklist Tugas:**
  - [ ] Validasi input dengan `dry-validation` / Hanami Action params: data diri (`nama_lengkap`, `no_telepon`, `alamat_kost`, `jam_antar_mandiri`) dan minimal 1 item barang (`nama_barang`, `perkiraan_dimensi`, `jumlah_unit >= 1`).
  - [ ] Cek prekondisi KYC pelanggan (`status_kyc == "verified"`).
  - [ ] Hitung ulang total harga di sisi server menggunakan `HitungEstimasi` (jangan percaya angka dari client).
  - [ ] Generate `kode_order` unik berformat `#SA-YYYY-NNN`.
  - [ ] Simpan `Pemesanan` (status `menunggu_pembayaran`) + seluruh `BarangTitipan` dalam transaksi DB, lalu redirect ke `/pemesanan/:id/pembayaran` (`P004`).
- **Acceptance Criteria:** Submit form valid menghasilkan record `pemesanans` + `barang_titipans` dan mengarahkan ke `P004`; input tidak valid menampilkan pesan error di form.

---

#### `[ISSUE #11]` Frontend `P003` — Form Identitas Pemesan & Input Dinamis Barang (`FR-06`)
- **Assignee:** Dev B
- **Dependensi:** `#04`, `#10`
- **Label:** `frontend`, `P003`, `shadcn-ui`, `tahap-3`
- **Deskripsi:** Membangun sisi kiri `HalamanFormPemesananUI (P003)` sesuai wireframe `W-03` (`UI-P003-01` s.d. `UI-P003-05`).
- **Checklist Tugas:**
  - [ ] Tampilkan Stepper UC09 dengan langkah `"2. Data Diri & Detail Barang"` aktif (`UI-P003-01`).
  - [ ] Buat shadcn/ui `Card` **Langkah 5a · Identitas Pemesan** (`Nama Lengkap`, `No. Telepon / WhatsApp`, `Alamat Kost Saat Ini`, `Perkiraan Jam Antar Mandiri`) (`UI-P003-02`, `UI-P003-03`) dengan *prefill* dari data pelanggan.
  - [ ] Buat shadcn/ui `Card` **Langkah 5b · Detail Barang yang Akan Dititipkan** (`Nama Barang`, `Perkiraan Dimensi`, `Jumlah Unit`) (`UI-P003-04`).
  - [ ] Implementasikan tombol `"+ Tambah Barang"` (`UI-P003-05`) dengan JavaScript di `app/assets/js/` untuk menambah/menghapus baris barang secara dinamis tanpa reload halaman.
- **Acceptance Criteria:** Pengguna dapat menambah lebih dari 1 baris barang, menghapus baris tambahan, dan semua input terkirim sebagai array `barang_titipans[]` ke `POST /pemesanan`.

---

#### `[ISSUE #12]` Frontend `P003` — Panel Ringkasan Harga Live (`FR-07`) & Info Perlindungan (`FR-14`)
- **Assignee:** Dev B
- **Dependensi:** `#09`, `#11`
- **Label:** `frontend`, `P003`, `shadcn-ui`, `tahap-3`
- **Deskripsi:** Membangun sisi kanan `P003` yang menampilkan kalkulasi biaya secara *real-time* saat jumlah unit/opsi rak berubah (`UI-P003-06` s.d. `UI-P003-08`).
- **Checklist Tugas:**
  - [ ] Buat sticky shadcn/ui `Card` **Langkah 6 · Ringkasan Harga Otomatis** (`UI-P003-06`): nama tempat, rentang tanggal & durasi, rincian sewa, tambahan rak kering (opsional checkbox), diskon paket, dan Total Harga Otomatis berformat Rupiah.
  - [ ] Hubungkan perubahan input `jumlah_unit` & opsi rak kering dengan `fetch('/pemesanan/hitung_biaya')` agar angka ter-update otomatis.
  - [ ] Tambahkan box informasi **Ketentuan Perlindungan Barang (`FR-14`)** (`UI-P003-07`) menggunakan komponen shadcn/ui `Alert`.
  - [ ] Tambahkan tombol submit `"Pesan & Lanjut ke Pembayaran →"` (`UI-P003-08`).
- **Acceptance Criteria:** Mengubah jumlah unit langsung memperbarui rincian dan total harga tanpa *page reload*, dan format Rupiah konsisten (`Rp 344.000`).

---

### Tahap 4: Pembayaran Payment Gateway & Escrow (`P004`)

#### `[ISSUE #13]` Backend `PaymentGatewayInterface` Adapter & Simulasi Escrow (`FR-08`)
- **Assignee:** Dev A
- **Dependensi:** `#02`
- **Label:** `backend`, `payment`, `tahap-4`
- **Deskripsi:** Membuat abstraksi `PaymentGatewayInterface` di `lib/payment_gateway/` agar siap diintegrasikan dengan Midtrans/Xendit di masa depan, beserta implementasi *sandbox/mock* untuk pengembangan lokal.
- **Checklist Tugas:**
  - [ ] Definisikan kontrak interface/adapter `PaymentGateway::Client` dengan method:
    - `charge(order_code:, amount:, method:)` → mengembalikan `gateway_ref`, `status: :held` (Escrow).
    - `refund(gateway_ref:, amount:, reason:)` → mengembalikan `status: :refunded`.
    - `release_escrow(gateway_ref:)` → melepaskan dana ke penyedia setelah masa simpan selesai.
  - [ ] Validasi metode yang didukung: `qris`, `virtual_account`, `e_wallet`.
- **Acceptance Criteria:** Adapter dapat dipanggil dari Operation dengan hasil deterministik dan mudah di-*stub* pada RSpec.

---

#### `[ISSUE #14]` Backend `PembayaranController` & `NotifikasiController` Operation (`P004`)
- **Assignee:** Dev A
- **Dependensi:** `#10`, `#13`
- **Label:** `backend`, `P004`, `tahap-4`
- **Deskripsi:** Membuat endpoint `GET /pemesanan/:id/pembayaran` dan `POST /pemesanan/:id/pembayaran` untuk menyelesaikan pembayaran *Escrow*, memperbarui status pemesanan, dan mengirim notifikasi ke Penyedia Tempat.
- **Checklist Tugas:**
  - [ ] Buat operation `App::Operations::Pembayaran::ProsesEscrow`:
    - Pastikan `Pemesanan` berstatus `menunggu_pembayaran`.
    - Panggil `PaymentGatewayInterface#charge`.
    - Simpan record `Pembayaran` (`status_escrow: "ditahan"`).
    - Kurangi `kuota_tersedia` pada `TempatPenyimpanan`.
    - Ubah status `Pemesanan` menjadi `menunggu_konfirmasi`.
  - [ ] Buat operation/service `App::Operations::Notifikasi::Kirim` (`NotifikasiController`) untuk mencatat/mengirim notifikasi ke Penyedia Tempat (dan ke Pelanggan saat pembatalan).
  - [ ] Redirect ke `/riwayat-pemesanan` (`P005`) dengan flash message sukses.
- **Acceptance Criteria:** Setelah `POST /pemesanan/:id/pembayaran`, data `Pembayaran` tercatat dengan `status_escrow = "ditahan"`, kuota berkurang, dan status `Pemesanan` berubah *real-time*.

---

#### `[ISSUE #15]` Frontend `P004` — Halaman Pembayaran Escrow & Pilihan Metode
- **Assignee:** Dev B
- **Dependensi:** `#04`, `#14`
- **Label:** `frontend`, `P004`, `shadcn-ui`, `tahap-4`
- **Deskripsi:** Membangun UI `HalamanPembayaranUI (P004)` sesuai wireframe `W-04` dan tabel `UI-P004-01` s.d. `UI-P004-06`.
- **Checklist Tugas:**
  - [ ] Tampilkan Stepper UC09 dengan langkah `"3. Halaman Pembayaran"` aktif (`UI-P004-01`).
  - [ ] Buat **Radio / Option Cards** bergaya shadcn/ui (`border-primary bg-primary/5` saat terpilih) untuk 3 metode: `QRIS Instan`, `Virtual Account`, dan `E-Wallet` (`UI-P004-02`).
  - [ ] Tampilkan panel **Total Tagihan Escrow** (`UI-P004-03`) berisi nama tempat, durasi, dan total nominal.
  - [ ] Tampilkan panel **Postcondition UC09 · Alur Setelah Pembayaran** (`UI-P004-06`) di sisi kanan (kartu gelap/aksen sesuai wireframe `W-04`).
  - [ ] Tambahkan tombol `"Kembali"` (`UI-P004-04`) ke `P003` dan tombol `"Selesaikan Pembayaran Escrow"` (`UI-P004-05`).
- **Acceptance Criteria:** Semua 6 objek UI `UI-P004-01` s.d. `UI-P004-06` tampil sesuai wireframe `W-04` dan responsif.

---

#### `[ISSUE #16]` Integrasi Submit `P004`, Validasi Metode & Loading State
- **Assignee:** Dev B
- **Dependensi:** `#15`
- **Label:** `frontend`, `P004`, `ux`, `tahap-4`
- **Deskripsi:** Menambahkan pengalaman pengguna yang aman saat menekan tombol pembayaran agar tidak terjadi *double submit*.
- **Checklist Tugas:**
  - [ ] Validasi client-side bahwa salah satu metode pembayaran telah dipilih sebelum submit.
  - [ ] Tampilkan *loading spinner* dan *disable* tombol `"Selesaikan Pembayaran Escrow"` saat request sedang diproses.
  - [ ] Tampilkan shadcn/ui `Alert` (variant `destructive`) jika pembayaran gagal/ditolak gateway.
- **Acceptance Criteria:** Pengguna tidak bisa melakukan *double-click submit*, dan pesan error dari backend tampil dengan jelas.

---

### Tahap 5: Riwayat Pemesanan (`P005`), Alur Alternatif 5a & Pengujian Akhir

#### `[ISSUE #17]` Backend Pembatalan Penyedia + Refund 100% & Data Riwayat (`P005`, Alt `5a.1`–`5a.2`)
- **Assignee:** Dev A
- **Dependensi:** `#14`
- **Label:** `backend`, `P005`, `tahap-5`
- **Deskripsi:** Mengimplementasikan Alur Alternatif `5a.1`–`5a.2` (pembatalan pesanan oleh Penyedia Tempat dengan alasan + pengembalian dana penuh 100%) serta endpoint `GET /riwayat-pemesanan`.
- **Checklist Tugas:**
  - [ ] Buat operation `App::Operations::Reservasi::BatalkanOlehPenyedia`:
    - Wajib menyertakan `alasan_pembatalan`.
    - Ubah status `Pemesanan` menjadi `dibatalkan_penyedia` dan simpan `alasan_pembatalan`.
    - Kembalikan `kuota_tersedia` pada `TempatPenyimpanan`.
    - Panggil `PaymentGatewayInterface#refund` (Refund 100%) dan ubah `status_escrow` pada `Pembayaran` menjadi `refunded`.
    - Panggil `NotifikasiController` untuk memberi tahu Pelanggan.
  - [ ] Daftarkan rute `POST /penyedia/pemesanan/:id/batalkan` (untuk simulasi/aksi penyedia) dan `GET /riwayat-pemesanan` (`P005`).
- **Acceptance Criteria:** Membatalkan pesanan mengubah status menjadi `dibatalkan_penyedia`, `status_escrow` menjadi `refunded`, kuota kembali utuh, dan muncul di `GET /riwayat-pemesanan`.

---

#### `[ISSUE #18]` Frontend `P005` — Riwayat Pemesanan, Modal Alasan & Redirect Cari Penyedia Lain (`5a.2`–`5a.4`)
- **Assignee:** Dev B
- **Dependensi:** `#04`, `#17`
- **Label:** `frontend`, `P005`, `shadcn-ui`, `tahap-5`
- **Deskripsi:** Membangun UI `HalamanRiwayatPemesananUI (P005)` sesuai wireframe `W-05` dan tabel `UI-P005-01` s.d. `UI-P005-05`.
- **Checklist Tugas:**
  - [ ] Aktifkan menu navigasi `"Riwayat Pemesanan"` (`UI-P005-01`).
  - [ ] Render kartu order (`UI-P005-02`) dengan nomor order (`#SA-2026-084`), nama penyedia, tanggal sewa, ringkasan barang, badge status (`Dibatalkan Penyedia` / `Menunggu Konfirmasi` / `Dikonfirmasi` / `Selesai`), serta keterangan refund penuh.
  - [ ] Tambahkan tombol `"Alasan"` (`UI-P005-03`) yang membuka komponen shadcn/ui **Dialog** `"Alasan Pembatalan"` (`UI-P005-04`) berisi teks alasan resmi dari Penyedia Tempat.
  - [ ] Tambahkan tombol `"Cari Penyedia Tempat Lainnya"` (`UI-P005-05`) yang mengarah ke `/sewa?exclude_provider_id=<id_penyedia>&tanggal_mulai=<...>&tanggal_berakhir=<...>` (Alur Alternatif `5a.4`).
- **Acceptance Criteria:** Modal alasan dapat dibuka/ditutup dengan tombol maupun tombol `ESC`, dan klik `"Cari Penyedia Tempat Lainnya"` membuka `P002` tanpa menampilkan penyedia yang membatalkan.

---

#### `[ISSUE #19]` Unit & Request Spec (RSpec) untuk Seluruh Backend UC09
- **Assignee:** Dev A
- **Dependensi:** `#17`
- **Label:** `testing`, `backend`, `tahap-5`
- **Deskripsi:** Menulis pengujian otomatis di `spec/operations/` dan `spec/requests/` untuk memastikan seluruh aturan bisnis UC09 terverifikasi.
- **Checklist Tugas:**
  - [ ] Unit spec `PerhitunganBiayaController` (termasuk kasus diskon ≥ 4 minggu, tambahan rak kering, dan tanpa diskon).
  - [ ] Unit spec `CekKetersediaan` (filter kuota & pengecualian penyedia `exclude_provider_id`).
  - [ ] Unit spec `ProsesEscrow` & `BatalkanOlehPenyedia` (Refund 100% + pengembalian kuota).
  - [ ] Request spec untuk seluruh rute `GET /`, `GET /sewa`, `POST /pemesanan`, `POST /pemesanan/:id/pembayaran`, `GET /riwayat-pemesanan`.
  - [ ] Pastikan `bundle exec rake` lulus 100%.
- **Acceptance Criteria:** Semua spec backend hijau tanpa warning error.

---

#### `[ISSUE #20]` Feature Spec (E2E Alur Utama & Alt Flow 5a) & Polish UI shadcn/ui
- **Assignee:** Dev B
- **Dependensi:** `#18`
- **Label:** `testing`, `frontend`, `shadcn-ui`, `tahap-5`
- **Deskripsi:** Menulis pengujian *end-to-end* (`spec/features/`) untuk seluruh perjalanan pengguna serta merapikan detail visual shadcn/ui di semua viewport.
- **Checklist Tugas:**
  - [ ] Feature spec **Main Flow UC09**: `P001` → `P002` (pilih tanggal & tempat) → `P003` (isi form + tambah barang + cek ringkasan harga) → `P004` (pilih QRIS + bayar Escrow) → `P005` (status `Menunggu Konfirmasi`).
  - [ ] Feature spec **Alternative Flow 5a**: `P005` (status `Dibatalkan Penyedia`) → buka modal `"Alasan"` → klik `"Cari Penyedia Tempat Lainnya"` → verifikasi penyedia tersebut hilang di `P002`.
  - [ ] Audit responsivitas mobile & desktop, fokus keyboard (*accessibility* shadcn/ui), serta konsistensi warna/spacing.
- **Acceptance Criteria:** Seluruh alur utama dan alur alternatif lulus uji otomatis di `bundle exec rake`, dan tampilan bersih di desktop maupun mobile.
